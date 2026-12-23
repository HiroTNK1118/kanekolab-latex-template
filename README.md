# kanekolab-latex-template

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

東京農工大学・金子研究室の卒業論文・修士論文を執筆するためのLaTeXテンプレートと実行環境です。DockerとVisual Studio CodeのDev Containersを使用するため、ホスト側にTeX Liveをインストールせずに執筆・ビルドできます。

## 特長

- LuaLaTeXによる日本語組版
- 卒論用・修論用のLaTeXクラス
- 章ごとに分割された原稿と、日本語対応のjIEEEtran参考文献スタイル
- ~~textlint拡張機能による日本語文章のチェック~~
  - 使用頻度が低かったため26.2.x-でtextlintは廃止
- latexindentによるフォーマットが可能

## 必要な環境

- Windows 10以降
- Visual Studio Code
- Docker Desktop（WSL 2バックエンド）
- Dev Containers拡張機能

Docker Desktopの利用にWSLが必要な場合は、PowerShellで`wsl --install`を実行してWindowsを再起動してください。詳細は[WSLの公式ドキュメント](https://learn.microsoft.com/ja-jp/windows/wsl/install)および[Docker Desktop](https://www.docker.com/ja-jp/products/docker-desktop/)を参照してください。

## セットアップ

本リポジトリはテンプレートリポジトリのため、自分のGitHubアカウントにこのテンプレートから新規リポジトリを作成し、それをクローンして使用してください。

```bash
git clone https://github.com/<your-github-name>/<your-repository-name>.git
```

1. Visual Studio Codeでリポジトリのフォルダーを開きます。
2. 「コンテナーで再度開く」またはコマンドパレットの「Dev Containers: Reopen in Container」を選択します。
3. 初回はDockerイメージの取得とコンテナーの作成が行われます。完了後、コンテナー内で作業します。

DevContainerにはLaTeX Workshop、Git Graph、textlint拡張機能が設定されています。初回起動にはネットワーク接続と、イメージのダウンロード・構築に必要なディスク容量が必要です。

## 執筆の始め方

### 論文情報を設定する

`main.tex`冒頭のコマンドを自分の情報に書き換えます。卒論用クラスでは顔写真のパスも指定します。

```latex
\newcommand{\myNameJa}{氏名}
\newcommand{\myNameEn}{Name SURNAME}
\newcommand{\studentNumber}{学籍番号}
\newcommand{\yearOfEnrollment}{入学年度}
\newcommand{\titleJa}{日本語タイトル}
\newcommand{\titleJaLarge}{表紙用タイトル}
\newcommand{\titleEn}{English title}
\newcommand{\titleEnLarge}{English title for the cover}
\newcommand{\dateOfSubmission}{提出日}
\newcommand{\yearOfGraduation}{卒業年度または修了年度}
\newcommand{\dateOfSubmissionAbs}{要旨提出日}
\newcommand{\teacherName}{指導教員名}
\newcommand{\thesisPortrait}{./figures/portrait.jpg}
```

`\titleJaLarge`と`\titleEnLarge`は表紙用です。タイトルが長い場合はテンプレートの例のように改行を入れて調整します。卒論では`\documentclass{classes/bthesis}`を使い、修論では`\documentclass{classes/mthesis}`に切り替えます。修論用クラスでは顔写真を使用しません。

### 本文と参考文献を編集する

本文は`sections/`内のファイルに分割されています。章の順序は`main.tex`に列挙された章読み込み行の順番で決まります。

```latex
\subfile{sections/intro.tex}
\subfile{sections/relatedwork.tex}
\subfile{sections/method.tex}
```

章を追加する場合は`sections/`にファイルを作成し、同様に`main.tex`へ読み込みを追加します。

```latex
\subfile{sections/newchapter.tex}
```

章ファイルは次のように親文書を指定し、本文を`document`環境内に記述します。

```latex
% !TEX root = ../main.tex
\documentclass[main]{subfiles}

\begin{document}
\chapter{章タイトル}
本文をここに記述します。
\end{document}
```

図は`figures/`に置き、本文から相対パスで読み込みます。参考文献は`references.bib`にBibTeX形式で追加し、本文では`\cite{citation-key}`の形式で引用します。使用するスタイルファイルは`jIEEEtran.bst`です。

## PDFの作成

DevContainer内のVS Codeで`main.tex`を開き、LaTeX Workshopの「Build LaTeX project」を実行します。ターミナルから作成する場合は、リポジトリのルートで次を実行します。

```bash
latexmk main.tex
```

`.latexmkrc`でLuaLaTeXを使う設定になっており、参考文献を含む複数回のコンパイルもlatexmkが処理します。生成されるPDFは`main.pdf`です。

## 補助スクリプト

DevContainer内のターミナルから実行します。

- `bash bin/linter.sh`：LaTeXソースをlatexindentで整形します。実行前に変更を保存し、実行後に差分を確認してください。
- `bash bin/svg2pdf.sh`：リポジトリ内のSVG画像をInkscapeでPDFに変換します。
- textlint：VS Codeのtextlint拡張機能で日本語原稿を検査します。ルールは`.textlintrc`と`prh.yml`で設定されています。

## 主なファイル

| パス                              | 用途                             |
| --------------------------------- | -------------------------------- |
| `main.tex`                        | 論文情報、章の読み込み、文献設定 |
| `classes/bthesis.cls`             | 卒論用クラス                     |
| `classes/mthesis.cls`             | 修論用クラス                     |
| `sections/`                       | 要旨、各章、謝辞、付録           |
| `references.bib`                  | 参考文献データベース             |
| `jIEEEtran.bst`                   | 日本語対応の参考文献スタイル     |
| `.devcontainer/devcontainer.json` | DevContainerと拡張機能の設定     |
| `.latexmkrc`                      | LaTeXのビルド設定                |

## 困ったときは

- コンテナーを起動できない場合は、Docker Desktopが起動していることと、WSL 2が利用可能であることを確認してください。
- ビルドできない場合は、DevContainer内で開いていること、`main.tex`を開いていること、ログにLaTeXエラーがないことを確認してください。
- 図が表示されない場合は、ファイル名の大文字・小文字と`main.tex`からの相対パスを確認してください。
- 参考文献が反映されない場合は、引用キーと`references.bib`のエントリーキーが一致していることを確認し、再度ビルドしてください。

## ライセンス

本リポジトリはCC0 1.0 Universalで公開されています。詳細は[LICENSE](LICENSE)を参照してください。
