**Welcome to the multi-threading-git-build wiki!**

**Please follow below steps to use this script**

1. Take latest script "code.sh" and put into same directory where all your git repository resides.
2. Execute one of following command

`code.sh t`
This command will execute given command in multi threading mode, with default 20 threads.
 
`code.sh build`
This command will execute given command in multi threading mode, with default 20 threads. It will also build git repo in multi threading mode with option -T 4C

`code.sh`
This is a default command which will execute git command in sequential mode.
