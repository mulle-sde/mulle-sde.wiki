I check all the projects out flat into one directory. In my case `/home/nat/srcS`. Then add all these directories to my `PATH` in my `.bash_profile` or `.bashrc`. Now the development versions take preference over any installed versions.

```
PATH="/home/nat/srcS/mulle-bashfunctions:$PATH"
PATH="/home/nat/srcS/mulle-env:$PATH"
PATH="/home/nat/srcS/mulle-dispense:$PATH"
PATH="/home/nat/srcS/mulle-craft:$PATH"
PATH="/home/nat/srcS/mulle-fetch:$PATH"
PATH="/home/nat/srcS/mulle-make:$PATH"
PATH="/home/nat/srcS/mulle-monitor:$PATH"
PATH="/home/nat/srcS/mulle-project:$PATH"
PATH="/home/nat/srcS/mulle-sourcetree:$PATH"
PATH="/home/nat/srcS/mulle-sde:$PATH"
PATH="/home/nat/srcS/mulle-sde-c:$PATH"
PATH="/home/nat/srcS/mulle-sde-cmake:$PATH"
PATH="/home/nat/srcS/mulle-sde-cmake-c:$PATH"
PATH="/home/nat/srcS/mulle-c-developer:$PATH"
export PATH
```

It's quite the same for developing the mulle-sde extensions. Here I set the `MULLE_SDE_EXTENSION_PATH` to give precedence to the development versions:

```
export MULLE_SDE_EXTENSION_PATH="\
/home/nat/srcS/mulle-sde/src/extensions:\
/home/nat/srcS/mulle-sde-c/src/extensions:\
/home/nat/srcS/mulle-sde-cmake/src/extensions:\
/home/nat/srcS/mulle-sde-cmake-c/src/extensions:\
/home/nat/srcS/mulle-c-developer/src/extensions:\
"
```
