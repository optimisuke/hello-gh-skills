# hello-gh-skills

`gh skill` の publish / install を試す練習リポジトリ。

## スキル一覧

| スキル | 説明 |
|--------|------|
| [zenn-article-writer](skills/zenn-article-writer/SKILL.md) | 作業ログや agent との会話から Zenn 記事を書く |

## インストール方法

```bash
# Claude Code のユーザースコープにインストール
gh skill install <owner>/hello-gh-skills zenn-article-writer --agent claude-code --scope user

# プロジェクトスコープにインストール（.agents/skills/ に置く）
gh skill install <owner>/hello-gh-skills zenn-article-writer

# バージョンを固定してインストール
gh skill install <owner>/hello-gh-skills zenn-article-writer@v1.0.0
```

`<owner>` は自分の GitHub ユーザー名に置き換える。

## インストール済みスキルの確認

```bash
# Claude Code のスキル一覧
ls ~/.agents/skills/

# プロジェクトスコープ
ls .agents/skills/
```

## publish の手順

```bash
# 1. リポジトリを作成（未作成の場合）
gh repo create hello-gh-skills --public

# 2. 検証だけ（公開しない）
gh skill publish --dry-run

# 3. 対話式で公開（GitHub リリースを作成）
gh skill publish

# 4. バージョンを指定して公開（非対話）
gh skill publish --tag v1.0.0
```

publish すると自動的にリポジトリに `agent-skills` トピックが付き、`gh skill search` で検索できるようになる。

## スキルの検索・プレビュー

```bash
# キーワードで検索
gh skill search zenn

# インストール前に中身を確認
gh skill preview <owner>/hello-gh-skills zenn-article-writer
```
