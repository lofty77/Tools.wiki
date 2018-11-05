## 源文件&头文件，都放在一个目录下
本小节对应的源代码所在目录[Demo3](https://github.com/lofty77/Tools/tree/master/cmake/Demo3)  
大多数情况，源文件和头文件会放在不同的目录下。现在假如把 power 函数单独写进一个名为 MathFunctions.c 的源文件里，使得这个工程变成如下的形式：  
```console
liang.liang@ubuntu:~/code/Tools/cmake/Demo3$ tree
.
├── CMakeLists.txt
├── include
│   └── MathFunctions.h
└── src
    ├── main.cc
    └── MathFunctions.cc

2 directories, 4 files
```
这个时候，CMakeLists.txt 可以改成如下的形式：
