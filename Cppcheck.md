Cppcheck

> Cppcheck is an analysis tool for C/C++ code. Unlike C/C++ compilers and many other analysis tools, it
> doesn't detect syntax errors. Instead, Cppcheck detects the types of bugs that the compilers normally fail
> to detect. 

##  Checking a file
If you save that into file1.c and execute following command to check the fiel1.c:  

`cppcheck file1.c`


## Checking all files in a folder
Normally a program has many source files. And you want to check them all. Cppcheck can check all source files in a directory:  

`cppcheck path`

If "path" is a folder then cppcheck will recursively check all source files in this folder.  

Checking path/file1.cpp...  
1/2 files checked 50% done  
Checking path/file2.cpp...  
2/2 files checked 100% done  
