# Moved to [GitHub Pages](https://pit-ray.github.io/win-vind/)


Thank you for visiting this pages!!!!  

このページにお越しいただいた方は、重度のVimmerかと思います。  
`win-vind`は基本的にVimに基づいているため、Vimと`win-vind`の違う点だけをいくつか紹介していきたいと思います。

ご不明な点がございましたら、ご連絡頂けると幸いです。  
<br>  

## 対応 OS
|OS|version|
|---|---|
|Windows 10|1909|  
<br>  

## ダウンロード
### 最新バージョン  
|種類|URL|
|---|---|
|インストーラ|<a href="https://github.com/pit-ray/win-vind/blob/master/bin/setup_win-vind_1.2.0_beta.exe">ダウンロード</a>|
|Zip|<a href="https://github.com/pit-ray/win-vind/tree/master/bin/win-vind">ダウンロード</a>|

最新バージョンの更新ログは<a href="https://github.com/pit-ray/win-vind/blob/master/latest_log.md">latest_log.md</a>を参照してください。  

### 安定バージョン (v1.2.0β)  
|種類|URL|
|---|---|
|インストーラ|<a href="https://github.com/pit-ray/win-vind/releases/download/v1.2.0-beta/setup_win-vind_1.2.0_beta.exe">ダウンロード</a>|
|Zip|<a href="https://github.com/pit-ray/win-vind/releases/download/v1.2.0-beta/win-vind_1.2.0_beta.zip">ダウンロード</a>|

初期設定では、英語配列かつ英語のインターフェースですが、タスクトレイの設定から変更することができます。    

<br>

## 概要  
<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/mode_overview_2.jpg?raw=true" width=700 title="Mode Overview">  

<br>  
<br>  

`win-vind`は、本家Vimに基づいて、多くのホットキーとコマンドをサポートしています。大きく違う点は、モードが2層から構成されることと、GUI操作のための独自の機能を実装していることです。具体的には、`GUIモード`と`Editorモード`です。  

<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/GUIandEditor.jpg?raw=true" width=700>  

### GUIモード  
`win-vind`起動後のデフォルトモードです。操作対象はマウスカーソルで、`h`を押せばカーソルが左へ動きます。ただし、マウスカーソルには行や列といった概念が無いため、代わりの機能を沢山用意しました。  

### Editorモード  
`メモ帳`や`Microsoft Office Word`のような一般的なテキストエディタで、Vimをエミュレートできます。操作対象は、テキストコントロールのキャレットです。つまり、主としてマウスを使うエディタで、Vimのキーバインドで操作することができます。  
<br>
<br>

## コアシステム   
- `F8 + F9`で安全な強制終了を行うことができます。
- **win-vind**は、自身より高い権限を持つウィンドウを操作できないことがあります。例えば、最高権限を持つアプリケーションであるタスクマネージャを起動し、そのウィンドウを選択すると、**win-vind**側からはマウスの移動、クリック、スクロールなどの命令を一切出すことができません。もし、全てのウィンドウを同等に操作したい場合は、**win-vind**に管理者権限を与えることをオススメします。(Windows10では、プロパティから**管理者としてこのプログラムを実行する**にチェックを入れると、スタートアップから起動できなくなるため、タスクスケジューラを用いた方法をお試しください)  
<br>  


## コマンドリスト  
### 次のリストの表記法   
- `[key1](+)[key2]`は、key1とkey2を同時にタイピングすることを表しています。  
- `[key1]->[key2]`は、key1の次にkey2をタイピングすることを表しています。  
- `|`は、「または」を表しています。
- 小文字と大文字は区別されています。例えば、`a`は`a`で、`A`は`Shift+a`ということになります。  

タスクトレイ(システムトレイ)の`設定/バインドリスト`にて、全てのキーバインディングを参照できます。  
<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/bind_lits_JP.jpg?raw=true" width=600>  

<br> 
<details><summary>GUI キーバインディング</summary>

