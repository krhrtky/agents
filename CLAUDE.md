# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクトの性質

**Claude Code Plugin配布リポジトリ**: GitHub IssueベースのPBIタスク管理システムをスラッシュコマンドとして提供。[wshobson/agents](https://github.com/wshobson/agents)のpluginアーキテクチャに準拠。

このリポジトリは以下の2つの使い方をサポート：
1. **Plugin配布**: `.claude-plugin/marketplace.json`経由で他プロジェクトにインストール
2. **直接利用**: `.claude/commands/`を既存プロジェクトにコピー

## Plugin開発時の重要なポイント

### Plugin Registry構造

`.claude-plugin/marketplace.json`がplugin定義の中心：
- `plugins[].source`: `plugins/pbi-task-manager`を指定
- `plugins[].commands`: コマンドファイルの相対パス配列
- `plugins[].version`: セマンティックバージョニング

新しいコマンドを追加する際は：
1. `plugins/pbi-task-manager/commands/`にMarkdownファイル作成
2. YAMLフロントマターに`description`, `argument-hint`, `allowed-tools`を定義
3. `marketplace.json`の`commands`配列に追加
4. `.claude/commands/`にもコピー（後方互換性のため）

### タスク管理の3層アーキテクチャ

このプラグインが生成する`tasks/`ディレクトリの構造：
1. **Issue層**: GitHub Issue（Single Source of Truth、`gh`コマンド経由で取得）
2. **リファインメント層**: `.refine-progress.json`（3グループの進捗とメタデータ）
3. **タスク層**: `{todo|wip|done}-{category}-N.md`（カテゴリ依存: Setup→Models→Services→UI→Tests）

**ファイル名ベースの状態管理**が重要：`mv`コマンドで`todo-*`→`wip-*`→`done-*`と変更することで状態遷移を実現。

### リファインメントワークフロー（3グループ構成）

各グループで対話的に要件を絞り込み、最終的にタスクに分解：
- **Group 1**: 要件・制約確定（処理方式、機能範囲、セキュリティ、規模）
- **Group 2**: 技術設計（スタック、データモデル、API、UI方針）
- **Group 3**: タスク構成（分解粒度、優先度、依存関係、カテゴリ配置）

**カテゴリ依存チェーン**: Setup→Models→Services→UI→Tests（前カテゴリ完了後に次が実行可能）

### Sub-agent統合

`.claude/agents/task-executor.md`でTDDサイクル実行を支援：

**重要**: スラッシュコマンドからSub-agentを直接起動することはできません。以下の方法で使用します：

#### 使用方法

```bash
# 1. /task-specで仕様策定とタスク生成
/task-spec "ユーザー認証機能を実装したい"

# 2. 通常の会話でSub-agentに委任
> task-executor agentを使って、tasks/pbi-auth/todo-setup-1.md を実装してください

# または自動委任
> tasks/pbi-auth/todo-setup-1.md のタスクを実装してください
```

#### Task Executor Agentの特徴

- **TDDサイクル**: Red（異常系優先）→ Green（最小実装）→ Refactor
- **認知バイアス除去**: 正常:異常:エッジ = 2:5:3 の比率厳守
- **最小コンテキスト**: specs.md + タスクファイル + テストファイルのみ
- **自動記録**: tests/tdd-log.mdにRed→Green遷移を記録

## コマンド開発・修正時の注意

### コマンドファイルの構造

各`.md`ファイルはYAMLフロントマター + Markdown本文：
```markdown
---
description: コマンドの簡潔な説明（一覧表示用）
argument-hint: <required_arg> [--optional-flag]
allowed-tools: Bash, Read, Write, Edit, Glob
---

# コマンド詳細

実行内容、使用例、エラーハンドリングを記述
```

### 必須のGitHub CLIコマンド

```bash
gh issue view <N> --json title,body,url,updatedAt  # Issue取得
gh issue list --limit 100                          # 一覧
gh issue comment <N> --body "message"              # コメント投稿
```

### ファイル操作パターン

```bash
# 状態遷移（カテゴリを保持したまま）
find tasks/pbi-123 -name "todo-setup-*.md"
mv tasks/pbi-123/todo-setup-1.md tasks/pbi-123/wip-setup-1.md
mv tasks/pbi-123/wip-setup-1.md tasks/pbi-123/done-setup-1.md

# 進捗カウント
find tasks/pbi-123 -name "done-*.md" | wc -l
```

## トークン最適化設計思想

このプラグインの核心：
1. **Issue本体はローカル複製しない** - URLのみ保存、`gh issue view`で動的取得
2. **ファイル名 = 状態** - `{todo|wip|done}-{category}-N.md`でDB不要
3. **段階的読み込み** - リスト→選択→詳細の順に必要な情報のみ読む
4. **最小メタデータ** - YAMLフロントマターは必須項目のみ（目標: タスク100-150トークン）

## 生成されるファイルフォーマット（重要）

### tasks/pbi-N/README.md
```yaml
---
issue: 123
url: https://github.com/.../issues/123
phase: completed|in-progress|planning
---
## リファインメント履歴
### Group 1: 要件・制約 ✅
### Group 2: 技術設計 ✅
### Group 3: タスク構成 ✅
## タスク一覧
### Setup
- [x] done-setup-1.md
### Models
- [ ] todo-models-1.md
```

### tasks/pbi-N/todo-category-N.md
```yaml
---
parent: 123
category: setup|models|services|ui|tests
priority: high|medium|low
estimated_hours: 4
---
## やること
## 成功条件
## 技術仕様
## 制約
```

## 技術制約

**依存ツール**:
- Bash（コマンド実装）
- GitHub CLI（`gh`）必須
- 標準UNIXコマンド（find, mv, grep, cat）

**禁止事項**:
- データベース不使用（SQLite含む）
- GitHub API直接呼び出し禁止（`gh`経由のみ）
- Issue内容の完全ローカルコピー禁止

## Plugin配布時のチェックリスト

新しいバージョンをリリースする際：
1. **marketplace.jsonの更新**: `version`をセマンティックバージョニングで変更
2. **両方のコマンド同期**: `plugins/pbi-task-manager/commands/`と`.claude/commands/`を一致させる
3. **README.md更新**: 主要な変更点を記載
4. **動作確認**: 実際のGitHub Issueで全コマンドをテスト
   ```bash
   gh issue create --title "Test PBI" --body "Test"
   /task-refine <created_issue_number>
   /task-next <issue_number>
   /task-status <issue_number>
   /task-list
   /task-sync <issue_number>
   ```
5. **GitHubにpush & release**: tagを作成してリリースノートを記述
