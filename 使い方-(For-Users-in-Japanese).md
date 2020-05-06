Thank you for visiting this pages!!!!  

このページでは、**win-vind**の使い方を説明します。もし、ご不明な点やご指摘等ありましたら、ご連絡頂けると幸いです。  
<br>  

## 対応 OS
|OS|version|
|---|---|
|Windows 10|1909|  
<br>  

## 最新バージョン (v1.0.2α)  
### 日本語配列
&nbsp;&nbsp;&nbsp;&nbsp;**インストーラ**&nbsp;&nbsp;<a href="https://github.com/pit-ray/win-vind/releases/download/v1.0.2-alpha/setup_win-vind_1.0.2_alpha_JP.exe">ダウンロードする</a>  
&nbsp;&nbsp;&nbsp;&nbsp;**Zip**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/pit-ray/win-vind/releases/download/v1.0.2-alpha/win-vind_1.0.2_alpha_JP.zip">ダウンロードする</a>  


### US配列   
&nbsp;&nbsp;&nbsp;&nbsp;**インストーラ**&nbsp;&nbsp;<a href="https://github.com/pit-ray/win-vind/releases/download/v1.0.2-alpha/setup_win-vind_1.0.2_alpha_US.exe">ダウンロードする</a>  
&nbsp;&nbsp;&nbsp;&nbsp;**Zip**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/pit-ray/win-vind/releases/download/v1.0.2-alpha/win-vind_1.0.2_alpha_US.zip">ダウンロードする</a>  
<br>  

## コアシステム   
- `ESC + F8 + F9`で安全な強制終了を行うことができます。
- **win-vind**は、自身より高い権限を持つウィンドウを操作できないことがあります。例えば、最高権限を持つアプリケーションであるタスクマネージャを起動し、そのウィンドウを選択すると、**win-vind**側からはマウスの移動、クリック、スクロールなどの命令を一切出すことができません。もし、全てのウィンドウを同等に操作したい場合は、**win-vind**に管理者権限を与えることをオススメします。(Windows10では、プロパティから**管理者としてこのプログラムを実行する**にチェックを入れると、スタートアップから起動できなくなるため、タスクスケジューラを用いた方法をお試しください)  
<br>  


## キーバインドのリスト  
基本的には、VimやViと同様のキーバインドですが、独自の機能の場合は、`ハイライト`します。　　

### 次のリストの表記法   
- `[key1][key2]`は、key1の次にkey2をタイピングすることを表しています(key1->key2)。例えば、`ab`は`a->b`を意味しています。  
- `[key1]+[key2]`は、key1とkey2を同時にタイピングすることを表しています。  
- `,`は、`または`ということを表しています。どのタイプでも機能します。  
- 小文字と大文字は区別されています。例えば、`a`は`a`で、`A`は`Shift+a`ということになります。  
<br> 
<details><summary>キーバインド</summary>

|機能名|バインドされているキー|Windowsにおける同様のショートカット|
|---|---|---|
|Normalモード|Left+ESC, Right+ESC, Up+Esc, F9|-|
|Insertモード|i|-|
|Visualモード|v|-|
|`全選択`|V|Ctrl+a|
|カーソルを左に移動|h, Ctrl+h, BkSpace, Left|-|
|カーソルを右に移動|l, Space, Right|-|
|カーソルを上に移動|k, -, gk, Up, Ctrl+p|-|
|カーソルを下に移動|j, +, gj, Down, Enter, Ctrl+j, Ctrl+n, Ctrl+m|-|
|カーソルを左端に移動|0, ^, Home, g0, g^|-|
|カーソルを右端に移動|$, End, g$|-|
|カーソルを上端に移動|gg|-|
|カーソルを下端に移動|G|-|
|カーソルを水平方向の中央に移動|gm, gM|-|
|カーソルを垂直方向の中央に移動|M|-|
|<a href="https://github.com/pit-ray/win-vind/wiki/使い方-(For-Users-in-Japanese)#カーソルをキー配置に従って任意の場所に移動">`カーソルをキー配置に従って任意の場所に移動`</a>|f, F|-|
|<a href="https://github.com/pit-ray/win-vind/wiki/使い方-(For-Users-in-Japanese)#カーソルをアクティブなウィンドウの中心に移動">`カーソルをアクティブなウィンドウの中心に移動`</a>|t, T|-|
|上スクロール|Ctrl+y|-|
|下スクロール|Ctrl+e|-|
|上スクロール(ページ半分)|Ctrl+u|-|
|下スクロール(ページ半分)|Ctrl+f|-|
|上スクロール(1ページ分)|Ctrl+b|-|
|下スクロール(1ページ分)|Ctrl+f|-|
|左スクロール|zh, z+h|-|
|右スクロール|zl, z+l|-|
|左スクロール(ページ半分)|zH, z+H|-|
|右スクロール(ページ半分)|zL, z+L|-|
|`左クリック`|o, O|-|
|`右クリック`|a, A|-|
|コピー|y, yy, Y|Ctrl+c|
|貼り付け|p, P|Ctrl+v|
|切り取り|dd, D|Ctrl+x|
|選択時は切り取り、それ以外はDeleteキー|x, X, Delete|Delete|
|やり直し|Ctrl+r|Ctrl+y|
|元に戻す|u, U|Ctrl+z|
|`仮想デスクトップを左に移動`|gT|Ctrl+Win+Left|
|`仮想デスクトップを右に移動`|gt|Ctrl+Win+Right|
|文字検索|/, ?|F3|
|`現在のウィンドウを閉じる`|(Ctrl+w)q, (Ctrl+w)c|-|
|`ウィンドウを切り替える`|(Ctrl+w)s|Alt+Tab|
|`ウィンドウを最大化`|(Ctrl+w)k, (Ctrl+w)a|Win+Up|
|`ウィンドウを最小化(ウィンドウが最大化している場合は、元の大きさに戻す)`|(Ctrl+w)j, (Ctrl+w)i|Win+Down|
|`ウィンドウを画面の左半分にする`|(Ctrl+w)h, (Ctrl+w)<|Win+Left|
|`ウィンドウを画面の右半分にする`|(Ctrl+w)l, (Ctrl+w)>|Win+Right|
|`次のページへ進む(ブラウザやエクスプローラ)`|>|Alt+Right|
|`前のページに戻る(ブラウザやエクスプローラ)`|<|Alt+Left|
</details>

