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
  - コラム: `README.md` について [※ 参照](#readmemd-参照)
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
- 応用リモート編 (GitHub)
  - GitHub から変更を取得する ( `pull` )
    - 補足: 後から GitHub のリポジトリと紐づけ ( `remote` )
  - `pull` する必要があるか調べる ( `fetch` )
  - `push` , `pull` 時のコンフリクトの解消
  - `push` した後でコミットを取り消す ( `revert` )
  - プルリクエストを行う
- その他便利機能
  - 作業内容を一時退避する ( `stash` )
  - 直前のコミットに後から追加する ( `commit --amend` )
  - 別のブランチでの修正を取り込む ( `cherry-pick` )
  - パッチファイルを作成する ( `diff` )
  - GitHub issues を活用する
- 付録: カリキュラム後、自走を行うための書籍 [※ 参照](#カリキュラム後自走を行うための書籍)

## `.gitignore` 参照

### gitignore.io

[https://www.toptal.com/developers/gitignore](https://www.toptal.com/developers/gitignore)

### Gitで不要なファイルを除外する：.gitignoreの完全ガイド

[https://zenn.dev/fumi_mizu/articles/6020666fedea10](https://zenn.dev/fumi_mizu/articles/6020666fedea10)

## `README.md` 参照

### 基本的な書き込みと書式設定の構文 - GitHub Docs

[https://docs.github.com/ja/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax](https://docs.github.com/ja/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

## カリキュラム後、自走を行うための書籍

### はじめてでもできる GitとGitHubの教科書 - 著:たにぐちまこと

[https://link.amazon/B07hqPD4J](https://link.amazon/B07hqPD4J)
