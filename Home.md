## UiPath from MS Workflow Foundation. 

UiPathはMicrosoft Workflow Foundationから提供したUIとFrameworkを使っているのでほぼ全てがMS Workflow Foundationのそのものと同じです。(例図まで同じのを使ったりState MachineなどのRPA用語も一緒です。)
なのでUiPathで見つからなかった内容はMS Workflow Foundationから探してもいいと思います。
MS Workflow Foundationの依存性が高いためMS Windowsでしか稼働できません。

## UiPath利用中の確認事項

### Component compatible

* Componentがインストール失敗するマシンなどが

### XML

* XMLデータをURLから書き込む場合、同じファイル名で書き込むと以前のデータの一部が残ってしまう場合があるのでファイルに書き込むの前に同じ名前のファイルを一度削除してから行うこと
* Text Fileの読み込みの場合Encodeを"shift_jis"にした方がいい。OSが日本語の場合Uipathから書き込まれたファイルはすべてANSIになってしまうのでUTF-8の処理ができなくなる。
* XMLデータそのものが日本語の場合Debug Modeでメモリ上のデータを見ると文字化けになっている。しかしファイルに書き込んでから"shift=jis"で読み込んでみると文字化けが消える。
* datatableを利用する場合初期化が必要。[Build Data Table] Componentを利用してFieldを設定すること

### Excel

* Excelに書き込む場合 [Add Data Row]を利用して書き込む。変数に入れたデータの場合は[ArrayRow]のところにdata tableの形式に合わせてCSV形式でJSONを書き込む(これ絶対おかしい！)
  * 3つのFieldにAA,BB,CCを入力したいときは{"AA","BB","CC"}を入力する。(形式はJSONなのにCSVのようにField名がない！)
* Excelを利用するためには[Excel Application Scope]をまず入れてFileを指定する。もしFileがなかった場合には作成してから行う。
