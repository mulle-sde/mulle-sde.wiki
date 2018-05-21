I check all the projects out flat into one directory. In my case `${HOME}/srcS`. Then add all these directories to my `PATH` in my `.bash_profile` or `.bashrc`. Now the development versions take preference over any installed versions.

```
PATH="${HOME}/srcS/mulle-bashfunctions:$PATH"
PATH="${HOME}/srcS/mulle-dispense:$PATH"
PATH="${HOME}/srcS/mulle-craft:$PATH"
PATH="${HOME}/srcS/mulle-env:$PATH"
PATH="${HOME}/srcS/mulle-fetch:$PATH"
PATH="${HOME}/srcS/mulle-make:$PATH"
PATH="${HOME}/srcS/mulle-match:$PATH"
PATH="${HOME}/srcS/mulle-monitor:$PATH"
PATH="${HOME}/srcS/mulle-project:$PATH"
PATH="${HOME}/srcS/mulle-sourcetree:$PATH"
PATH="${HOME}/srcS/mulle-sde:$PATH"
export PATH
```

It's quite the same for developing the mulle-sde extensions. Here I set the `MULLE_SDE_EXTENSION_PATH` to give precedence to the development versions of some extensions:

```
export MULLE_SDE_EXTENSION_PATH="\
${HOME}/srcS/mulle-sde-c/src:\
${HOME}/srcS/mulle-sde-cmake/src:\
${HOME}/srcS/mulle-sde-c-cmake/src:\
"
```
