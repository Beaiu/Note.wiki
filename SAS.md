## 基本コンセプト
### SASプログラム
SASプログラムはDATAステップやPROCステップやDATAステップとPROCステップの任意の組み合わせで構成できます。
* DATAステップ：通常SASデータセットを作成または編集します。また、独自のレポートを作成するためにも使用できます。
* PROC（プロシジャ）ステップ：SASデータセットのデータを分析し処理することのできる、あらかじめ準備されたルーチンを起動したり、呼び出したりします。

### SASステートメント（DATA、SET、RUN、その他）
* SASキーワードで始まり、必ずセミコロンで終わる。
* フリー・フォーマット
* （空白や特殊文字はSASステートメントのワードを区切ります。大文字でも小文字でもSASステートメントを指定できます。ほとんどの場合、引用符で囲まれたテキストは、大文字小文字を区別します。）

### 処理の結果（その他のプロシジャ出力）
* 対話レポート・ウィンドウ（データを直接変更するために使用するウィンドウ）
```sas
proc report data=sasuser.admit; 
    columns id name sex age actlevel; 
run;
```
* Tabulateプロシジャ
```sas
proc tabulate data=sasuser.admit; 
    class sex; var height weight; table sex*(height weight),mean; 
run;
```
### ライブラリ
* 一時：ファイル作成する際にライブラリ名を指定しない時（あるいはworkを指定）、セッション終了時、一時ライブラリとそのすべてのファイルは削除される。
* 永久：Work以外のライブラリ名を指定
LIBREF.FILENAME
```sas
libname recipe 'c:\Users\...';
data recipe.yakisoba1;
    set recipe.yakisoba0;
run;
```
### プログラミング・ワークスペース利用のTips
* **メニューバーの表示**：表示されていないメニューバーを表示するには、コマンドボックス（またはツールボックス）かコマンド行にpmenusと入力する。
* **Key**：「ツール」⇒「オプション」⇒「キー」


