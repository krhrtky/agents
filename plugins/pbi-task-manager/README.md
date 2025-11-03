# PBI Task Manager Plugin

GitHub IssueをSingle Source of Truthとするタスク管理システム。Product Backlog Item（PBI）のリファインメント、タスク分解、実行をスラッシュコマンドで効率化します。

## 概要

このPluginは、トークン消費を最小化しながら、Claude Codeでの繰り返し作業を効率化することを目的としています。

### 主な機能

- **3段階リファインメント**: Issue内容を段階的に詳細化（要件→技術設計→タスク分解）
- **カテゴリ依存管理**: Setup→Models→Services→UI→Testsの依存関係を自動管理
- **進捗追跡**: ファイル名ベースの状態管理（todo/wip/done）
- **GitHub連携**: Issue同期とコメント投稿

## アーキテクチャ

### 3層構造

1. **Issue層**: GitHub Issueに保存されたPBI本体（Single Source of Truth）
2. **リファインメント層**: 3グループのマイクロステップ対話による段階的詳細化
3. **タスク層**: カテゴリ別（Setup→Models→Services→UI→Tests）の実装可能タスク

### リファインメント3グループ構成

#### Group 1: 要件・制約の確定（5-8分）
- 認証・処理方式の選択
- 機能範囲の決定
- セキュリティレベルの設定
- 非機能要件の確認

#### Group 2: 技術・アーキテクチャ設計（8-12分）
- 技術スタックの選択
- データ設計・モデル構造
- API設計・インターフェース
- UI/UX設計方針

#### Group 3: 実装・タスク構成（5-8分）
- タスク分解粒度の決定
- 実装優先順位の設定
- 依存関係の整理
- 最終タスクリストの確認

### カテゴリ依存関係

```
Setup → Models → Services → UI → Tests
  ↓      ↓        ↓        ↓     ↓
基盤   データ層   API層    UI層  品質保証
```

## インストール

```bash
# Marketplace追加
/plugin marketplace add https://github.com/yourusername/agents

# Plugin インストール
/plugin install pbi-task-manager
```

## 使用方法

### 基本ワークフロー

1. **リファインメント**: `/task-refine <issue_number>`
2. **タスク実行**: `/task-next [issue_number]`
3. **進捗確認**: `/task-status [issue_number]`
4. **一覧表示**: `/task-list`
5. **Issue同期**: `/task-sync <issue_number>`

### コマンド詳細

#### `/task-refine`
GitHub IssueをPBIとしてリファインメントし、実装可能なタスクに分解。

```bash
/task-refine 123                  # 全グループを順次実行
/task-refine 123 --group=1        # Group 1のみ実行
/task-refine 123 --from=group2    # Group 2から再開
/task-refine 123 --edit=group1    # Group 1のみ修正
```

#### `/task-next`
次に実行すべきタスクを取得して実行。カテゴリ依存関係を考慮。

```bash
/task-next                     # 全PBIから最適なタスクを選択
/task-next 123                 # PBI #123から次タスクを選択
/task-next 123 --category=models  # Models系タスクを優先
/task-next --priority=high     # 高優先度タスクのみ
```

#### `/task-status`
タスクの進捗状況を表示（カテゴリ・グループ情報含む）。

```bash
/task-status                   # 全PBI概要表示
/task-status 123               # PBI #123詳細表示
/task-status 123 --detail      # グループ履歴含む詳細表示
/task-status --category=setup  # Setup系タスクのみ
```

#### `/task-list`
すべてのPBIとタスクを一覧表示（フェーズ・カテゴリ別）。

```bash
/task-list                     # 詳細表示
/task-list --compact           # コンパクト表示
/task-list --phase=completed   # 完了PBIのみ
/task-list --category=models   # Models系に焦点
```

#### `/task-sync`
GitHub Issueの最新情報を同期してタスクとの整合性を確認。

```bash
/task-sync 123                      # 標準同期
/task-sync 123 --force-rerefine     # 強制リファインメント
/task-sync 123 --preserve-completed # 完了タスク保護
```

## ディレクトリ構造

```
project-root/
├── .claude-plugin/
│   └── marketplace.json
├── plugins/
│   └── pbi-task-manager/
│       ├── README.md
│       └── commands/
│           ├── task-refine.md
│           ├── task-next.md
│           ├── task-status.md
│           ├── task-list.md
│           └── task-sync.md
└── tasks/
    └── pbi-{issue_number}/
        ├── .refine-progress.json
        ├── README.md
        ├── todo-{category}-{N}.md
        ├── wip-{category}-{N}.md
        └── done-{category}-{N}.md
```

## トークン最適化戦略

1. **Issue本体はローカル複製しない**: URLのみ保存、必要時に`gh issue view`で取得
2. **ファイル名で状態管理**: `todo-*.md` / `wip-*.md` / `done-*.md`
3. **段階的読み込み**: リスト表示 → 選択 → 詳細読み込み
4. **最小限のメタデータ**: YAMLフロントマターは必要最小限

### ファイルサイズ目標

- `README.md`: 50-100トークン
- `task-{N}.md`: 100-150トークン
- トータル削減目標: 従来方式の20-30%

## 必須コマンド

### GitHub CLI

```bash
gh issue view <issue_number> --json title,body,url,updatedAt
gh issue list --limit 100
gh issue comment <issue_number> --body "タスク完了: ..."
```

## 技術スタック

- Bash script（スラッシュコマンド実装）
- GitHub CLI (`gh`コマンド必須)
- 標準UNIXコマンド（cat, grep, ls, mv, mkdir, find）

## 制約

- データベース使用禁止（SQLite含む）
- 外部API直接呼び出し禁止（GitHub CLI経由のみ）
- Issue内容のローカル完全コピー禁止
- 新規ファイル作成は必要最小限

## ライセンス

MIT

## 貢献

Issue、Pull Request歓迎。

## 参考

- [GitHub CLI](https://cli.github.com/)
- [Claude Code Documentation](https://docs.claude.com/en/docs/claude-code/overview)
