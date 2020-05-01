# win-vind
<div align="center">
<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/win-vind-icon.png?raw=true" width="256" height="256">
</div>

Welcome to the win-vind wiki!  
ここでは、利用者に向けた情報と、開発者に向けた情報を発信しています。  
英語ページを最優先で書いているため、内容に食い違い等がありましたら、英語版ページの内容のほうが正しいと思っていただければ幸いです。  
<br> 

## Vim Key Binder for Windows  
VimやVi(以下Vim)は、非常に強力で軽量なエディタで、OSSの考えを持っています。Vimのキーバインドは、非常に直感的で(日本語配列ではそうではないことも多いですが)、マウスを使用することなく、タイピングを行うことができます。私は、この考え方が非常に好きで、Vimmerなら誰しも一度は考えたであろう、GUIをVimのキーバインドで操作できるようなソフトウェアを開発しました。win-vindは、C++により非常に軽量化されています。オリジナルのVimで扱えるキーバインドを出来る限り再現しましたが、そうでないものも多く、代わりに便利な機能を実装しました。  

もちろん、インサートモードに変更することで、簡単にこのアプリケーションを無効化できます。つまり、マウスレスの考え方だけでなく、GUIのグラフィカルな操作の補助として使うこともできます。   
**win-vind**は、軽量な**CUIとGUIのハイブリッドなユーザーインターフェースシステム**を提供してくれるのです。  
<!--
まず、魅力的な機能のうちの一つは、`!`コマンドで任意のアプリケーションを起動する機能です。オリジナルのVimでは、ターミナルでコマンドを実行する機能ですが、それに近い機能を実装しました。`!`の後に入力するコマンドは、設定ファイルの`exapp.ini`に追加することができます。絶対パスをオススメします。念のため述べておきますが、`exapp.ini`が含まれている`config`ディレクトリは、インストーラーを使用した場合は、ホームディレクトリに`.win-vind`ディレクトリとして作成されます。
-->

<a href="https://github.com/pit-ray/win-vind/wiki/%E4%BD%BF%E3%81%84%E6%96%B9-(For-Users-in-Japanese)">**使い方**</a>  
<a href="https://github.com/pit-ray/win-vind/wiki/%E9%96%8B%E7%99%BA%E8%80%85%E3%81%B8(For-Developers-in-Japanese)">**開発者へ**</a>