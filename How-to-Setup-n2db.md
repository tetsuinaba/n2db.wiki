# 概要
n2dbのSetup方法をまとめたページです。

# Setup
## 1. インストール
### 1.1. 関連モジュール
まずはgoogle driveを扱うのに必要となるモジュール類を計算機にインストールする。

```
pip install gspread
pip install oauth2client
pip install --upgrade google-api-python-client
pip install PyDrive
```

### 1.2. n2dbのインストール
Gitからn2dbをインストールします。
```
cd <インストールしたいdirectory>
git clone https://github.com/tetsuinaba/n2db n2db
```

## 2. Google APIのOAuthクライアント の作成
Google APIを使用するためのアカウントを作成します。

ここにやり方が詳しく書いてある

[参考リンク : PythonでGoogleドライブに画像をアップロード -- https://qiita.com/akabei/items/f25e4f79dd7c2f754f0e](https://qiita.com/akabei/items/f25e4f79dd7c2f754f0e)

### 手順はこんな感じ
- 通常のGoogleアカウントを一つ用意する
- [Google Developers Console](https://console.developers.google.com/) にアクセス
- ダッシュボードからプロジェクトを作成
- 認証情報から「OAuthクライアントID」を作成
    - 「OAuthクライアントIDを作成するには、まず同意画面でサービス名を設定する必要があります。」と表示されたら"同意画面を設定"
    - OAuth同意画面から「ユーザーに表示するサービス名」を適当に入力
    - アプリケーションの種類 --> その他 (ここでそれ以外の選択肢を選ぶとどうなるのかは知らないです)
    - OAuthクライアントのIDとシークレットが表示される. コピッておくと後で少し楽.
- 認証情報からJSONファイルをダウンロード (右側のダウンロードボタンから)
- Google Developers Console のライブラリから Google Drive API を有効にする

## 3. 初期設定をする
### 3.1. settings.yamlの作成
```n2db/``` に以下の内容のファイル = settings.yaml を作成する.

pydriveで認証を行うときにこのファイルがデフォルトで参照される.

< >で囲んである3箇所をそれぞれのものに書き換えて作成.
- クライアントID : 2節で表示されたID. コピッてなかったらjsonファイルに書いてある.
- クライアントシークレット : こちらも先ほど作成されたやつ. 同じくjsonファイルに書いてある.
- credentials.json : pydriveの認証の時に参照されるjsonファイルの名前.
    - 最初に認証する時はこのファイルは存在しなくていい  --> 認証後に指定した名前でjsonファイルが生成される.
    - ```n2db/``` 以外の場所からデータベースを操作したい場合はここを絶対パスで指定しないとFileNotFoundError吐かれます.
    - 後で編集しても大丈夫. = 最初は"credentials.json"にしておいて、認証後に絶対パスに書き換える(私はこれでやりました).

yaml:settings.yaml
```
client_config_backend: settings
client_config:
  client_id: <クライアントID>
  client_secret: <クライアントシークレット>

save_credentials: True
save_credentials_backend: file
save_credentials_file: <credentials.json>

get_refresh_token: True

oauth_scope:
  - https://www.googleapis.com/auth/drive.file
  - https://www.googleapis.com/auth/drive.install
```

### 3.2. 1回認証を行なってみる
一番最初に認証した際はWebページに飛んで認証許可をする必要がある.

Ipythonなどで以下の内容を流してみると、自動的にWebページに飛ぶ.

指示に従って、許可ボタンを押せばok

自動的にcredentials.jsonも作られているはず.

この認証後、一定時間(~5分くらい?)経たないと再度アクセスできないことがあるようです. 

もしその症状が出たら、少し待ちましょう.

```python:InitialAuth.py
from pydrive.auth import GoogleAuth
from pydrive.drive import GoogleDrive

gauth = GoogleAuth()
gauth.CommandLineAuth()
drive = GoogleDrive(gauth)
```

#### 4. drive上にディレクトリを展開する
- install.py を作成して、一度にできるようにする. 現在開発中です.
    - Monitor以上層と受信機PJTはすでに動作確認済みです.

- 各テーブルのconfigファイルにcolumnの情報を一括で追記するスクリプトも要開発.

これにて Setup は終了です. お疲れ様でした.
