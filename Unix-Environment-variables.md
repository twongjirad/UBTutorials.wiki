To start, the link below provides some introductory tutorials to working with Linux. I recommend this.

* [Linux tutorial](https://www.digitalocean.com/community/tutorial_series/getting-started-with-linux)

However, I've also provided the following notes indicating some of the basics that come into my everyday work.

# The Terminal

Most of the time when you are doing work, you'll be doing so through a linux terminal emulator.  This is a program where you can type in commands.  When you open the terminal program, you are provided an instance of a "shell", a command-line interface that allows you to interact with the linux operating system.

## Some terminal commands to know

One should refer to the above link and other resources online to learn about how to do some basic tasks. But here are a list of some of the most commands I use

### Navigate the file system
* `ls`: list the contents of the current directory. Use `ls -lh` to make a nice list with human readable values
* `cd [directory name]`: change directory. note that to go up a directory tree, use `cd ..`. You can go up more directories via `../../../` and so on.  `cd -` takes you to the last directory you were in before you navigated to the current one.
* `mkdir [new directory name]`: Make a directory
* `locate [filename]`: shows you a list of file paths for files with that name
* `which [command]`: shows you where a command lives

###  manipulate files
* `cp [original filename] [new filename]`: copy a file
* `rm [file]`: remove a file. To remove a folder, use `rm -r [folder]`
* `cat [filepath]`: dump the contents of a file
* `mv [original file path] [new file path]`: move a file. Also use this to change the name of the file.

### Between machines
 
* `ssh -XY [username]@[machinename]`: Tunnel to and from other machines
* `scp [local file] [username]@[machinename]:[remote file path]`: Copy files to/from other machines. Switch the order of the last two arguments to copy a file from the remote machine to your local machine

### Misc
* `echo [something]`: prints something to screen. One use is to print the value of shell environment variables. We'll discuss more about this below.

### Advanced Linux-Fu

At some point, you should learn how to use `awk` and `sed`. I'll leave it to other online materials to teach you how.

## Some short-cuts to know

There are also some short-cut commands that are incredibly useful when typing into the terminal prompt

* TAB: tapping TAB will show you the available options to complete the current command for file path.  If there is only one, it completes it for you! use this as much as possible.
* CRTL-a: goes to the beginning of the command line
* CRTL-e: goes to the end of the line
* ESCAPE-b: go backwards until hitting a special character.
* CRTL-k: kill everything after the current position of the cursor. the contents go into the copy buffer
* CRTL-y: paste the copy buffer contents back into the line

### Grep

If you don't know where something is, or you want to search a file, `grep` is the tool to turn to. For example, say I'm in some directory, which itself has a few directories:

    twongjirad@tmw-Blade:~/working/larbys/larlitecv$ ls
    app  arxiv  bin  build  configure.sh  core  dump  example_setup.sh  GNUmakefile  Makefile  mysetup.sh  python  README.md  setup.sh  setup.sh~  tests

Let's say I want to know which files contain the string 'BoundaryMuonTagger'. I can do

    grep -ir boundarymuontagger *

The flags `i` says to not worry about case, and `r` says to search recursively, that is, explore all the subfolders.

And it will provide a list of files and the line where it appears:

    ...
    app/GapChs/bin/gapch.cfg~:BoundaryMuonTagger: {
    Binary file build/TaggerTypes/BoundaryEndPt.o matches
    build/TaggerTypes/TaggerTypesDict.cxx:#include "BoundaryMuonTaggerTypes.h"
    build/TaggerTypes/TaggerTypesDict.cxx:            instance("larlitecv", 0 /*version*/, "BoundaryMuonTaggerTypes.h", 4,
    build/TaggerTypes/TaggerTypesDict.cxx:"BoundaryMuonTaggerTypes.h",
    ...

## Environment Variables

One key concept to understand is how environment variables work.

It is here where you can type in commands like the ones above. But how does the shell know what program to run when you type in a command? The answer is that there are special environment variables that help it determine what to run.

(NOTE: I am going to assume you are using `bash`, one type of shell. There are other types with separate commands. Other common types is C-shell and Z-shell. But the idea of environment variables is still the same.)

Type the command

```
export
```

You'll see a bunch of text returned.  This is what my laptop returns.

```
declare -x Apple_PubSub_Socket_Render="/private/tmp/com.apple.launchd.X0204CYZ63/Render"
declare -x CMAKE_PREFIX_PATH="/Users/twongjirad/software/root-6.06.00"
declare -x DISPLAY="/private/tmp/com.apple.launchd.KBrhSp0ZJ8/org.macosforge.xquartz:0"
declare -x DYLD_LIBRARY_PATH="/Users/twongjirad/software/root-6.06.00/lib"
declare -x HOME="/Users/twongjirad"
declare -x HOMEBREW_GITHUB_API_TOKEN="8e2e336b3e61c6d78e4c0391e753e45c5e74c06f"
declare -x LANG="en_US.UTF-8"
declare -x LD_LIBRARY_PATH="/Users/twongjirad/software/root-6.06.00/lib"
declare -x LIBPATH="/Users/twongjirad/software/root-6.06.00/lib"
declare -x LOGNAME="twongjirad"
declare -x MANPATH="/Users/twongjirad/software/root-6.06.00/man/man1:/usr/local/share/man:/usr/share/man:/opt/X11/share/man:/Library/TeX/texbin/man:/Applications/Xcode.app/Contents/Developer/usr/share/man:/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/share/man"
declare -x OLDPWD
declare -x PATH="/Users/twongjirad/software/root-6.06.00/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin:/opt/X11/bin:/Library/TeX/texbin:/usr/texbin"
declare -x PWD="/Users/twongjirad"
declare -x PYTHONPATH="/Users/twongjirad/software/root-6.06.00/lib"
declare -x ROOTSYS="/Users/twongjirad/software/root-6.06.00"
declare -x SECURITYSESSIONID="186a8"
declare -x SHELL="/bin/bash"
declare -x SHLIB_PATH="/Users/twongjirad/software/root-6.06.00/lib"
declare -x SHLVL="1"
declare -x SSH_AUTH_SOCK="/private/tmp/com.apple.launchd.dVqjS2Bgg1/Listeners"
declare -x TERM="xterm-256color"
declare -x TERM_PROGRAM="Apple_Terminal"
declare -x TERM_PROGRAM_VERSION="361.1"
declare -x TERM_SESSION_ID="EE415C15-193E-434F-B918-23EA5B07166D"
declare -x TMPDIR="/var/folders/96/bwt_s2sn189345b900k0nt2h0000gn/T/"
declare -x USER="twongjirad"
declare -x XPC_FLAGS="0x0"
declare -x XPC_SERVICE_NAME="0"
declare -x __CF_USER_TEXT_ENCODING="0x1F5:0x0:0x0"
```

The portion on the left hand side of the equal signs are defined environment variables. The right hand side are their stored values. Arguably, the most two important are PATH and LD_LIBRARY_PATH. (Note for OS X users the former is also DYLD_LIBRARY_PATH)

### PATH

Let's look at what is stored in the path variable:

```
echo $PATH
```

```
/Users/twongjirad/software/root-6.06.00/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin:/opt/X11/bin:/Library/TeX/texbin:/usr/texbin
```

This a colon-separated list of directories.  When you type a command, such as 'ls' or 'cd', what the shell does is it goes into each one of these directories and looks for that command.  When it finds the command, it stops looking.

For example, type

```
which ls
```

This returns
```
/bin/ls
```
which means that the shell finds the ls command in the '/bin' folder (where most of the system commands live).

You can mess up the shell if you mess up the path variable. For example, if in my shell instance I type:
```
export PATH=
```
which blanks the PATH variable, I can try 'ls' and get:
```
taritrees-air:~ twongjirad$ ls
-bash: ls: No such file or directory
```
Oops! No more commands. But don't worry, just close your terminal instance and open another one. The shell will go back to its default and things will work again. Over the course of working with code, you'll have to set the path variable (and others) to allow the shell to find certain pieces of software. Don't worry about making a mistake, you can always close and open a new terminal. But in general you want to prepend to the PATH variable.

For example, let's point to some directory that has some commands we want the shell to be able to find. We do this by:

```
export PATH=/home/twongjirad/mycommands:$PATH
```

Now the path variable looks like this:

```
/home/twongjirad/mycommands:/Users/twongjirad/software/root-6.06.00/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin:/opt/X11/bin:/Library/TeX/texbin:/usr/texbin
```

### LD_LIBRARY_PATH

This is another important environment variable. To understand why, one has to let me digress a little bit about how programs are organized.

So any executable, such as the commands above, is simply a set of instructions for the computer.  Very often, many of the commands that a program uses was written by someone else and provided as a "library".  These libraries contain a list of functions (and other stuff) and their definition. When a program gets put together it has to make sure it knows how to perform every instruction it is given.  

One has two options to do this. The first is that one can copy all of the function definitions into the program (an operation known as static linking). This is nice, that means that a program can stand on its own in some sense. But this is hardly done except in certain special cases, because it makes the program take up a lot of disk space.  

The other option is to have the program store a list of libraries which have the functions it needs (an operation known as dynamic linking).  This is preferred as this greatly shrinks the program size.  However, there is a cost. At run-time, when a program needs to execute a function, it needs to find the library that keeps it. How does it do that, typically it knows to use the LD_LIBRARY_PATH. Like the PATH variable, the LD_LIBRARY_PATH variable is a colon-separated list of folders. 

Take for example the 'root' program, which you will use a lot in high energy physics.

I can type the command
```
root
```
and it starts up it's interaction command-line program:
```
Taritrees-MacBook-Air:~ twongjirad$ root -l
root [0] 
```

Again, the shell knows what program to run, because the folder that contains the root program is in the PATH variable.  Likewise, the libraries that root uses is in the LD_LIBRARY_PATH. I'm showing what's in my shell when I am running on the one of the fermilab microboone machines
```
echo $LD_LIBRARY_PATH
/grid/fermiapp/products/larsoft/xrootd/v3_3_4a/Linux64bit+2.6-2.12-e5-prof/lib64:/grid/fermiapp/products/larsoft/libxml2/v2_9_1/Linux64bit+2.6-2.12-prof/lib:/grid/fermiapp/products/larsoft/mysql_client/v5_5_36/Linux64bit+2.6-2.12-e5/lib:/grid/fermiapp/products/larsoft/sqlite/v3_08_03_00/Linux64bit+2.6-2.12/lib:/grid/fermiapp/products/larsoft/python/v2_7_6/Linux64bit+2.6-2.12/lib:/grid/fermiapp/products/larsoft/postgresql/v9_1_12/Linux64bit+2.6-2.12/lib:/grid/fermiapp/products/larsoft/pythia/v6_4_28a/Linux64bit+2.6-2.12-gcc482-prof/lib:/grid/fermiapp/products/larsoft/gsl/v1_16/Linux64bit+2.6-2.12-prof/lib:/grid/fermiapp/products/larsoft/fftw/v3_3_3/Linux64bit+2.6-2.12-prof/lib:/grid/fermiapp/products/larsoft/geant4/v4_9_6_p03b/Linux64bit+2.6-2.12-e5-prof/lib64:/grid/fermiapp/products/larsoft/xerces_c/v3_1_1a/Linux64bit+2.6-2.12-e5-prof/lib:/grid/fermiapp/products/larsoft/gcc/v4_8_2/Linux64bit+2.6-2.12/lib64:/grid/fermiapp/products/larsoft/gcc/v4_8_2/Linux64bit+2.6-2.12/lib:/grid/fermiapp/products/larsoft/clhep/v2_1_4_1/Linux64bit+2.6-2.12-e5-prof/lib:/grid/fermiapp/products/larsoft/root/v5_34_18d/Linux64bit+2.6-2.12-nu-e5-prof/lib:/grid/fermiapp/products/larsoft/git/v2_8_2/Linux64bit+2.6-2.12/lib64:/grid/fermiapp/products/larsoft/git/v2_8_2/Linux64bit+2.6-2.12/lib64:/uboone/app/users/tmw/.local/lib:/afs/fnal.gov/files/home/room3/tmw/.local/lib
```
The root directory is buried in there somewhere. It's:
```
/grid/fermiapp/products/larsoft/root/v5_34_18d/Linux64bit+2.6-2.12-nu-e5-prof/lib
```

How about if I blank out my LD_LIBRARY_PATH and try to run root again:
```
export LD_LIBRARY_PATH=
root
/grid/fermiapp/products/larsoft/root/v5_34_18d/Linux64bit+2.6-2.12-nu-e5-prof/bin/root.exe: /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.15' not found (required by /grid/fermiapp/products/larsoft/root/v5_34_18d/Linux64bit+2.6-2.12-nu-e5-prof/lib/libCore.so)
```
Now the program fails to run. As you can see, it's complaining it cannot find 'libCore.so', which is the library that contains the core functions of the `root` program.

Like the PATH variable, you'll modify the LD_LIBRARY_PATH to point to the location of folders that contain the libraries you have written.  Sometimes you will modify it by hand. More often than not, you'll run a script someone wrote to setup this and other environment variables for you.  But, sometimes, you'll mess this variable up. It's ok. Just start a new shell.

#### OS X aside

So the story I told above isn't quite true if you are using OS X el capitan.  As you might find, Apple does things just slightly different than most UNIX distributions.  So in this OS, Apple has gotten away from using the LD_LIBRARY_PATH for security reasons.  You can turn off this off by removing something called SIP.  Just google how to remove SIP if you want to remove it.  If you don't, you have to take care in how you compile programs. You will have to specify where libraries are.

### Custom Variables

The environment variable system is yours to take advantage of.  You can assign a variable name to any combination of characters. (Just don't get carried away and change the name of existing environment variables probably being used by other programs. And definitely don't overwrite PATH AND LD_LIbRARY_PATH.)

One common thing I'll do is assign useful folder locations to environment variables. For example on the fermilab microboone machines, there is a space to keep all of one's data (/uboone/data/users/).  We all create our own folder there.  So often I want to write or read from that location. But instead of typing in the full path all the time, I'm lazy and have defined an environment variable, DATA. So for example, if I want to go to my data folder I can do
```
[ tmw@uboonegpvm03 ~ ]$ cd $DATA
[ tmw@uboonegpvm03 tmw ]$ pwd
/uboone/data/users/tmw
```
(by the way, the command 'pwd' tells you the full path of the directory you're currently in)

To set such a variable, one has to use
```
export DATA=/uboone/data/users/tmw
```
But, again, this is all about laziness, so I don't want to type that every time I open a new shell instance. Instead one can take advantage of a special file in your home directory, '.bash_profile'.  This file will be run by the shell every time it creates a new one. Here is a snippet of mine:

```
...
# Data Folders
export WORK=/uboone/app/users/tmw
export DATA=/uboone/data/users/tmw
export DCACHEDIR=/pnfs/uboone/scratch/users/tmw
export PDCACHE=/pnfs/uboone/persistent/users/tmw

alias root='root -l'

...

```

One can see I've defined some environment variables to help me save some keystrokes. You are encouraged to do the same.

But directory names aren't just what makes the .bash_profile important.  You can setup your shell to use certain programs by default, by setting the PATH and LD_LIBRARY_PATH variables as discussed above. You can also customize the look and behavior of the shell or alias program names.  You can find many instructions online about this.