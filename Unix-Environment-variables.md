For the uninitiated, the Unix environment can take some getting use to, but in no time it'll become second nature.

To start, here is a tutorial where one can find instructions on how to do certain tasks:

[Unix Tutorial](http://www.ee.surrey.ac.uk/Teaching/Unix/)

One should refer to the above and other resources online to learn about how to do some basic tasks:
* Navigate the file system (commands of interest: cd, pwd)
* Make a directory (commands: mkdir)
* Manipulate files( commands: cp, rm )
* Tunnel to and from other machines (commands: ssh)
* Copy files to/from other machines (commands: scp,rsync)
* Parse files (commands: cat, awk, grep, sed)

## Environment Variables

One concept that is important to understand is how environment variables work.

When you open the terminal program, you are provided an instance of a "shell", a command-line interface that allows you to interact with the linux operating system.

It is here where you can type in commands like the ones above. But how does the shell know what program to run when you type in a command? The answer is that there are special environment variables that help it determine what to run.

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
Oops! No more commands. But don't worry, just close your terminal instance and open another one. The shell will go back to its default and things will work again. Over the course of working with code, you'll have to set the path variable (and others) to allow the shell to find certain pieces of software. Don't worry about making a mistake, you can always close and open a new terminal. But in general you want to pre-pend to the PATH variable.

For example, let's point to some directory that has some commands we want the shell to be able to find. We do this by:

```
export PATH=/home/twongjirad/mycommands:$PATH
```

Now the path variable looks like this:

```
/home/twongjirad/mycommands:/Users/twongjirad/software/root-6.06.00/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin:/opt/X11/bin:/Library/TeX/texbin:/usr/texbin
```


