# 各ディレクトリ・ファイルの概要

//TODO: 各設定ファイル(rcファイルなど)について記載する。

オンボーディング時は [pages](#pages) -> [components](#components) の順番で読むと分かりやすいと思います。
その後は必要に応じて目を通す感じで良いと思います。

「このディレクトリ何だ？」という時の、簡単なリファレンスとして利用して頂ければと。

ページ内のセクションはおおよそ辞書順になっています。

適宜GitHub Wikiのサイドバーを使うとページジャンプがしやすいと思います↓\
![image](https://user-images.githubusercontent.com/48763656/174991547-91af48fd-8c2f-4cae-8603-9782d3537c6c.png)

## .storybook

[StoryBook](https://storybook.js.org) 用のコードを格納する。

コンポーネントごとのStoryBook用ファイルは
`*.stories.tsx` という名前で [src/components](#components) 以下の各ディレクトリに作成される。

Storybook のページ: https://blog.linux.it.teu.ac.jp/club-portal-frontend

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
src直下のファイルについては以下の通り。

| ファイル | 説明 |
|-|-|
| app.tsx | Reactアプリケーションのルートコンポーネント。 |
| index.tsx | エントリーポイント的なファイル。 |
| router.tsx | URLとページの対応付け、すなわちルーティングを行う。 |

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

それぞれ1つのファイルが1つのページに対応している。
ページを構成するコンポーネント（部品）は [components](#components)ディレクトリに格納する。

| ファイル | 説明 |
|-|-|
| clubpage.tsx | サークル紹介ページ。<br>各サークルごとに活動内容や予定などの情報を掲載するためのページ。 |
| clubs.tsx | サークル一覧ページ。<br>サークル1つ1つをカードにして一覧表示するページ。検索・フィルター機能をもつ。 |
| error.tsx | エラー用ページ。 |
| favorites.tsx | お気に入りページ。<br>ユーザーがお気に入り登録したサークルが一覧で表示される。 |
| notfound.tsx | 404NotFound用ページ。 |
| top.tsx | ClubPortalのトップページ。 |
| index.ts | 必要なページコンポーネントのみexportする。 |

### pages/editor

編集者用ページを格納する。
編集内容ごとにページが分かれている。

| ファイル | 説明 |
|-|-|
| description.tsx | サークルの説明文を編集するページ。 |
| detail.tsx | サークルの詳細情報を編集するページ。<br>詳細情報とは、サークル紹介ページにおいて「詳細情報」と書かれた枠内に表示される情報群である。活動内容, 活動日時/場所, 連絡先など。 |
| icon.tsx | サークルアイコンを編集するページ。<br>アイコンはサークル一覧ページのカードに表示される。 |
| image.tsx | 掲載する画像を編集するページ。<br>サークル紹介ページにおいてカルーセルスライドで表示する画像の追加・削除を行う。 |
| link.tsx | 外部リンクを編集するページ。<br>TwitterやInstagramなどのリンクの追加・削除を行う。 |
| list.tsx | 編集者用ページのメニュー。<br>各編集者用ページへのリンクを表示する。 |
| schedule.tsx | 年間予定を編集するページ。 |
| video.tsx | 掲載される動画を編集するページ。<br>掲載する動画のYouTubeリンクを変更できる。 |

### reducer

Reactのカスタムリデューサーを格納する。

| Reducer | 説明 |
|-|-|
| timePlaceReducer | DetailEditor内のPlaceTimeEditorで使用される。<br>入力中のデータを管理するために使用する。 |

### static

静的なデータを格納する。
今の所はsvg画像のみが格納されている。

### types

TypeScriptのユーザー定義型のうち、比較的広範囲で利用されるものを格納する。

| ファイル | 説明 |
|-|-|
| api.ts | バックエンドのAPIと互換性のある型が定義されている。<br>APIを利用する際に使う。 |
| badge.ts | サークルの種類を表すバッジに関する型が定義されている。 |
| button.ts | ボタンに関する型が定義されている。 |
| clubs.ts | サークル一覧ページで利用される型が定義されている。 |
| description.ts | サークル紹介ページで利用される型が定義されている。 |
| editor.ts | 編集者用ページで利用される型が定義されている。 |
| header.ts | ヘッダーで利用される型が定義されている。 |
| icon.ts | アイコンに関する型が定義されている。 |
| reducer.ts | カスタムリデューサーで利用される型が定義されている。 |
| svg.d.ts | (要加筆) |
| utils.ts | 汎用的に使われるユーティリティ型が定義されている。 |

### utils

プロジェクト全体で汎用的に使われるユーティリティが格納されている。

| ファイル | 説明 |
|-|-|
| axios.ts | [axios](https://github.com/axios/axios)のラッパーが定義されている。 |
| consts.ts | 定数・共通して使用される連想配列などが定義されている。 |
| functions.ts | 何かを変換する関数などのユーティリティが定義されている。 |
