# PBI Task Management Plugin for Claude Code

GitHub IssueをSingle Source of Truthとする、Claude Code用タスク管理プラグイン。

## 概要

Product Backlog Item（PBI）のリファインメント、タスク分解、実行を効率化するスラッシュコマンド集。トークン消費を最小化し、Claude Codeでの繰り返し作業を効率化します。

## 主な機能

- **3段階リファインメント**: Issue内容を段階的に詳細化（要件→技術設計→タスク分解）
- **カテゴリ依存管理**: Setup→Models→Services→UI→Testsの依存関係を自動管理
- **進捗追跡**: ファイル名ベースの状態管理（todo/wip/done）
- **GitHub連携**: Issue同期とコメント投稿
- **トークン最適化**: 従来方式の20-30%に削減

## クイックスタート

### 前提条件

- [Claude Code](https://claude.com/claude-code)
- [GitHub CLI](https://cli.github.com/) (`gh`コマンド)

### インストール

```bash
# 1. Marketplace追加
/plugin marketplace add https://github.com/yourusername/agents

# 2. Plugin インストール
/plugin install pbi-task-manager
```

### 基本的な使い方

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

## コマンド一覧

| コマンド | 説明 | オプション |
|---------|------|----------|
| `/task-refine` | IssueをPBIとしてリファインメント | `--group=N`, `--from=groupN`, `--edit=groupN` |
| `/task-next` | 次タスクを取得・実行 | `--category=CAT`, `--priority=high\|medium\|low` |
| `/task-status` | 進捗状況表示 | `--detail`, `--category=CAT` |
| `/task-list` | PBI/タスク一覧 | `--compact`, `--phase=PHASE`, `--category=CAT` |
| `/task-sync` | Issue同期 | `--force-rerefine`, `--preserve-completed` |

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
├── .claude-plugin/
│   └── marketplace.json       # Plugin registry
├── plugins/
│   └── pbi-task-manager/
│       ├── README.md
│       └── commands/          # スラッシュコマンド
│           ├── task-refine.md
│           ├── task-next.md
│           ├── task-status.md
│           ├── task-list.md
│           └── task-sync.md
└── tasks/
    └── pbi-{issue_number}/
        ├── .refine-progress.json    # リファインメント進捗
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

問題が発生した場合は、[Issue](https://github.com/yourusername/agents/issues)を作成してください。
