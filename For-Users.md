# win-vind For Users
Thank you for visiting this pages!!!!  
  
I want to explain how to use `win-vind`.  
If you cannot understand, please send massage to me.  

## Supported OS
|OS|version|
|---|---|
|Windows 10|1909|  
<br>

## Builded Links
<details>
<summary>Latest version(v1.0.1α)</summary>

&nbsp;&nbsp;&nbsp;&nbsp;**Installer**&nbsp;<a href="https://github.com/pit-ray/win-vind/releases/download/v1.0.1-alpha/setup_win-vind_1.0.1_alpha.exe">Download</a>  
&nbsp;&nbsp;&nbsp;&nbsp;**Zip**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/pit-ray/win-vind/releases/download/v1.0.1-alpha/win-vind.zip">Download</a>  
</details> 
<br>

## Key Bind Map  


## Key Bind List
Basically, key bind is based on Vim or Vi. Original functions are `highlighted`.  
### Rules of following list
- `[key1][key2]` means typing key2 after key1 (key1->key2). For example, `ab` is `a->b`.  
- `[key1]+[key2]` means typing key1 and key2 with same timing.
- `,` means `or`.   
- distinguished between upper and lowercase letters. For example, `a` means `a`, `A` means `Shift+a`.
<details><summary>Bind List</summary>

|Functions|binds|Windows Shortcut Key|
|---|---|---|
|Normal Mode|Left+ESC, Right+ESC, Up+Esc, F9|-|
|Insert Mode|i|-|
|Visual Mode|v|-|
|Select All|V|Ctrl+a|
|Move Cursor Left|h, Ctrl+h, BkSpace, Left|-|
|Move Cursor Right|l, Space, Right|-|
|Move Cursor Up|k, -, gk, Ctrl+p, Up|-|
|Jump Cursor Left End|0, ^, Home, g0, g^|-|
|Jump Cursor Right End|$, End, g$|-|
|Jump Cursor Top|gg|-|
|Jump Cursor Bottom|G|-|
|Jump Cursor Horizontal Center|gm, gM|-|
|Jump Cursor Vertical Center|M|-|
|`Jump Cursor to Any by Keyboard Map`|f, F|-|
|`Jump Cursor to Center of Active Window`|t, T|-|
|Scroll Up|Ctrl+y|-|
|Scroll Down|Ctrl+e|-|
|Scroll Mid-Page Up|Ctrl+u|-|
|Scroll Mid-Page Down|Ctrl+f|-|
|Scroll Page Up|Ctrl+b|-|
|Scroll Page Down|Ctrl+f|-|
|Scroll Left|zh, z+h|-|
|Scroll Right|zl, z+l|-|
|Scroll Mid-Page Left|zH, z+H|-|
|Scroll Mid-Page Right|zL, z+L|-|
|`Click Left`|o, O|-|
|`Click Right`|a, A|-|
|Copy|y, yy, Y|Ctrl+c|
|Paste|p, P|Ctrl+v|
|Cut|dd, D|Ctrl+x|
|Delete|x, X, Delete|Delete|
|ReDo|Ctrl+r|Ctrl+y|
|Undo|u, U|Ctrl+z|
|`Switch Virtual Desktop to Left`|gT|Ctrl+Win+Left|
|`Switch Virtual Desktop to right`|gt|Ctrl+Win+Right|
|Search Pattern|/, ?|F3|
|`Close Current Window`|(Ctrl+w)q, (Ctrl+w)c|-|
|`Switch Window`|(Ctrl+w)s|Alt+Tab|
|`Maximize Current Window`|(Ctrl+w)k, (Ctrl+w)a|Win+Up|
|`Minimize Current Window`|(Ctrl+w)j, (Ctrl+w)i|Win+Down|
|`Snap Current Window to Left (resize half of screen)`|(Ctrl+w)h, (Ctrl+w)<|Win+Left|
|`Snap Current Window to Right (resize half of screen)`|(Ctrl+w)l, (Ctrl+w)>|Win+Right|
|`Move to Next Page`|>|Alt+Right|
|`Move to Previous Page`|<|Alt+Left|
</details>

<details><summary>Commands</summary>

|Functions|Commands|Windows Shortcut Key|
|---|---|---|
|Save Opened File|:w, :w_f, :w_a, :w_c, :up, :wall|Ctrl+s|
|Close Opened File(Tab)|:cl, :close|Ctrl+F4|
|`Switch Window`|:sw, :switch|Alt+Tab|
|`Maximize Current Window`|:max, :on, :only|Win+Up|
|`Minimize Current Window`|:min, :hi, :hide|Win+Down|
|`Snap Current Window to Left (resize half of screen)`|:lsplit|Win+Left|
|`Snap Current Window to Right (resize half of screen)`|:rsplit|Win+Right|
|`Start Command Prompt`|:sh, :shell|-|
|`Start Any Application`|!|-|
</details>
<br>
<br>

## Details of Functions
### Jump Cursor to Any by Keyboard Map
Funcation is called by `t->*` or `T->*`. `*` is optional key registered to `enable.kmp`.  
This 


### Jump Cursor to Center of Active Window
### Start Command Prompt
### Start Any Application