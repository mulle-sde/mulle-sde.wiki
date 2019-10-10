> The WSL can be any kind of "Linux", but we assume ubuntu 18.04 here.

What this achieves is compiling Windows native executables with a mixture of
WSL (Linux) native and Windows native development tools. We are mostly only
using `bash` here on the Linux side.


## Install Windows Development Environment

* get Visual Studio Community Edition
* get Cmake (cmake.exe) add to PATH
* get Ninja (ninja.exe) place it besides cmake.exe or anywhere else in PATH

## Setup WSL 

Development can not be done on the WSL filesystem, instead create a `src` folder in
`/mnt/d` or wherever you have a windows filesystem mounted.

Install mulle-sde with the installer script (mulle-sde-developer).
Make sure the scripts are in PATH.

## Open WSL via Windows Development Environment

To marry both together start the Windows environment first. Look in Start Menu for "Visual Studio 2017" and inside for "Native x64 Console" or some such. Inside the console, now type `wsl.exe`. 

Now check that you can access `cl.exe`, `cmake.exe`, `ninja.exe` and `mulle-make`.

``
mkdir -p /mnt/d/src
cd /mnt/d/src
mulle-sde init -d hello-world -m c-developer executable
cd hello-world
mulle-make -v
```

An executable should appear in `build`.

Yowza!

