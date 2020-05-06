Thank you for visiting this pages!!!!  
  
I want to explain how to use **win-vind**.  
If you cannot understand, please send massage to me.  

## Supported OS
|OS|version|
|---|---|
|Windows 10|1909|  
<br>

## Latest version (v1.0.2α)
### Japanese
&nbsp;&nbsp;&nbsp;&nbsp;**Installer**&nbsp;<a href="https://github.com/pit-ray/win-vind/releases/download/v1.0.2-alpha/setup_win-vind_1.0.2_alpha_JP.exe">Download</a>  
&nbsp;&nbsp;&nbsp;&nbsp;**Zip**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/pit-ray/win-vind/releases/download/v1.0.2-alpha/win-vind_1.0.2_alpha_JP.zip">Download</a>  


### English(US)  
&nbsp;&nbsp;&nbsp;&nbsp;**Installer**&nbsp;<a href="https://github.com/pit-ray/win-vind/releases/download/v1.0.2-alpha/setup_win-vind_1.0.2_alpha_US.exe">Download</a>  
&nbsp;&nbsp;&nbsp;&nbsp;**Zip**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/pit-ray/win-vind/releases/download/v1.0.2-alpha/win-vind_1.0.2_alpha_US.zip">Download</a>  
<br>  

## Core System  
- `ESC + F8 + F9` is safe forced termination.  
- **win-vind** cannot operate some windows given high rank authorization than itself. For example, if you start Task Manager having highest authorization and select its window, you cannot move, click or scroll the mouse cursor by **win-vind**. If you want to operate all windows, I recommend to give **win-vind** the administrator authorization. (Please use **Task Scheduler**.)  

<br>  


## Key Bind List
Basically, key bind is based on Vim or Vi. If functions dones not exist in Original Vim, are `highlighted`.  
### Rules of following list
- `[key1][key2]` means typing key2 after key1 (key1->key2). For example, `ab` is `a->b`.  
- `[key1]+[key2]` means typing key1 and key2 with same timing.
- `,` means `or`.   
- distinguished between upper and lowercase letters. For example, `a` means `a`, `A` means `Shift+a`.
<details><summary>KeyBind</summary>

|Functions|binds|Windows Shortcut Key|
|---|---|---|
|Normal Mode|Left+ESC, Right+ESC, Up+Esc, F9|-|
|Insert Mode|i|-|
|Visual Mode|v|-|
|`Select All`|V|Ctrl+a|
|Move Cursor Left|h, Ctrl+h, BkSpace, Left|-|
|Move Cursor Right|l, Space, Right|-|
|Move Cursor Up|k, -, gk, Up, Ctrl+p|-|
|Move Cursor Down|j, +, gj, Down, Enter, Ctrl+j, Ctrl+n, Ctrl+m|-|
|Jump Cursor Left End|0, ^, Home, g0, g^|-|
|Jump Cursor Right End|$, End, g$|-|
|Jump Cursor Top|gg|-|
|Jump Cursor Bottom|G|-|
|Jump Cursor Horizontal Center|gm, gM|-|
|Jump Cursor Vertical Center|M|-|
|<a href="https://github.com/pit-ray/win-vind/wiki/For-Users#jump-cursor-to-any-by-keyboard-map">`Jump Cursor to Any by Keyboard Map`</a>|f, F|-|
|<a href="https://github.com/pit-ray/win-vind/wiki/For-Users#jump-cursor-to-center-of-active-window">`Jump Cursor to Center of Active Window`</a>|t, T|-|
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
|Close Opened File(Tab)|:q, :q!, :qa, :qa!|Ctrl+F4|
|Close Current Window|:cl, :close|Alt+F4|
|`Switch Window`|:sw, :switch|Alt+Tab|
|`Maximize Current Window`|:max, :on, :only|Win+Up|
|`Minimize Current Window`|:min, :hi, :hide|Win+Down|
|`Snap Current Window to Left (resize half of screen)`|:lsplit|Win+Left|
|`Snap Current Window to Right (resize half of screen)`|:rsplit|Win+Right|
|<a href="https://github.com/pit-ray/win-vind/wiki/For-Users#start-command-prompt">`Start Command Prompt`</a>|:sh, :shell|-|
|<a href="https://github.com/pit-ray/win-vind/wiki/For-Users#start-any-application">`Start Any Application`</a>|:!|-|
</details>
<br>
<br>

