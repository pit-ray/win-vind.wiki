## Build instructions
recommend executing build.bat  
``` shell
./build.bat [-debug/-release]
```

If you want to manualy build, do as follows.
```shell
mkdir debug
cd debug
cmake -DCMAKE_BUILD_TYPE=Debug -G "MinGW Makefiles" -DCMAKE_SH="CMAKE_SH-NOTFOUND" ..
mingw32-make -f Makefile
cd ..
```
If you want to make installer, please as follows.
```shell
cd debug
cpack .
cd ..
```
<br>  

## Informations relating to this project
- This licence is MIT.
- This GUI is a temporary and simply by Win32API, therefore will be replace by a GUI(For example, Qt...) in the future.
- It is designed by Polymorphism and Pimpl idiom. Base classes are `BindedFunction` or `BindedFunctionWithCreator`, `Command` or `CommandWithCreator`, `DynamicOption`. First class is called by inputting short key command shown in `config/default.xml`. For example, `gg` is jumping to top. Next class is done by `:`, for example, `:w` is saving file. In the end, `DynamicOption` use in order to change on running process, use dynamically resource need to refresh resource. For example, display inputed command. Please register `BindedFunction` and `Command` to `KeyBinder`, `DynamicOption` to `OptionLoader`.
- If you can help me, please request information or `Pull Request`.


## Development Enviroment
||Name and Version|
|---|---|
|OS|Windows 10 Home 64bit 1909|
|Framework|MinGW-W64-builds-4.3.5|
|Compiler|GNU GCC 8.20|
|Library|Boost 1.72.0, Win32API, STL|
|CPU|AMD Ryzen 2600|