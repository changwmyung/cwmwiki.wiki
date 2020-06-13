This page includes various tips and useful command lines for linux operating system. 

### Moving all files except one.
First you need to extend regexes in ~/.bashrc file. Put the following line in the ~/.bashrc file as:

$`shopt -s extglob`

Now, it's all set! For instance, if you want to move all files to a folder `folder1/` except a file `exception` from the following 

$ls

$`file1` `file2` `exception` `folder1/`

then you use a command $`mv !(exception) folder1/`. 