|機能名|バインドされているキー|
|---|---|
|Normalモード|Left(+)ESC \| Right(+)ESC \| Up(+)Esc \| Down(+)Esc \| F9|
|エディタモード|I|
|左クリック長押し|v|
|全選択|V|
|<a href="https://github.com/pit-ray/win-vind/wiki/使い方-(For-Users-in-Japanese)#カーソルをキー配置に従って任意の場所に移動">カーソルをキー配置に従って任意の場所に移動</a>|f \| F|
|<a href="https://github.com/pit-ray/win-vind/wiki/使い方-(For-Users-in-Japanese)#カーソルをアクティブなウィンドウの中心に移動">カーソルをアクティブなウィンドウの中心に移動</a>|t \| T|
|左クリック|o \| O|
|右クリック|a \| A|
|左の仮想デスクトップに移動|g->T|
|右の仮想デスクトップに移動|g->t|
|現在のウィンドウを閉じる|Ctrl(+)w->q \| Ctrl(+)w->c|
|ウィンドウを切り替える|Ctrl(+)w->s|
|ウィンドウを最大化|Ctrl(+)w->k \| Ctrl(+)w->a|
|ウィンドウを最小化(ウィンドウが最大化している場合は、元の大きさに戻す)|Ctrl(+)w->j \| Ctrl(+)w->i|
|ウィンドウを画面の左半分にする|Ctrl(+)w->h \| Ctrl(+)w-><|
|ウィンドウを画面の右半分にする|Ctrl(+)w->l \| Ctrl+w->>|
|次のページへ進む(ブラウザやエクスプローラ)|>|
|前のページに戻る(ブラウザやエクスプローラ)|<|
</details>

<details><summary>GUI コマンド</summary>

|機能|コマンド|
|---|---|
|保存する|:w \| :w_f \| :w_a \| :w_c \| :up \| :wall|
|作業中のドキュメントを閉じる(複数のタブを開いている場合)|:q \| :q! \| :qa \| :qa!|
|現在のウィンドウを閉じる|:cl \| :close|
|ウィンドウを最大化|:max \| :on \| :only|
|ウィンドウを最小化|:min \| :hi \| :hide|
|ウィンドウを画面の左半分にする|:lsplit|
|ウィンドウを画面の右半分にする|:rsplit|
|新しいウィンドウを開く|:new|
|ウィンドウを再読み込み|:reload|
|<a href="https://github.com/pit-ray/win-vind/wiki/使い方-(For-Users-in-Japanese)#コマンドプロンプトを起動">コマンドプロンプトを起動</a>|:sh \| :shell|
|<a href="https://github.com/pit-ray/win-vind/wiki/使い方-(For-Users-in-Japanese)#任意のアプリを実行">任意のアプリを実行</a>|:!|
|`win-vind`の設定を開く|:set \| :config|
|`win-vind`を終了する|:exit|
|ファイルを開く|:find \| :e \| :e! \| :open \| :edit \| :edit!|
|<a href="https://github.com/pit-ray/win-vind/wiki/使い方-(For-Users-in-Japanese)#ディレクトリを作成する">ディレクトリを作成する</a>|:mkdir \| :md|
</details>
<br>
<br>


## 機能の詳細  
### カーソルをキー配置に従って任意の場所に移動  
この機能は、キーボードのキーの座標をデスクトップの座標に投影します。  

<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/Jump2Any-image.png?raw=true" width="512">

例えば、`スペース`キーは、下端の中央に対応します。つまり、もし`f->RCtrl`とタイピングすると、マウスは右下に移動します。    

`f->*`または`f->*`をタイプすると機能します。`*`は`.kmp`に登録された任意のキーを示しています。  
`設定/詳細設定/共通/キーボード配列`でキーボード配列を選択することができます。  

<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/kb_type_JP.jpg?raw=true">  

選択によって次のような`.kmp`ファイルが読み込まれます。
|項目|読み込まれるファイル|
|---|---|
|日本語(106/109)|JP.kmp|
|英語(101/102)|US.kmp|
|カスタム|custom.kmp|

