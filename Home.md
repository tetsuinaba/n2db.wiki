# Welcome to the n2db wiki!

## 概要
n2dbの使い方をまとめたページです。

## Setup
### 1. インストール
#### 1.1. 関連モジュール
まずはgoogle driveを扱うのに必要となるモジュール類を計算機にインストールする。

```
pip install gspread
pip install oauth2client
pip install --upgrade google-api-python-client
pip install PyDrive
```

#### 1.2. n2dbのインストール
Gitからn2dbをインストールします。
```
cd <インストールしたいdirectory>
git clone https://github.com/tetsuinaba/n2db n2db
```

### 2. Google APIのOAuthクライアント# の作成
ここにやり方が詳しく書いてある
[参考リンク : PythonでGoogleドライブに画像をアップロード -- https://qiita.com/akabei/items/f25e4f79dd7c2f754f0e](https://qiita.com/akabei/items/f25e4f79dd7c2f754f0e)

- 通常のGoogleアカウントを一つ用意する
- [Google Developers Console](https://console.developers.google.com/) にアクセス
- ダッシュボードからプロジェクトを作成
- 認証情報から「OAuthクライアントID」を作成
    - 「OAuthクライアントIDを作成するには、まず同意画面でサービス名を設定する必要があります。」と表示されたら"同意画面を設定"
    - OAuth同意画面から「ユーザーに表示するサービス名」を適当に入力
    - アプリケーションの種類 --> その他 (ここでそれ以外の選択肢を選ぶとどうなるのかは知らないです)
    - OAuthクライアントのIDとシークレットが表示される. 特にメモはいらない.
- 認証情報からJSONファイルをダウンロード (右側のダウンロードボタンから)
- Google Developers Console のライブラリから Google Drive API を有効にする
