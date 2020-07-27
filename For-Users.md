Thank you for visiting these pages!!!!  
  
If you read this, you would be a Vim specialist or accustomed to Vim.  
Therefore, I want to explain only some differences between `win-vind` and Vim.  

Should you have any questions, please send message to me.  

## Supported OS
|OS|version|
|---|---|
|Windows 10|1909|  
<br>

## Download
### Latest Version
|Type|URL|
|---|---|
|Installer|<a href="https://github.com/pit-ray/win-vind/blob/master/bin/setup_win-vind_1.2.0_beta.exe">Download</a>|
|Zip|<a href="https://github.com/pit-ray/win-vind/tree/master/bin/win-vind">Download</a>|
<br>

Please refer to <a href="https://github.com/pit-ray/win-vind/blob/master/latest_log.md">latest_log.md</a>.

### Stable Version (v1.2.0β)  
|Type|URL|
|---|---|
|Installer|<a href="https://github.com/pit-ray/win-vind/releases/download/v1.2.0-beta/setup_win-vind_1.2.0_beta.exe">Download</a>|
|Zip|<a href="https://github.com/pit-ray/win-vind/releases/download/v1.2.0-beta/win-vind_1.2.0_beta.zip">Download</a>|
<br>

## Overview
<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/mode_overview_2.jpg?raw=true" width=700 title="Mode Overview">

`win-vind` has plenty of hotkeys and commands, but they are based on the original Vim. Some little differences are that its mode has two layers and its unique functions for GUI. Concretely, they are `GUI Mode` and `Editor Mode`.

<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/GUIandEditor.jpg?raw=true" width=700>


### GUI Mode
This is default mode after starting `win-vind`. The target is the mouse cursor. For instance, if you input `h`, moves it to left.  However, it does not have a concept called rows and columns, so I implemented a wealth of alternative functions.  
<br>

### Editor Mode
It enables to emulate Vim when using general text editors, for instance, `notepad.exe` or `Microsoft Office Word`. The target is each caret of text controls. In other words, you can operate a text editor that mainly control by a mouse with key binds of the original Vim.
<br>
<br>

## Core System  
- `F8 + F9` is safe forced termination.  
- **win-vind** cannot operate some windows given high-rank authorization than itself. For example, if you start Task Manager having the highest authorization and select its window, you cannot move, click or scroll the mouse cursor by **win-vind**. If you want to operate all windows, I recommend giving **win-vind** the administrator authorization. (Please use **Task Scheduler**.)  

<br>  


## Key Binding List
### Rules of following list
- `[key1](+)[key2]` means typing key1 and key2 with same timing.
- `[key1]->[key2]` means typing key2 after key1.  
- `|` means `or`.   
- distinguished between upper and lowercase letters. For example, `a` means `a`, `A` does `Shift+a`.

You could view full binding lists at `Preferences/Bind Lists` in the system tray.   
<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/bind_lits.jpg?raw=true" width=600>  

<details><summary>GUI Key Bindings</summary>

|Functions|binds|
|---|---|
|Normal Mode|Left(+)ESC \| Right(+)ESC \| Up(+)Esc \| Down(+)Esc \| F9|
|Editor Mode|I|
|Hold Mouse Left Pressing|v|
|Select All|V|
|<a href="https://github.com/pit-ray/win-vind/wiki/For-Users#jump-cursor-to-any-by-keyboard-map">Jump Cursor to Any by Keyboard Map</a>|f \| F|
|<a href="https://github.com/pit-ray/win-vind/wiki/For-Users#jump-cursor-to-center-of-active-window">Jump Cursor to Center of Active Window</a>|t \| T|
|Click Left|o \| O|
|Click Right|a \| A|
|Switch Virtual Desktop to Left|g->T|
|Switch Virtual Desktop to right|g->t|
|Close Current Window|Ctrl(+)w->q \| Ctrl(+)w->c|
|Switch Window|Ctrl(+)w->s|
|Maximize Current Window|Ctrl(+)w->k \| Ctrl(+)w->a|
|Minimize Current Window|Ctrl(+)w->j \| Ctrl(+)w->i|
|Snap Current Window to Left (resize half of screen)|Ctrl(+)w->h \| Ctrl(+)w-><|
|Snap Current Window to Right (resize half of screen)|Ctrl(+)w->l \| Ctrl+w->>|
|Move to Next Page|>|
|Move to Previous Page|<|
</details>

