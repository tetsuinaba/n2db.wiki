# 概要
n2db の使い方や内容などを説明するページ.

## 基本的なあれやこれや
### 1. n2db モジュールの構成
- n2db.py : メインスクリプト. ユーザーは基本的にここを使う

- n2gdrive.py : Pydrive を扱うためのモジュール

- n2gspread.py : gspread を扱うためのモジュール

- install.py : 初期のディレクトリ構成をsetupするスクリプト. 現段階でも受信機系はテスト済. 今後要検討.

### 2. n2dbによるGoogle driveの管理
- Google drive は各ファイルに ID が振ってある. そのIDを指定することでファイルを取得する.
    - フォルダ内にファイルやフォルダを作成する場合は親フォルダのIDが必要.

- いちいちdrive上でフォルダIDを検索するのがめんどくさいので、ローカルのconfigファイルでフォルダのIDを管理.
    - 更新したconfigファイルはその都度drive上にもuploadして更新

- MimeTypeを指定することでファイルの種類を指定することができる.

### 3. directory 構造
- configファイルの中身は今度別のページを作ります.
#### Drive
```
/Mydrive/NECST_FILE_IO/Monitor/Project/Table/year/month/"Table-yyyymmdd"
                                  |      |
                                  |      L Tablename.cnf                       
                                  L PROJECTname.cnf
                                  L n2db.cnf
```

#### Local
```
n2db/config/Project/Tablename.cnf
                |     |
                |     L PROJECTname.cnf
                L n2db.cnf
```

## 動作環境
- Python 3.6.1, anaconda3-4.4.0

# How to use
## 1. アカウントの認証
- アカウントの認証を行うには、n2db.authorize()を使用する.
    - pydrive と gspread 両方の認証をします

- __init__の中ではauthorizeしないようにしてます(なんとなくです、変更したほうがいい?)

- ある程度時間が経つと、アクセストークンの期限切れで再度認証が必要になる (?)

```python
import n2db

db = n2db.n2db()
db.authorize()
```

## 2. データの書き込み
### n2db.INSERT
n2db.INSERT(pjt, table, data, wks_num=1)

- １列目にタイムスタンプを含むリスト型 or Numpy array型のデータを投げ込むと日付ごとにSpreadsheetに追加していってくれる.

- その日のSheetが無かったら自動的に作成する

- その月のフォルダや年のフォルダが無かった場合も自動で作成 --> configファイルにidを自動記入

#### parameters
- pjt : project name
    - Type : string
    - example : "NASCORX", "Telescope" "Generator"
- table : table name
    - Type : string
    - example : "SIS", "Cryo", "Amb"
- data : monitor data. 
    - Type : list or numpy-array
    - example : [ [ "2017-12-04 10:10:10",1,1,1], ["2017-12-05 10:10:10",1,1,1],["2017-12-05 11:10:10",1,1,1 ] ]
    - timestamp : "YYYY-mm-dd HH:MM:SS". pandas で 解読するので結構融通は効くかも??
- wks_num : 書き込むワークシートの番号. 基本的に指定しないほうが管理が複雑にならないと思われる.
    - Type : int
    - default : 1

#### Sample Code
```python
import n2db

db = n2db.n2db()
db.authorize(json='credentials_n2db.json')

data = []
data.append(['2017-12-05 01:11:00', 1])
data.append(['2017-12-05 02:11:00', 2])

db.INSERT(pjt='NASCORX', table='SIS', data=data)
```

## 3. データの読み込み
### n2db.SELECT
n2db.SELECT(table, start, end)

- 指定した期間中のデータを取得して返すメソッド

- 現在は時分まで細かくデータを分割する使用にはなっていない. 必要そうなら追加で要開発.
    - つまり、start dateの最初 ~ end day の最後のデータまで返してくる

- 返ってきたリストは全て文字列型になっていることに注意してください
    - (gspreadがこの返し方だったので. 数値がfloatなどに変換が必要ならここも要開発)
    - ただ、文字列のままでもmatplotlibのplotでうまくやってくれるようなのでそこまで致命的でない??

#### parameters
- table : table name
    - Type : string
- start : start datetime to get data
    - Type : string
    - format : "YYYY-mm-dd HH:MM:SS" . pandasを使っているので~(以下略). 時分は現在のバージョンだとなくてもok.
- end : end datetime to get data
    - Type : string
    - format : "YYYY-mm-dd HH:MM:SS"

#### returns
- data : 
    - Type : string list
    - example : see sample code

#### Sample Code
```python
import n2db

db = n2db.n2db()
db.authorize()

data = db.SELECT(table='SIS', start='2017-12-05', end='2017-12-06')

data
# [['2017-12-05 1:11:00', '1', '2', '3', '4', '5'],
#  ['2017-12-05 2:11:00', '2', '3', '4', '5', '6'],
#  ['2017-12-05 1:11:00', '1', '2', '3', '4', '5'],
#  ['2017-12-05 2:11:00', '2', '3', '4', '5', '6'],
#  ['2017-12-05 1:11:00', '1', '2', '3', '4', '5'],
#  ['2017-12-05 2:11:00', '2', '3', '4', '5', '6'],
#  ['2017-12-05 1:11:00', '2', '3', '4', '5', '6'],
#  ['2017-12-05 1:11:00', '2', '3', '4', '5', '6']]

```