## Details of Functions
### Jump Cursor to Any by Keyboard Map
Funcation is called by `f->*` or `F->*`. `*` is optional key registered to `enable.kmp`.  
This makes key coordinates on keyboard project coordinates of the desktop.

<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/Jump2Any-image.png?raw=true" width="512">

For example, it maps `Space` key to lower center.  
Thus, if you type `f->RCtrl`, jump mouse cursor to lower right.  

However, keyboard map is very hardware-dependent.  
In default, a config directory has `enable.kmp`, `JP.kmp` or `US.kmp`. You can select language by naming `enable.kmp`.  
If don't like default keyboard mapping, can make optimized `.kmp`.
Rules of `kmp` is as following.  
- the deliminator is space.
- Please write a pair per a line.
- syntax is  
```
 [Xposition]    [Yposition]    [KeyCode]  
```  
`Xposition` and `Yposition` are positive value. Also, Left Upper is (0, 0) and Max value of X means right end, Y does bottom.  
`KeyCode` is ASCII Code or KMPKeyCode.  

**It is not supported `Fn` Key**. In addition, **Toggle Key** for example, `CapsLock` or `NumLock`, is sometimes ignored because kept the push-down-state of key by hardware according to a product.

If you use installer, setting file is created `~/.win-vind/enable.kmp`, use zip, `./config/enable.kmp`.  

<details><summary>KMPKeyCode List</summary>  

|KMPKeyCode|Means|
|---|---|
|IME|unique key at Japanese keyboard in order to convert IME between Japanese and English|
|Tab|-|
|Enter|`Enter` or `Return`|
|CapsLock|-|
|Left|-|
|Right|-|
|Up|-|
|Down|-|
|BkSpace|`Back Space`|
|LShift|`Left Shift`|
|RShift|`Right Shift`|
|LCtrl|`Left Ctrl`|
|RCtrl|`Right Ctrl`|
|LWin|`Left Windows`|
|RWin|`Right Windows`|
|LAlt|`Left Alt`|
|RAlt|`Right Alt`|
|NoConvert|unique key at Japanese keyboard in order to cancel convert.|
|Convert|unique key at Japanese keyboard in order to convert.|
|Kana|unique key at Japanese keyboard in order to change between Hiragana and Katakana.|
|Esc|`Escape`|
|F1|`Function 1`|
|F24|`Function 24` (supported from 1 to 24)|
|SnapShot|`Print Screen` or `Prt Scr` or `Sys Rq`|
|Scroll|-|
|Pause|`Pause` or `Break`|
|Insert|-|
|Home|-|
|End|-|
|PageUp|-|
|PageDown|-|
|Delete|-|

</details>
<br>

### Jump Cursor to Center of Active Window
Function is called by typing `t` or `T`.  
It makes cursor jump center of most foreground window.  
<br>

### Start Command Prompt  
Function is called by typing `:sh` or `:shell`.  
It start command prompt and is equal to typing `cmd` at Command Prompt.  
You can change started application by rewriting `shell` in `exapp.ini`.  
I recommend you to write full path.  
If you use installer, setting file is created `~/.win-vind/exapp.ini`, use zip, `./config/exapp.ini`.  
<br>

### Start Any Application
Function is called by typing `!*`. `*` is optional command.      
It start a registerd application. You can register command to `exapp.ini` with full path.  
<br>
<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/cmd-demo.gif?raw=true">  
<br>



## Options  
### AutotrackPopup  
You can enable by right-click on Notify Icon(TaskTray).  
For example, if popuped `Are you sure you want to move this file to the Recycle Bin?`, it automatically move cursor to popup.  
<br>  

### DisplayCommand  
You can enable by right-click on Notify Icon(TaskTray).  
It make inputed `:` command to display on screen.  
Configurations relating to its position exist `default.ini`.  