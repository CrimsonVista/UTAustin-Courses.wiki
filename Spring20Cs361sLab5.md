This lab is designed to teach you a bit about programming language sandboxing.

## Getting started

We have uploaded a `sandbox.tgz` file to Canvas. Please download it and unzip it somewhere in your Virtual Machine that you used for lab 4. Inside will be a `pypy` installation that was compiled for Sandboxing. The zip file has not top level directory, so you should unzip this inside an empty folder. For example, you could create a folder `~/sandbox` under your home directory, and unzip the tar file within it. If you used this folder structure, you would get something like this:

    /home/name/sandbox/pypy
    /home/name/sandbox/lib-python
    /home/name/sandbox/lib-pypy
    /home/name/sandbox/py
    /home/name/sandbox/pypy
    /home/name/sandbox/rpython

PLEASE NOTE: pypy by default no longer supports sandboxing. I personally updated pypy code in order to make this work. Do not install from source, or install the Ubuntu pypy modules.

Once unzipped, you should be able to immediately test out the interactive shell in sandbox mode. You need to change directories to the `pypy/sandbox` dir. Then:

    /home/name/sandbox/pypy/sandbox/$ python3 pypy_interact.py pypy3-c-sandbox
    <some intro lines>
    >>>>

You've started a special Python shell that is in sandbox mode. In this mode, even the filesystem is virtualized. For example, import `os` and try doing some file operations

    >>>> import os
    >>>> os.listdir('/')
    ['bin', 'tmp', 'dev']

This file system is almost completely made up. Nothing matches what is on the real filesystem. What is going on here?

Well, a lot of things. The real heart of this system is `pypy3-c-sandbox`. This is a binary python interpreter, similar to the normal `python3`. But during its compilation, it was gutted so that all syscalls intercepted. A syscall is a call to the operating system and is required for just about any potentially "dangerous" operation, including filesystem accesses.

The `pypy3-c-sandbox` interpreter, upon receiving a syscall, sends the data out to another, controlling, program. Where is that happening?

You will notice that `pypy3-c-sandbox` is not being invoked directly. Rather, it is invoked as an argument of `pypy_interact.py`. This python script is the controller for the sandbox. It launches `pypy3-c-sandbox` and communicates with it using stdin/stdout. When `pypy3-c-sandbox` encounters a syscall, it will send the call and the arguments to `pypy_interact.py`. This secondary program is a policy and policy enforcement script. It decides if a syscall will be allowed AND how the syscall will behave! The default, out-of-the-box implementation does not allow opening any file for writing, and only files within `/tmp` for reading. It does not even allow for changing directories! (Try, for example, `os.chdir`, or try opening a file for writing).

## Untrusted Code Policies

Every single day, you trust an awful lot of code. Almost all major websites have code running in the browser in one form or another. JavaScript is everywhere.

That's incredibly dangerous. Just think about how much of a security risk it would be if navigating to a website could cause your hard disk to be deleted. We trust that Browsers keep the JavaScript we download _sandboxed_. That means, the downloaded program can't do any real damage to your computer.

One of the first languages to really incorporate this idea was Java. Java Applets were designed to be safe to run anywhere. The Java Sandbox was to make them innocuous, no mater what code they contained.

Unfortunately, the Java Sandbox failed. It has been deprecated and you shouldn't trust it.

But the ideas have survived and continue to be employed in JavaScript and other languages.

The goal of this lab is for you to learn how to "sandbox" python so that even if you downloaded an "evil" script from a classmate, it couldn't do any serious harm to your computer.

## Running a Python Script with the Sandbox

You've already run the Sandbox in interactive mode. Now it's time to execute a script. One such file, `test1.py` is already included. Let's try to run it.

    /home/name/sandbox/pypy/sandbox/$ python3 pypy_interact.py pypy3-c-sandbox test1.py

What happened? You should have received some form of file-not-found error. Why? The file is literally right there... in the same directory. Why can't it find it?

Remember, as soon as the interpreter starts, ALL SYS CALLS ARE INTERCEPTED. Literally every one, including the syscalls for loading a file to execute! So, if the interpreter goes looking for a file `test1.py`, it has to find it in the virtual file system! Sadly, `test1.py` is not anywhere to be found in this virutalized tree.

How do we put it there? For our purposes, all files for our use need to be in the `/tmp` directory. This directory is not the real `/tmp` on your system. If you do a directory listing of both of those directories, you'll see that the virtual temp directory is empty. There's nothing in it, regardless of what's in your real `/tmp`.

The `pypy_interact.py` script allows you to specify a *real* path as the virtual `/tmp` path. For convenience, we'll just make the current path the `/tmp` path. Let's quickly do this in interactive mode again:

     /home/name/sandbox/pypy/sandbox/$ python3 pypy_interact.py --tmp=. pypy3-c-sandbox 
     <introductory lines>
     >>>> import os
     >>>> os.listdir("/")

This time, you should find it thinks the contents of `/tmp` are the same as `/home/name/sandbox/pypy/sandbox`. This is because we told the *virtual* file system that its `/tmp` directory contents cam from the real path on the real system. 

Now we can execute test1.py.

    /home/name/sandbox/pypy/sandbox/$ python3 pypy_interact.py --tmp=. pypy3-c-sandbox test1.py

Why does it work now?! Because when `pypy3-c-sandbox` starts up, the current working directory is `/tmp`. The virtual `/tmp` path is the same as the real path for `/home/name/sandbox/pypy/sandbox`. Because `test1.py` is in this path, when `pypy3-c-sandbox` goes looking for it, it can find it. Now it can execute the script.

Why do we even have a virtual file system? To prevent an "evil" script from being able to call `os.system("rm -rf /")`

WARNING: Although the sandboxed interpreter can do a heck of a lot of "real" python, it does have some significant limitations. First of all, it won't run ANY library that has a non-python-based implementation. Some python scripts aren't implemented in python; they have a thin python shell that wraps a binary shared object (.so) file. The reason many libraries are implemented this way is speed; the binary code executes hundreds to thousands of times faster than regular python. But the Sandbox can't have it. If it allowed this, the sandbox could be bypassed by an evil SO-based library. So don't get too aggressive with trying to run "regular" python scripts. 

## Lab Assignment

In this lab, you are going to create a new policy/controller for the sandbox that will permit three additional operations. These operations are:

1. Change directory
1. Create files for writing
1. Permit sockets

The first assignment is super easy, but it will permit us to get our feet wet.