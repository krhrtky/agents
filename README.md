# PBI Task Management Plugin for Claude Code

GitHub IssueをSingle Source of Truthとする、Claude Code用タスク管理プラグイン。

## 概要

Product Backlog Item（PBI）のリファインメント、タスク分解、実行を効率化するスラッシュコマンド集。トークン消費を最小化し、Claude Codeでの繰り返し作業を効率化します。

## 主な機能

- **2つのワークフロー**: GitHub Issueベース + プロンプトベースの仕様策定
- **網羅的仕様策定**: TDD前提でネガティブチェック・認知バイアス除去を統合
- **3段階リファインメント**: Issue内容を段階的に詳細化（要件→技術設計→タスク分解）
- **カテゴリ依存管理**: Setup→Models→Services→UI→Testsの依存関係を自動管理
- **進捗追跡**: ファイル名ベースの状態管理（todo/wip/done）
- **GitHub連携**: Issue同期とコメント投稿
- **TDD Sub-agent**: task-executor agentでTDDサイクル実行を支援
- **トークン最適化**: 従来方式の20-30%に削減

## クイックスタート

### 前提条件

- [Claude Code](https://claude.com/claude-code)
- [GitHub CLI](https://cli.github.com/) (`gh`コマンド)

### インストール

```bash
# 1. Marketplace追加
/plugin marketplace add https://github.com/krhrtky/agents

# 2. Plugin インストール
/plugin install pbi-task-manager
```

### 基本的な使い方

#### ワークフロー1: GitHub Issueベース

```bash
# 1. GitHub IssueをPBIとしてリファインメント
/task-refine 123

# 2. 次のタスクを取得して実行
/task-next 123

# 3. 進捗確認
/task-status 123

# 4. PBI一覧表示
/task-list

# 5. Issue同期
/task-sync 123
```

#### ワークフロー2: プロンプトベース（新機能）

```bash
# 1. プロンプトで要望を記述し、対話的に仕様策定（TDD + ネガティブチェック）
/task-spec "ユーザー認証機能を実装したい"

# 2. task-executor agentでタスクを実行
> task-executor agentを使って、tasks/pbi-auth/todo-setup-1.md を実装してください

# または通常の会話で実行（Claudeが自動的に適切なagentに委任）
> tasks/pbi-auth/todo-setup-1.md のタスクを実装してください

# 3. 進捗確認
/task-status auth-feature
```

## コマンド一覧

| コマンド | 説明 | オプション |
|---------|------|----------|
| `/task-refine` | IssueをPBIとしてリファインメント | `--group=N`, `--from=groupN`, `--edit=groupN` |
| `/task-spec` | **[NEW]** プロンプトベースで網羅的仕様策定（TDD+ネガティブチェック） | `--id=custom-id` |
| `/task-next` | 次タスクを取得・表示 | `--category=CAT`, `--priority=high\|medium\|low` |
| `/task-status` | 進捗状況表示 | `--detail`, `--category=CAT` |
| `/task-list` | PBI/タスク一覧 | `--compact`, `--phase=PHASE`, `--category=CAT` |
| `/task-sync` | Issue同期 | `--force-rerefine`, `--preserve-completed` |

### `/task-spec` の特徴（新機能）

#### 網羅的仕様策定
- **正常系**: 期待される動作を定義
- **異常系**: 失敗シナリオを体系的に洗い出し
- **エッジケース**: 境界値・特殊入力を網羅
- **セキュリティ**: XSS、SQLインジェクション等の脅威分析

#### 認知バイアス除去
- **確証バイアス**: 「うまくいくはず」→「どこで壊れるか」
- **正常系偏重**: 正常:異常:エッジ = 2:5:3 の比率
- **楽観バイアス**: 「たぶん大丈夫」→「証明されるまで信用しない」
- **可用性バイアス**: 「よくあるケース」+「レアだが致命的」を両方網羅

#### TDD統合
- 確定した仕様から失敗するテストを自動生成
- Red→Green→Refactorサイクルの記録
- テストカバレッジ目標（行90%、分岐85%、異常系100%）

#### 生成される成果物
```
tasks/pbi-{id}/
├── specs.md          # 仕様書（対話履歴含む）
├── tests/            # Red状態のテスト群
│   ├── spec-test-positive-1.md
│   ├── spec-test-negative-1~5.md
│   └── spec-test-edge-1~3.md
└── todo-*.md         # 各タスク（異常系・エッジケース考慮）
```

### Task Executor Sub-agent

TDDサイクルに従ってタスクを実行する専門エージェント（`.claude/agents/task-executor.md`）を提供。

#### 使用方法

```bash
# 明示的にtask-executor agentを指定
> task-executor agentを使って、tasks/pbi-auth/todo-setup-1.md を実装してください

# または通常の会話（自動委任）
> tasks/pbi-auth/todo-setup-1.md のタスクを実装してください
```

#### 実行プロセス

1. **コンテキスト理解**: specs.md + タスクファイル + テストファイルを読み込み
2. **Red Phase**: 異常系優先で失敗するテストを作成（正常:異常:エッジ = 2:5:3）
3. **Green Phase**: 異常系→エッジケース→正常系の順で最小実装
4. **Refactor Phase**: テストGreen維持しながらコード改善
5. **記録**: tests/tdd-log.mdに記録、タスクをdone-*.mdに移動

#### 特徴

- **認知バイアス除去**: 異常系を先に実装し、確証バイアスを排除
- **セキュリティ重視**: specs.md#セキュリティ考慮事項を全て遵守
- **網羅性**: 異常系カバレッジ100%を目指す
- **最小コンテキスト**: 必要なファイルのみ読み込みトークン最適化

## アーキテクチャ

### 3層構造

```
Issue層 (GitHub Issue - Single Source of Truth)
    ↓
リファインメント層 (3グループの段階的詳細化)
    ├── Group 1: 要件・制約の確定
    ├── Group 2: 技術・アーキテクチャ設計
    └── Group 3: 実装・タスク構成
    ↓
タスク層 (カテゴリ別実装タスク)
    Setup → Models → Services → UI → Tests
```

### ディレクトリ構造

```
project-root/
├── .claude/
│   ├── agents/                # NEW: Sub-agent定義
│   │   └── task-executor.md   # TDD実行専門エージェント
│   └── commands/              # スラッシュコマンド（後方互換）
│       └── task-spec.md
├── .claude-plugin/
│   └── marketplace.json       # Plugin registry
├── plugins/
│   └── pbi-task-manager/
│       ├── README.md
│       └── commands/          # スラッシュコマンド
│           ├── task-refine.md
│           ├── task-spec.md   # NEW: プロンプトベース仕様策定
│           ├── task-next.md
│           ├── task-status.md
│           ├── task-list.md
│           └── task-sync.md
└── tasks/
    └── pbi-{id}/              # issue番号 or カスタムID
        ├── .refine-progress.json    # リファインメント進捗
        ├── specs.md                 # NEW: 網羅的仕様（正常系+異常系+エッジケース）
        ├── tests/                   # NEW: TDDテストファイル
        │   ├── spec-test-positive-1.md
        │   ├── spec-test-negative-1.md
        │   ├── spec-test-edge-1.md
        │   └── tdd-log.md
        ├── README.md                # PBI概要、タスク一覧
        ├── todo-{category}-{N}.md   # 未着手タスク
        ├── wip-{category}-{N}.md    # 実行中タスク
        └── done-{category}-{N}.md   # 完了タスク
```

## トークン最適化

- **Issue本体はローカル複製しない**: URLのみ保存、必要時に`gh issue view`で取得
- **ファイル名で状態管理**: `todo-*.md` / `wip-*.md` / `done-*.md`
- **段階的読み込み**: リスト表示 → 選択 → 詳細読み込み
- **最小限のメタデータ**: YAMLフロントマターは必要最小限

### ファイルサイズ目標

- `README.md`: 50-100トークン
- `task-{N}.md`: 100-150トークン
- **トータル削減目標**: 従来方式の20-30%

## 使用例

### 新規PBIのリファインメントから完了まで

```bash
# 1. リファインメント（3段階の対話的実行）
/task-refine 123

# 2. タスク実行（カテゴリ依存を考慮した順次実行）
/task-next 123
# Setup → Models → Services → UI → Tests の順に実行

# 3. 進捗確認
/task-status 123

# 4. Issue更新時の同期
/task-sync 123

# 5. 全体確認
/task-list
```

## 技術スタック

- **スクリプト**: Bash
- **CLI**: GitHub CLI (`gh`)
- **コマンド**: 標準UNIX（cat, grep, ls, mv, mkdir, find）

## 制約

- データベース使用禁止（SQLite含む）
- 外部API直接呼び出し禁止（GitHub CLI経由のみ）
- Issue内容のローカル完全コピー禁止
- 新規ファイル作成は必要最小限

## Plugin開発

このリポジトリは [wshobson/agents](https://github.com/wshobson/agents) のpluginアーキテクチャを参考にしています。

### Plugin構造

```json
{
  "name": "pbi-task-manager",
  "source": "plugins/pbi-task-manager",
  "version": "1.0.0",
  "commands": [
    "commands/task-refine.md",
    "commands/task-spec.md",
    "commands/task-next.md",
    "commands/task-status.md",
    "commands/task-list.md",
    "commands/task-sync.md"
  ]
}
```

### カスタマイズ

1. `.claude-plugin/marketplace.json` でplugin情報を編集
2. `plugins/pbi-task-manager/commands/` 配下のコマンドファイルを編集
3. 新しいコマンドを追加する場合は `marketplace.json` の `commands` 配列に追加

## ライセンス

MIT

## 貢献

Issue、Pull Request歓迎。

## リファレンス

- [GitHub CLI](https://cli.github.com/)
- [Claude Code Documentation](https://docs.claude.com/en/docs/claude-code/overview)
- [wshobson/agents](https://github.com/wshobson/agents) - Plugin architecture reference

## サポート

問題が発生した場合は、[Issue](https://github.com/krhrtky/agents/issues)を作成してください。
