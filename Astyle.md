>  Artistic Style is a source code indenter, formatter, and beautifier for the C, C++, C++/CLI, Objective‑C, C# and Java programming languages.

### Usage

>     --suffix=none  OR  -n
>     Do not retain a backup of the original file.

>     --recursive  OR  -r  OR  -R
>     Process subdirectories recursively.
***


`astyle -r my_dir/ *.cpp   my_dir/ *.c   my_dir/ *.hpp   my_dir/ *.h  `  
美化my_dir目录及其子目录下所有的cpp，c，hpp，h文件。美化后的文件会覆盖原来的文件；原来的文件会以.orig后缀备份  

`astyle my_dir/fool.cpp my_dir/foo.h  `  
美化指定的两个文件：my_dir/fool.cpp和my_dir/foo.h。美化后的文件会覆盖原来的文件；原来的文件会以.orig后缀备份  

`astyle -n -r my_dir/*.cpp   my_dir/*.c   my_dir/*.hpp   my_dir/*.h  `  
美化my_dir目录及其子目录下所有的cpp，c，hpp，h文件。美化后的文件会覆盖原来的文件；不备份原来的文件  