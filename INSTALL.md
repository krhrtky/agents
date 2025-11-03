# インストールガイド

PBI Task Manager Pluginのインストール方法を説明します。

## 前提条件

### 必須

1. **Claude Code**
   - [Claude Code](https://claude.com/claude-code)をインストール済み

2. **GitHub CLI**
   ```bash
   # macOS
   brew install gh

   # Linux
   sudo apt install gh  # Debian/Ubuntu
   sudo dnf install gh  # Fedora

   # Windows
   winget install GitHub.cli
   ```

3. **GitHub認証**
   ```bash
   gh auth login
   ```

## インストール方法

### 方法1: Pluginとしてインストール（推奨）

wshobson/agents のpluginアーキテクチャを使用する場合：

```bash
# 1. Marketplace追加
/plugin marketplace add https://github.com/yourusername/agents

# 2. Plugin インストール
/plugin install pbi-task-manager
```

### 方法2: 直接コピー

既存のClaude Codeプロジェクトに直接統合する場合：

```bash
# 1. リポジトリをクローン
git clone https://github.com/yourusername/agents.git
cd agents

# 2. プロジェクトディレクトリにコマンドをコピー
cp -r .claude/commands/* /path/to/your/project/.claude/commands/

# または plugins ディレクトリをコピー
cp -r plugins /path/to/your/project/
cp -r .claude-plugin /path/to/your/project/
```

### 方法3: Git Submoduleとして追加

プロジェクトの一部として管理する場合：

```bash
# プロジェクトディレクトリで実行
cd /path/to/your/project

# Submodule追加
git submodule add https://github.com/yourusername/agents.git .claude-plugins/pbi-task-manager

# コマンドをシンボリックリンク
ln -s .claude-plugins/pbi-task-manager/plugins/pbi-task-manager/commands/* .claude/commands/
```

## 動作確認

インストール後、以下のコマンドで動作確認：

```bash
# コマンド一覧を表示
/help

# task-refine コマンドが利用可能か確認
# （実行せずにヘルプを確認）
```

## 初期設定

### 1. GitHub リポジトリの準備

```bash
# プロジェクトディレクトリで初期化
mkdir tasks
git add .
git commit -m "Initialize PBI task management structure"
```

### 2. テスト用Issueの作成

```bash
# GitHub CLI でテスト用Issueを作成
gh issue create --title "Test: ユーザー認証機能" --body "テスト用のIssueです"
```

### 3. リファインメントの実行

```bash
# 作成したIssue番号を使用
/task-refine <issue_number>
```

## トラブルシューティング

### GitHub CLIが認証されていない

```bash
# 認証状態を確認
gh auth status

# 再認証
gh auth login
```

### コマンドが見つからない

1. `.claude/commands/` ディレクトリの存在確認
   ```bash
   ls -la .claude/commands/
   ```

2. コマンドファイルのパーミッション確認
   ```bash
   chmod +r .claude/commands/*.md
   ```

### tasksディレクトリの作成

```bash
# プロジェクトルートに作成
mkdir -p tasks
```

### Issue取得エラー

```bash
# Issue存在確認
gh issue view <issue_number>

# リポジトリの確認
gh repo view
```

## アンインストール

### Plugin方式の場合

```bash
/plugin uninstall pbi-task-manager
/plugin marketplace remove https://github.com/yourusername/agents
```

### 直接コピーの場合

```bash
# コマンドファイルを削除
rm -rf .claude/commands/task-*.md

# Pluginディレクトリを削除
rm -rf plugins/pbi-task-manager
rm -rf .claude-plugin
```

### Submodule方式の場合

```bash
# Submodule削除
git submodule deinit .claude-plugins/pbi-task-manager
git rm .claude-plugins/pbi-task-manager
rm -rf .git/modules/.claude-plugins/pbi-task-manager

# シンボリックリンク削除
rm .claude/commands/task-*.md
```

## 次のステップ

1. [README.md](README.md) で基本的な使い方を確認
2. [plugins/pbi-task-manager/README.md](plugins/pbi-task-manager/README.md) で詳細な機能を確認
3. 実際のGitHub Issueでリファインメントを試す

## サポート

問題が発生した場合は、[Issue](https://github.com/yourusername/agents/issues)を作成してください。
