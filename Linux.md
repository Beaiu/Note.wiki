# Linux
## 1.基本的なコマンド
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

touch (directory)/(file)
.bashrc > alias (name)="blabla"
## 2.正規表現とパイプ
## 3.vi editor
## 4.管理者の仕事
## 5.ユーザ権限とアクセス権
## 6.シェルスクリプト
## 7.ネットワークの設定と管理
## 8.ファイル管理 