キーボードの配置は、非常にハードウェアに依存してます。  
もし、標準のキーボード配列が気に食わなければ、最適な`custom.kmp`ファイルを作ることをお勧めします。因みに、デファルトでは、テンキーレスの東プレRealforce91UDK-Gの配列にしてあります。
  
`.kmp`ファイルの規則を次に示します。
- 区切り文字はスペースです
- 一行に1つのキー設定を書いてください
- 構文は次の通りです。
```
 [Xposition]    [Yposition]    [KeyCode]  
```  
`Xposition`と`Yposition`は正の値である必要があります。また、左上を(0, 0)とし、Xの最大値が右端、Yの最大値が下端となります。
`KeyCode`は、ASCIIコードかKMPキーコードである必要があります。  

**`Fn`キーは対応していません**(Win32APIの関係上)。また、`CapsLock`や`NumLock`のような**トグルキー**は、押下状態がハードウェア的に固定され、認識されない可能性があります。  

<details><summary>KMPキーコードのリスト</summary>  

|KMPキーコード|概要|
|---|---|
|IME|日本語配列独自のキーで、日本語と英語を切り替えるために使用されます|
|Tab|-|
|Enter|`Enter`または`Return`に対応します|
|CapsLock|-|
|Left|-|
|Right|-|
|Up|-|
|Down|-|
|BkSpace|`Back Space`|
|LShift|`左Shift`|
|RShift|`右Shift`|
|LCtrl|`左Ctrl`|
|RCtrl|`右Ctrl`|
|LWin|`左Windows`|
|RWin|`右Windows`|
|LAlt|`左Alt`|
|RAlt|`右Alt`|
|NoConvert|日本語配列独自のキーで、「無変換」に対応します|
|Convert|日本語配列独自のキーで、「変換」に対応します|
|Kana|日本語独自のキーで、ひらがなとカタカナを切り替えるために使用されます|
|Esc|`エスケープ`|
|F1|`Function 1`|
|F24|`Function 24` (F1からF24まで対応しています)|
|SnapShot|`Print Screen`または`Prt Scr`または`Sys Rq`に対応|
|Scroll|-|
|Pause|`Pause`または`Break`に対応します|
|Insert|-|
|Home|-|
|End|-|
|PageUp|-|
|PageDown|-|
|Delete|-|

</details>
<br>

### カーソルをアクティブなウィンドウの中心に移動  
`t`または`T`をタイプすることで機能します。  
最も前にあるウィンドウの中心にカーソルを移動します。また、カーソルはウィンドウ内に無くても大丈夫です。  

<br>

### コマンドプロンプトを起動  
`:sh`または`:shell`とタイプすることで起動します。  
LinuxなどのUnix系OSのシェルが、Windowsではコマンドプロンプトに対応するため、このような機能としましたが、PowerShellやCmderのようなサードパーティ製のターミナルに変更することも可能です。  
`設定/アプリのショートカット`の一番上`shell`を好みのターミナルの実行パスへと変えることで、起動するソフトが変更されます。  
<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/config_shortapps_JP.jpg?raw=true" width=512>  
<br>

### 任意のアプリを実行  
`!*`とタイプすることで呼び出されます。`*`は任意のコマンドであり、`設定/アプリのショートカット`に登録されたコマンドである必要があります。  

もし、`notepad.exe`を`notepad`として登録すると、`:!notepad`で次のように起動します。  
<br>
<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/cmd-demo.gif?raw=true">  
<br>

### ディレクトリを作成する  
`:mkdir C://FULLPATH/DIRNAME`または`:mkdir DIRNAME`により呼び出されます。  
後者は、現在の`explorer.exe`で開いているディレクトリのパスに一致します。

## オプション  
設定は、`設定/オプション`にあります。  

### AutotrackPopup  
例えば、`このファイルをごみ箱に移動しますか？`というポップアップに自動でカーソルを移動させます。  
<br>

### DisplayCommand  
`:`によるコマンドを画面に表示します。  