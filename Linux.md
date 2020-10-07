# Linux
## 1. 基本的なコマンド
### ファイル操作
* **`ls [option] [file]`**
  * option
    * -a : all
    * -l : long
    * -t : time
    * -r : Reverse 
    * -R : ディレクトリ内容を再帰的に表示する
    * -1 : リストを縦に並べる
    * -S : ファイルサイズ順でソートする
    * -X : ファイルを拡張子ごとにまとめる
    * --full-time : タイムスタンプの詳細を表示する
    * -m : ファイル名をカンマで区切って表示する
  * others
    * 絞り込み (wildcard character)
      *     ls host.*
            ls ???.conf
            ls hosts.????w
* **`cp [option] (copyfrom) (copyto)`**
  * option
    * -i : 処理を行うときに確認をする
    * -r : (recursive：再帰)ディレクトリをコピーする
    * -p : 元ファイルの情報を保存する
* **`mv (movefrom) (moveto)`**
  * option
    * -i
    * -f : 強制的に処理を実行する
* **`rm (file)`**
  * -i
  * -f
  * -r

***

### ディレクトリの操作
* **`pwd`** (Print Working Directory)
* **`cd (directory)`**
  * e.g. `cd ~`
* **`mkdir (directory)`**
  * option
    * -p : 指定されたディレクトリの上位ディレクトリも作成する
  * e.g. `mkdir -p dir1/dir2/dir3`
* **`rmdir (directory)`**
  * option
    * -p : 指定した階層までのディレクトリを一括で削除する
* **Others**
  * Directory
    * **.** : 現在いるdirectory
    * **..** : 親directory
    * **~** : home directory
    * **/** : root directory
  * 絶対指定と相対指定
    * 絶対指定 : /usr/bin/xxx
    * 相対指定 : ../bin/xxx

***

### ファイルの内容を表示
* **`cat (file)`**
  * option
    * -n : 行番号を付加して表示する
* **`more (file)`**
  * command
    * `(space)` : next page
    * `b` : 前の一画面に戻る
    * `f` : 次の一画面に進む
    * `/(word)` : 単語を検索する。`n`で検索結果をジャンプする
    * `q` : quit
* **`less (file)`**
  * command
    * `(space)` : next page
    * `b` : 前の一画面に戻る
    * `f` : 次の一画面に進む
    * `↑` : 前の行に進む
    * `↓` : 次の行に進む
    * `/(word)` : 単語を検索する。`n`で検索結果をジャンプする
    * `q` : quit
 
***

### ファイルの検索
* **`find (path) -name (file)`**

***

### コマンドのパス
* **`which (command)`**
  PATH環境変数に含まれるディレクトリ配下に配置されているコマンドのパスを表示することができる
* **`(command) --help`**

***

### マニュアルの使い方
* **`man (command)`**
  * option
    * `-k` : '単語'が含まれるエントリ一覧を出力する
* **session**
  * |  項目  |  内容  |
    | ---- | ---- |
    |  1  |  ユーザコマンド  |
    |  2  |  システムコール  |
    |  3  |  システムライブラリや関数  |
    |  4  |  デバイスやデバイスドライバ  |
    |  5  |  ファイルの形式  |
    |  6  |  ゲームやデモなど  |
    |  7  |  その他  |
    |  8  |  システム管理系のコマンド  |
    |  9  |  カーネルなどの情報  |

***
***

## 2. 正規表現とパイプ
### リダイレクト & 標準エラー出力
* **`>`** : redirect
  * 出力のリダイレクト : `ls > ls-output` (すでにls-outputが存在しているときは、前のls-outputが削除されて新しく作成される。上書きせず追記したい場合は、`>>`を用いる)
  * catコマンドによるファイル作成 : `cat > cat-output` (自由な内容でファイルを作成することができる)
* 標準エラー出力
  * e.g. `ls -l tekitou 2> ls-l-output` (エラーは画面に現れず、指定したファイルに出力される)
  * e.g. `ls -l tekitou > ls-l-output-second 2>&1` (標準出力とエラー出力）

***

### パイプ（|）
コマンドとコマンドをパイプ（|）でつなげることでパイプの前のコマンドを後ろのコマンドの標準入力とすることができる 
  * e.g. `ls -l /usr/bin | less`

***

### grepコマンド

touch (directory)/(file)
.bashrc > alias (name)="blabla"
## 3.vi editor
## 4.管理者の仕事
## 5.ユーザ権限とアクセス権
## 6.シェルスクリプト
## 7.ネットワークの設定と管理
## 8.ファイル管理 
