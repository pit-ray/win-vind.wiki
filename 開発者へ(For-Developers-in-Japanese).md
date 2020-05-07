## ビルド方法  
### プロジェクトのビルド  
**このプロジェクトは、`<mutex>`を使用しています。** したがって、`<mutex>`を含んでいないMinGWを利用する場合、ビルドが失敗します。その場合、`<mutex>`を含んだMinGWをインストールすることをお勧めします。(MinGWのインストーラの**Thread**項目で`posix`を選択)

- 自動ビルド  
 `build.bat`を次のように実行することをお勧めします。  
``` shell
./build.bat [-debug/-release]
```

- 手動ビルド  
手動で行いたい場合は、次のようにCMakeを利用してください。  
```shell
mkdir debug
cd debug
cmake -DCMAKE_BUILD_TYPE=Debug -G "MinGW Makefiles" -DCMAKE_SH="CMAKE_SH-NOTFOUND" ..
mingw32-make -f Makefile
cd ..
```  

### インストーラのビルド  
インストーラを作りたい場合、**CMake**の`cpack`コマンドを利用してください。ただし、`cpack`のインストーラジェネレータに **Nullsoft Scriptable Install System(NSIS)** を採用しているため、WindowsにNSISをインストールする必要があります。(<a href="https://nsis.sourceforge.io/Download">NSISのダウンロードリンク</a>)  

**インストーラをビルドする前に、`include/path.hpp`の`_USE_INSTALLER`を`true`にしてください。** そうしないと、内部のパス選択が失敗します。 

- 自動ビルド  
`create_ins.bat`を実行してください。
```
./create_ins.bat  
```

- 手動ビルド  
ビルド済みのディレクトリに移動し、次のようなコマンドを打ちます。    
```shell
cd debug
cpack .
cd ..
```
<br>  

## プロジェクトに関して  
- MITライセンスを採用しています。  
- このGUIはWin32APIを用いた簡易的なもので、将来的には、Qtのようなフレームワークを用いたGUIにする予定です。  
- win-vindは、ポリモーフィズムとPimplイディオムをデザインパターンとして採用しています。 
- お力をお貸しいただける場合、是非欲しい情報をリクエストしてください。また、`Pull Request`も歓迎いたします。  

## 基底クラス 
- `BindedFunction`または`BindedFunctionWithCreator`  
このクラスは、`default.xml`で登録してあるバインドキーが入力されると呼び出されます。もし新しい機能(以下NewFunctionクラスとする)を実装したい場合は、これらのクラスを継承する必要があります。  
`BindedFunction`クラスは、純粋な基底クラスで、派生クラスは`do_process`関数と`name`関数を必ず実装する必要があります。  
`BindedFunctionWithCreator`クラスは、`BindedFunction`クラスの派生クラスで、CRTP(Curiously recurring template pattern, 奇妙に再帰したテンプレートパターン)です。継承すると、`NewFunction::create`関数と`NewFunction::create_with_cache`関数などのファクトリ関数を持ちます。このクラスの派生クラスは、`sprocess`関数と`sname`関数を実装する必要があります。  
派生したクラスは、`KeyBinder`クラスに登録することで有効になります。  

- `Command`または`CommandWithCreator`  
`:*`により呼ばれるクラスです。新しいコマンドを実装したい場合、`BindedFunction`のように実装してください。  

- `DynamicOption`  
`動的オプション`は、プロセスが実行している最中にオン/オフを切り替えたり、動的にリソースを開放する必要がある場合に使用してください。新しいオプションを実装したい場合は、派生クラスに`do_process`, `do_disable`, `do_enable`, `name`を実装する必要があります。ファクトリ関数は、任意です。また、`option.ini`に名前を追加してください。  
最後に、派生したクラスを`OptionLoader`に登録する必要があります。  


## 開発環境
||名称やバージョン|
|---|---|
|OS|Windows 10 Home 64bit 1909|
|フレームワーク|MinGW-W64-builds-4.3.5, CMake 3.14.4|
|コンパイラ|GNU GCC 8.20|
|使用したライブラリ|Boost 1.72.0, Win32API, STL|
|CPU|AMD Ryzen 2600|


## ライセンス 
フッターの内容と同じものです。  

### プロジェクト  
このOSSプロジェクトは、`MITライセンス`を採用しています。  
コード内のBoostライブラリは、[`The Boost Software License 1.0`](https://www.boost.org/users/license.html)が適用されます。  
しかしながら、Boostライブラリ自身は`The Boost Software License 1.0`ですが、このプロジェクトの全てのコードは`MIT ライセンス`です。  

### 素材
- Icon-Image<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/win-vind-icon.png?raw=true" width="32" height="32">  
この画像は、win-vindに関することには、自由に使用することができます。(例えば、ウェブサイトにアップロードして、win-vindに関する記事を書いても良いです。)  
ソース画像は、<a href="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/win-vind-icon.png">pit-ray.github.io/win-vind-icon.png</a>からダウンロードできます。  
ただし、この画像には[icon-rainbow.com](https://icon-rainbow.com/)の素材が使用されているため、法的な商標登録はできません。  
 
 
## 開発者と著者
- pit-ray  
メッセージは、Eメール(`contact(at)pit-ray.com`), <a href="https://github.com/pit-ray/win-vind/issues">このGitHubのIssues</a>, <a href="https://www.pit-ray.com/contact">ブログのcontactページ</a>, Twitter(`@pitxray`) にお寄せください。  

(もし開発に携わっていただいた場合、このwikiページのフッターに記載いたします。)  
