>  Artistic Style is a source code indenter, formatter, and beautifier for the C, C++, C++/CLI, Objective‑C, C# and Java programming languages.

## Usage
            astyle [OPTIONS] File1 File2 File3 [...]

            astyle [OPTIONS] < Original > Beautified

    When indenting a specific file, the resulting indented file RETAINS
    the original file-name. The original pre-indented file is renamed,
    with a suffix of '.orig' added to the original filename.

    Wildcards (* and ?) may be used in the filename.
    A 'recursive' option can process directories recursively.

    By default, astyle is set up to indent with four spaces per indent,
    a maximal indentation of 40 spaces inside continuous statements,
    a minimum indentation of eight spaces inside conditional statements,
    and NO formatting options.


## Option

`--suffix=none  OR  -n  `  
Do not retain a backup of the original file.    

`--recursive  OR  -r  OR  -R  `  
Process subdirectories recursively.    
***

## Case
`astyle -r my_dir/ *.cpp   my_dir/ *.c   my_dir/ *.hpp   my_dir/ *.h  `  
美化my_dir目录及其子目录下所有的cpp，c，hpp，h文件。美化后的文件会覆盖原来的文件；原来的文件会以.orig后缀备份  

`astyle my_dir/fool.cpp my_dir/foo.h  `  
美化指定的两个文件：my_dir/fool.cpp和my_dir/foo.h。美化后的文件会覆盖原来的文件；原来的文件会以.orig后缀备份  

`astyle -n -r my_dir/*.cpp   my_dir/*.c   my_dir/*.hpp   my_dir/*.h  `  
美化my_dir目录及其子目录下所有的cpp，c，hpp，h文件。美化后的文件会覆盖原来的文件；不备份原来的文件  