<details><summary>GUI Commands</summary>

|Functions|Commands|
|---|---|
|Save Opened File|:w \|:w_f \|:w_a \| :w_c \| :up \| :wall|
|Close Opened File(Tab)|:q \| :q! \| :qa \| :qa!|
|Close Current Window|:cl \| :close|
|Switch Window|:sw \| :switch|
|Maximize Current Window|:max \| :on \| :only|
|Minimize Current Window|:min \| :hi \| :hide|
|Snap Current Window to Left (resize half of screen)|:lsplit|
|Snap Current Window to Right (resize half of screen)|:rsplit|
|Open New Window|:new|
|Reload Current Window|:reload|
|<a href="https://github.com/pit-ray/win-vind/wiki/For-Users#start-command-prompt">Start Command Prompt</a>|:sh \| :shell|
|<a href="https://github.com/pit-ray/win-vind/wiki/For-Users#start-any-application">Start Any Application</a>|:!|
|Show `win-vind` Config Window|:set \| :config|
|Exit `win-vind`|:exit|
|Open Other File|:find \| :e \| :e! \| :open \| :edit \| :edit!|
|<a href="https://github.com/pit-ray/win-vind/wiki/For-Users#make-directory">Make Directory</a>|:mkdir \| :md|
</details>
<br>
<br>

## Details of Functions
### Jump Cursor to Any by Keyboard Map
This makes key coordinates on keyboard project coordinates of the desktop.

<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/Jump2Any-image.png?raw=true" width="512">

For example, it maps `Space` key to the lower center.  
Thus, if you type `f->RCtrl`, jump mouse cursor to lower right.  

Function is called by `f->*` or `F->*`. `*` is optional a key registered to `.kmp`.  
You are able to choose keyboard type at `Preferences/Settings/Common/Keyboard Type`.  

<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/kb_type.jpg?raw=true">

It is loaded each `.kmp` according to a choice, as follows.  
|Item|loaded file name|
|---|---|
|JP(106/109)|JP.kmp|
|US(101/102)|US.kmp|
|Custom|custom.kmp|

However, the keyboard map is very hardware-dependent.  
If you don't like default keyboard mapping, can make optimized `custom.kmp`.  
Rules of `kmp` are as follows.  
- the delimiter is space.
- Please write a pair per line.
- syntax is  
```
 [Xposition]    [Yposition]    [KeyCode]  
```  
`Xposition` and `Yposition` are positive values. Also, Left Upper is (0, 0) and Max value of X means right-end, Y does bottom.  
`KeyCode` is ASCII Code or KMP Key Code.  

**It is not supported `Fn` Key**. In addition, **Toggle Key** for example, `CapsLock` or `NumLock`, is sometimes ignored because kept the push-down-state of the key by hardware according to a product.

If you use an installer, setting file is created `~/.win-vind`, use zip, `config`.  

<details><summary>KMP Key Code List</summary>  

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
Its function is called by typing `t` or `T`.  
It makes cursor jump center of most foreground window.  
<br>

### Start Command Prompt  
Its function is called by typing `:sh` or `:shell`.  
It starts command prompt and is equal to typing `cmd` at Command Prompt.  
You can change started application by rewriting `shell` in `Preferences/Shortcut Apps`.  
<img src="https://github.com/pit-ray/pit-ray.github.io/raw/master/win-vind/config_shortapps.jpg?raw=true" width=512>
<br>

### Start Any Application
Its function is called by typing `!*`. `*` is an optional command.      
It starts a registered application and you can register command to `Preferences/Shortcut Apps`.  

If you register `notepad.exe` as `notepad`, could launch it by typing `:!notepad` like below.
<img src="https://github.com/pit-ray/pit-ray.github.io/blob/master/win-vind/cmd-demo.gif?raw=true">  
<br>

### Make Directory
Its function is called by `:mkdir C://FULLPATH/DIRNAME` or `:mkdir DIRNAME`.  
The latter's path is directory opening by `explorer.exe`.  

## Options  
There are settings at `Preferences/Options` in the system tray.  

### AutotrackPopup  
For example, if shown `Are you sure you want to move this file to the Recycle Bin?`, it automatically moves the cursor to popup.  
<br>  

### DisplayCommand  
It makes input `:` command to display on the screen.  