<details><summary>コマンド</summary>

|機能|コマンド|Windowsにおける同様のショートカット|
|---|---|---|
|保存する|:w, :w_f, :w_a, :w_c, :up, :wall|Ctrl+s|
|作業中のドキュメントを閉じる(複数のタブを開いている場合)|:q, :q!, :qa, :qa!|Ctrl+F4|
|現在のウィンドウを閉じる|:cl, :close|Alt+F4|
|`ウィンドウを最大化`|:max, :on, :only|Win+Up|
|`ウィンドウを最小化`|:min, :hi, :hide|Win+Down|
|`ウィンドウを画面の左半分にする`|:lsplit|Win+Left|
|`ウィンドウを画面の左半分にする`|:rsplit|Win+Right|
|<a href="https://github.com/pit-ray/win-vind/wiki/使い方-(For-Users-in-Japanese)#コマンドプロンプトを起動">`コマンドプロンプトを起動`</a>|:sh, :shell|-|
|<a href="https://github.com/pit-ray/win-vind/wiki/使い方-(For-Users-in-Japanese)#任意のアプリを実行">`任意のアプリを実行`</a>|:!|-|
</details>
<br>
<br>

## 機能の詳細  
### カーソルをキー配置に従って任意の場所に移動  
`f->*`または`f->*`をタイプすると機能します。`*`は`enable.kmp`に登録された任意のキーを示しています。  
この機能は、キーボードのキーの座標をデスクトップの座標に投影します。  

<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/Jump2Any-image.png?raw=true" width="512">

例えば、`スペース`キーは、下端の中央に対応します。つまり、もし`f->RCtrl`とタイピングすると、マウスは右下に移動します。    

しかしながら、キーボードの配置というのは、非常にハードウェアに依存してます。  
デフォルトでは、設定ディレクトリの中に`enable.kmp`, `JP.kmp`, `US.kmp`がありますが、`enable.kmp`という名前のファイルが読み込まれるようになっています。したがって、独自のファイルを作り、`enable.kmp`と名付けることで、それぞれのキーボードに最適な配置にすることができます。  
もし、標準のキーボード配列が気に食わなければ、最適な`.kmp`ファイルを作ることをお勧めします。因みに、デファルトでは、テンキーレスの東プレRealforce91UDK-Gの配列にしてあります。
  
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
特に、`Ctrl+w -> s`でウィンドウを切り替えたあとや`!`コマンドのあとにこの機能を使うと、非常に便利かと思います。  
<br>

### コマンドプロンプトを起動  
`:sh`または`:shell`とタイプすることで起動します。  
LinuxなどのUnix系OSのシェルが、Windowsではコマンドプロンプトに対応するため、このような機能としましたが、PowerShellやCmderのようなサードパーティ製のターミナルに変更することも可能です。  
`exapp.ini`内の`shell`を好みのターミナルの実行パスへと変えることで、起動するソフトが変更されます。  
ホームでも述べましたが、インストーラを用いた場合、`~/.win-vind/exapp.ini`に生成され、zip版では`./config/exapp.ini`にあります。  
`exapp.ini`に記述する際は、絶対パスをお勧めします。  
<br>

### 任意のアプリを実行  
`!*`とタイプすることで呼び出されます。`*`は任意のコマンドであり、`exapp.ini`に登録されたコマンドである必要があります。  
記述方法は先ほど述べた通りですが、こちらも絶対パスをお勧めします。  
`:shell`の根本的な仕組みは同じです。  
<br>
<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/cmd-demo.gif?raw=true">  
<br>


## オプション  
### AutotrackPopup  
タスクトレイのアイコンで右クリックし、メニューから有効にできます。  
例えば、`このファイルをごみ箱に移動しますか？`というポップアップに自動でカーソルを移動させます。  
<br>

### DisplayCommand  
タスクトレイのアイコンで右クリックし、メニューから有効にできます。 
`:`によるコマンドを画面に表示します。  
表示される文字に関する設定は、`default.ini`にあります。