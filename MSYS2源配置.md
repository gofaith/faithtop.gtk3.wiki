# msys2的中国源配置

编辑 `C:/msys2/etc/pacman.d/mirrorlist.mingw32` ，在文件开头添加：

`Server = https://mirrors.tuna.tsinghua.edu.cn/msys2/mingw/i686`

编辑 `C:/msys2/etc/pacman.d/mirrorlist.mingw64` ，在文件开头添加：

`Server = https://mirrors.tuna.tsinghua.edu.cn/msys2/mingw/x86_64`

编辑 `C:/msys2/etc/pacman.d/mirrorlist.msys` ，在文件开头添加：

`Server = https://mirrors.tuna.tsinghua.edu.cn/msys2/msys/$arch`