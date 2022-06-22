# 環境構築

ここでは、ClubPortalをローカル環境で実行する為の環境構築の手順を解説します。

開発には以下のソフトウェアが必要です↓
- docker-compose
- yarn
- (もちろん) git

## バックエンド

### リポジトリのクローン

まずはバックエンドのリポジトリをcloneします。
```
git clone git@github.com:lc-tut/club-portal.git
```

### 設定ファイルの作成

次に、設定ファイル `config.toml` を作成します。
このファイルにはシークレット情報が含まれているので、LinuxClubのadminのみがアクセスできるGoogleDriveに保存してあります。
部長や会計など、club_adminフォルダにアクセスできる人にお願いしてファイルを貰って下さい。

> adminの方は、以下の場所から `config.toml` をダウンロードし、開発者に渡して下さい。
> ```
> (GoogleDriveの)
> club_admin/common_ClubPortal/backend_secret/config.toml
> ```

`config.toml` を入手できたら、それを `(リポジトリのルート)/cfg/` に置いて下さい。

続いて、`config.toml` をテキストエディタで開き、 `admin_emails` に自分のGmailアドレスを入力して下さい。そこに入力したメールアドレスでログインすると、ClubPortalを管理者アカウントで利用することができます。

最後に、 同 `cfg/` ディレクトリに `db_pass` というファイルを作成し、 `config.toml` の `mariadb_password=` 以降に記述されたパスワードを書き込んで下さい。
GoogleDriveに保存されている `config.toml` では `mariadb_password="pass"` となっているので、
```
echo "pass" > (リポジトリのルート)/cfg/db_pass
```
とすればOKです。
> もちろん、パスワードは(`config.toml`の`mariadb_password=`と`db_pass`の内容が一致していれば)好きに変更してもらってOkです。

最終的なフォルダ構成はこのようになります↓\
![image](https://gyazo.com/35f2d3f02e080a51579f049bbece3b22.png)

### docker-composeでAPIサーバーを起動

もし `docker-compose` がインストールされていない場合は、各々の環境に合わせてインストールして下さい。\
[Docker Compose のインストール](https://docs.docker.jp/compose/install.html)

ターミナルに `docker-compose --version` と打ち、バージョン情報が表示されればOKです。

ここまで来たら、以下のコマンドでAPIサーバーの起動/停止を行います。

```
起動:
docker-compose up -d --build

停止:
docker-compose down
```

> `docker-compose.yaml` では 「docker-composeファイル」のバージョンを `version: "3.8"` と指定しています。
> もしDockerのバージョンの古さが原因でエラーが出た場合は、docker や docker-compose のアップデートをして下さい。\
> [Composeファイル 互換表](https://docs.docker.jp/compose/compose-file/compose-versioning.html#compose-file-compatibility-matrix)

## フロントエンド (WIP)

### リポジトリのクローン

まずはフロントエンドのリポジトリをクローンします。
```
git clone git@github.com:lc-tut/club-portal-frontend.git
```

### yarnの準備

もしあなたの環境に `yarn` がインストールされていない場合はインストールして下さい。\
[Installation (Yarn1系)](https://classic.yarnpkg.com/en/docs/install#debian-stable)

ターミナルに `yarn --version` と入力してバージョン情報が表示されればOKです。

### 依存関係のインストール

以下を実行します（簡単！！）
```
yarn
```

リポジトリのルートに `node_modules` ディレクトリが作成されれば多分OKです。

### フロントエンドサーバーの起動

以下を実行してフロントエンドサーバーを起動します。
```
yarn run dev
```

恐らく自動的にブラウザが起動しますが、ブラウザのアドレス欄に `http://localhost:8000` を入力してもアクセスできます。

**ようこそ!!**
![image](https://gyazo.com/daa3cbdb55e85867510b69cc76e9d840.png)

このサーバーが起動している間は、コードを変更して保存をするだけで即座に反映されます（フロントエンドの場合）（サーバーの再起動が必要な時もある）。
サーバーを停止するにはターミナルで `Ctrl + C` を押すなどしてKeyboardInterruptを送信して下さい。