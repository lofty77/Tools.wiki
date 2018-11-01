## 介绍
Valgrind工具组提供了一套调试与分析错误的工具包,能够帮助你的程序工作的更加准确，更加快速。这些工具之中最有名的是Memcheck。它能够识别很多C或者C++程序中内存相关的错误，这些错误会导致程序崩溃或者出现不可预知的行为。 

接下来会以最短的篇幅告诉你如何使用Memcheck来识别你写的程序中的内存错误。你可以从用户手册中获取Memcheck的完整文档以及其他工具的使用说明。

## 准备你的程序
在编译程序时开启 `-g` 选项来引入调试信息,这样Memcheck的错误信息中能够准确的显示问题代码的序号。

## 在Memcheck下运行你的程序
如果你的程序按照以下方式运行:  
`myprog arg1 arg2`  
请使用下述命令来执行内存检查:  
`valgrind --leak-check=yes myprog arg1 arg2`  

Memcheck是默认的工具,开启`--leak-check`选项会启动内存泄露检查.  
你的程序会比正常运行慢很多(大概20到30倍),并且会使用更多的内存.Memcheck会记录检测到的内存错误和内存泄露信息.

## 解释Memcheck的输出信息
这是我们的用于示例的C程序代码,其文件名为`a.c`,这段代码中有一个内存错误和内存泄露问题.  
`#include <stdio.h>  `  
`void f(){  `  
    `int * x = malloc(10 * sizeof(int));  `  
    `x[10] = 0;  //problem 1: heap block overrun  `  
                `//problem 2: memory leak -- x not freed  `  
`}  `  
`int main(){  `  
    `f();  `  
    `return 0;  `  
`}  `  

