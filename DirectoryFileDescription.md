# 各ディレクトリ・ファイルの概要

キャッチアップ時は以下の順で読むと分かりやすいかも？
1. [src/components](#components)
2. WIP

ページ内のセクションはおおよそ辞書順になっています。

適宜GitHub Wikiのサイドバーを使うとページジャンプがしやすいと思います↓\
![image](https://user-images.githubusercontent.com/48763656/167218674-640a261a-8855-44ba-ac31-37ea35d9df71.png)

## .storybook

[StoryBook](https://storybook.js.org) 用のコードを格納する。

コンポーネントごとのStoryBook用ファイルは
`*.stories.tsx` という名前で [src/components](#components) 以下の各ディレクトリに作成される。

## dist

`yarn run build:prod` の出力先で、デプロイに必要なファイル一式が格納される。

本番環境へのデプロイの手順は [[ デプロイの手順 | Deploy ]] を参照。

`.gitignore` で除外されるため、GitHubには上がっていない。

## node_modules

nodeパッケージがインストールされる。

`.gitignore` で除外されるため（それはそう）、各々の環境で `yarn` を実行するなどしてパッケージのインストール・更新を行う。
開発環境のセットアップについては [[ 環境構築 | Setup ]] を参照。	

## src

ソースコード一式。

### components

ボタン, カード, テキスト表示エリアなどのComponent(部品)を格納するディレクトリ。
対して、pagesディレクトリにはコンポーネントの集合体であるPageを格納する。

### components/common

複数のPageから利用されるComponentを格納する。
カテゴリ, 用途ごとにディレクトリが分けられている。

| ディレクトリ | 説明 |
|-|-|
| Button | ボタンコンポーネント。<br>お気に入りボタンや編集者ページ用ボタンなども含む。 |
| ClubDescription | サークル紹介ページ用コンポーネント。<br>紹介文, 年間予定, カルーセルギャラリーなど。 |
| Clubs | サークル一覧ページ用コンポーネント。<br>カード, バッジ, フィルターエリアなど。 |
| Editor | 編集者ページ用コンポーネント。<br>現在使われていないものも多いので要整理(2022/05/07) |
| Icon | アイコンコンポーネント。<br>ロゴやデフォルトユーザーアイコンなど。 |

### components/global

全てのPageから利用されるComponentを格納する。
ファイルとディレクトリがある。

|| 説明 |
|-|-|
| ファイル | --- |
| LoadingPage.tsx | ロード時の「ぐるぐる」コンポーネント。 |
| Theme.tsx | ChakraUIのカスタムテーマを定義している。<br>名前付けされた色("text.main" など)やボタンの挙動など。 |
| ディレクトリ | --- |
| Footer/ | Footerを構成するコンポーネント群とFooterそのものが格納されている。 |
| Header/ | Headerを構成するコンポーネント群とHeaderそのものが格納されている。 |
| Route/ | 要加筆 |

### hooks

Reactのカスタムフックを格納している。

| Hook | 説明 |
|-|-|
| useAPI | バックエンドのAPIを呼び出す。 |
| useErrorToast | エラーメッセージ用トーストを作成する。 |
| useSuccessToast | 成功時メッセージ用のトーストを作成する。 |
| useOutletUser | `react-router-dom` の `useOutletContext` のラッパー。(要加筆) |
| useSession | 現在のセッションを取得する。 |

### pages

WIP