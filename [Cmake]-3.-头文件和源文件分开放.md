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

```cmake
# Set the minimum version of CMake that can be used
# To find the cmake version run
# $ cmake --version
cmake_minimum_required(VERSION 3.5)

# Set the project name
project (Demo3)

# Create a sources variable with a link to all cpp files to compile
set(SOURCES
    src/MathFunctions.cc
    src/main.cc
)

# Add an executable with the above sources
add_executable(Demo3 ${SOURCES})

# Set the directories that should be included in the build command for this target
# when running g++ these will be included as -I/directory/path/
# PROJECT_SOURCE_DIR : root directory of the project
target_include_directories(Demo3
    PRIVATE 
        ${PROJECT_SOURCE_DIR}/include
)
```
这里存在两个问题
1. 目前只src 文件只有两个源文件，如果以后新增了若干个，就得针对`CMakeLists.txt`做修改。
2. 一般项目名和可执行文件名字保持一致，该项目中，Demo3 出现了三次，我们应该用变量去替换这些重复。

