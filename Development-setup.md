I check all the projects out flat into one directory. In my case `${HOME}/srcS`. Then add all these directories to my `PATH` in my `.bash_profile` or `.bashrc`. Now the development versions take preference over any installed versions.

```
PATH="${HOME}/mulle-bashfunctions:$PATH"
PATH="${HOME}/mulle-craft:$PATH"
PATH="${HOME}/mulle-dispense:$PATH"
PATH="${HOME}/mulle-env:$PATH"
PATH="${HOME}/mulle-fetch:$PATH"
PATH="${HOME}/mulle-make:$PATH"
PATH="${HOME}/mulle-match:$PATH"
PATH="${HOME}/mulle-monitor:$PATH"
PATH="${HOME}/mulle-platform:$PATH"
PATH="${HOME}/mulle-project:$PATH"
PATH="${HOME}/mulle-sourcetree:$PATH"
PATH="${HOME}/mulle-sde:$PATH"
PATH="${HOME}/mulle-sde-developer:$PATH"
PATH="${HOME}/mulle-semver:$PATH"
PATH="${HOME}/mulle-template:$PATH"
PATH="${HOME}/mulle-test:$PATH"
export PATH
```

It's quite the same for developing the mulle-sde extensions. Here I set the `MULLE_SDE_EXTENSION_PATH` to give precedence to the development versions of some extensions:

```
export MULLE_SDE_EXTENSION_PATH="\
${HOME}/mulle-sde-developer/src:\
${HOME}/mulle-test/src:\
${HOME}/mulle-c/mulle-c-developer/src:\
${HOME}/mulle-concurrent/mulle-concurrent-developer/src:\
${HOME}/mulle-core/mulle-core-developer/src:\
${HOME}/mulle-objc/mulle-objc-developer/src:\
${HOME}/MulleFoundation/mulle-foundation-developer/src:\
${HOME}/MulleFoundation/foundation-developer/src"
export MULLE_SDE_EXTENSION_PATH
```

I also set the mulle-env plugin path up:

MULLE_ENV_PLUGIN_PATH="${HOME}/mulle-sde/src/mulle-env/plugins"
export MULLE_ENV_PLUGIN_PATH