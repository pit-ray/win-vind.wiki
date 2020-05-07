## Build instructions  

### How to build Project  
**This project use `<mutex>`**, so some MinGW without it will fail a build.  
In this case, you will need to install other MinGW with `<mutex>`. (select `posix` at item called **Thread** in MinGW-Installer.)


- Automatically Build  
I recommend executing `build.bat`  
``` shell
./build.bat [-debug/-release]
```

- Manualy Build  
If you want to manualy build, use `cmake` and `make` commands as follows.
```shell
mkdir debug
cd debug
cmake -DCMAKE_BUILD_TYPE=Debug -G "MinGW Makefiles" -DCMAKE_SH="CMAKE_SH-NOTFOUND" ..
mingw32-make -f Makefile
cd ..
```  
<br>  

### How to build Installer 
If you want to make installer, please use `cpack` command of **CMake**.  
However, the installer generator of `cpack` use **Nullsoft Scriptable Install System(NSIS)**.  
Therefore, you will need to install its software to your Windows. (<a href="https://nsis.sourceforge.io/Download">Download Link of NSIS</a>)  

**Please change `_USE_INSTALLER` to `true` in `include/path.hpp` before building the installer.**  

- Automatically Build  
I recommend executing `create_ins.bat`.    
```
./create_ins.bat
```

- Manually Build  
Move directory existed a builded binary.   
```shell
cd debug
cpack .
cd ..
```
<br>  

## Informations relating to this project
- This licence is MIT. (details is in footer.)  
- This GUI is a temporary and simply by Win32API, therefore will be replace by a GUI(For example, Qt...) in the future.
- It is designed by Polymorphism and Pimpl idiom. 
- If you can help me, please request information or `Pull Request`.  
- Class Information.  

## Base classes 
- `BindedFunction` or `BindedFunctionWithCreator`  
this class is called by typing bind-key shown in `default.xml`.  If you want to implement new functions(:=NewFunction), inherit from `BindedFunction` or `BindedFuntionWithCreator`.  
`BindedFunction` is most pure base class, derived class is needed to implement `do_process` function and `name` function.  
`BindedFunctionWithCreator` is derived CRTP(Curiously recurring template pattern) class from `BindedFunction`. if inherited, it become to have factory static functions, for example, `NewFunction::create`, `NewFunction::create_with_cache`. its derived class is needed to implement `sprocess` and `sname`.  
In the end, you must register to `KeyBinder` class.  

- `Command` or `CommandWithCreator`  
This is called by `:*`. You can implement new commands, please do like `BindedFunction`.  

- `DynamicOption`  
Please use it in order to allow to change ON/OFF on running process, use dynamically resource need to refresh resource.   
If you want to implement new options, its derived class is need to implement `do_process`, `do_disable`, `do_enable`, `name`.  In addition, add name `option.ini`.  
In the end, you must register to `OptionLoader` class.  
<br>
 
## Development Enviroment
||Product and Version|
|---|---|
|OS|Windows 10 Home 64bit 1909|
|Framework|MinGW-W64-builds-4.3.5, CMake 3.14.4|
|Compiler|GNU GCC 8.20|
|Used Library|Boost 1.72.0, Win32API, STL|
|CPU|AMD Ryzen 2600|