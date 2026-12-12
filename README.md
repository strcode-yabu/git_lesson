# Git レッスン

- 2026.12.15 S.Yabunaka@strCode

## カリキュラム

- イントロ
  - Git とは
  - GitHub とは
  - SourceTree とは
    - インストールから設定、 GitHub との連携まで
- 基礎編
  - GitHub でリポジトリ ( `my_git_lesson` ) を作ってみる (Private リポジトリ作成)
  - GitHub からのリポジトリの取り込み ( `clone` )
  - コードを変更してみる
  - `.gitignore` でファイルを除外する [※ 参照](#gitignore-参照)
  - 変更をリポジトリに反映する ( `add` , `commit` )
  - リポジトリ内の変更を GitHub にアップしてみる ( `push` )
  - コラム: `README.md` について
- 基礎発展編 (ブランチ)
  - ブランチを切ってみる ( `branch` )
  - ブランチを切り替えてみる ( `checkout ブランチ名` )
  - ブランチでコミットしてみる
  - ブランチから `master` に合流してみる ( `merge` )
  - 不要になったブランチを削除する ( `-d` , `-D` )
  - ファストフォワードについて
  - コンフリクトの解消について
- 応用編
  - 変更を取り消し ( `checkout` )
  - コミットの取り消し ( `log` / `reset` )
  - タグを利用する ( `tag` )

## `.gitignore` 参照

### gitignore.io

[https://www.toptal.com/developers/gitignore](https://www.toptal.com/developers/gitignore)

### Gitで不要なファイルを除外する：.gitignoreの完全ガイド

[https://zenn.dev/fumi_mizu/articles/6020666fedea10](https://zenn.dev/fumi_mizu/articles/6020666fedea10)