Compile Windows native executables with a mixture of WSL (Linux) and Windows native development tools. 
We are mostly only using `bash` and small unix tools on the Linux side.

## Install Windows Development Environment

* get Visual Studio Community Edition [https://visualstudio.microsoft.com/de/vs/community/]()
* get Cmake (cmake.exe) add to PATH [https://cmake.org/download/]()
* get Ninja (ninja.exe) place it besides cmake.exe or anywhere else in PATH [https://github.com/rwols/CMakeBuilder/wiki/Ninja-for-Windows-Installation-Instructions]()

## Install WSL

[https://docs.microsoft.com/de-de/windows/wsl/install-win10]()

The WSL can be any kind of "Linux", but we assume ubuntu 18.04 here.

## Setup mulle-sde in WSL 

Install mulle-sde with the **install script** method [https://github.com/mulle-sde/mulle-sde-developer]().
Make sure the scripts are in PATH and you can access `mulle-sde` and `mulle-make`.

## Open WSL via Windows Development Environment

To marry both together start the Windows environment first. Look in Start Menu for "Visual Studio 2017" and inside for "Native x64 Console" or some such. Inside the console, now type `wsl.exe`. 

Now check that you can access `cl.exe`, `cmake.exe`, `ninja.exe` and `mulle-make`.

## Create a Hello World Windows Executable

Development can not be done on the WSL filesystem! Instead create a `src` folder in
`/mnt/d` or wherever you have a windows filesystem mounted.

``` bash
mkdir -p /mnt/d/src
cd /mnt/d/src
mulle-sde init -d hello-world -m c-developer executable
cd hello-world
mulle-make -v
```

An executable should appear in `build`.

Yowza!

## Tips

* disable bell in wsl [https://github.com/zeit/hyper/issues/1613]()
* get better terminal [https://cmder.net/](). Execute from "Native console" and then hit wsl.exe. But beware cmder has problems with some PATH values [https://github.com/cmderdev/cmder/issues/1678](). Workaround: reorder those to bottom of PATH
* get Sublime Text and put it in PATH. alias subl=subl.exe. Ensure that Sublime does not write CR/LF
* Fix problems with filemode in git: [https://www.scivision.dev/cygwin-git-and-file-permissions/](). Global didn't work for me so `git config core.filemode false` on a per repo basis is safer.
