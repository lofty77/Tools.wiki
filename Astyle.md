>  Artistic Style is a source code indenter, formatter, and beautifier for the C, C++, C++/CLI, Objective‑C, C# and Java programming languages.

    When indenting a specific file, the resulting indented file RETAINS
    the original file-name. The original pre-indented file is renamed,
    with a suffix of '.orig' added to the original filename.

## Usage
###  astyle file1
`    astyle tree.c`  



###     --recursive  OR  -r  OR  -R
    Process subdirectories recursively.
`    astyle -r my_dir/`

###     --suffix=none  OR  -n
    Do not retain a backup of the original file.
`    astyle -n tree.c`
