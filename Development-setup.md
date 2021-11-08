Check out all the projects:

* [mulle-bashfunctions](//github.com/mulle-nat/mulle-bashfunctions)
* Everything in [mulle-sde](//github.com/mulle-sde)
* Everything in [mulle-c](//github.com/mulle-c) 
* Everything in [mulle-concurrent](//github.com/mulle-concurrent)
* Everything in [mulle-core](//github.com/mulle-core)
* Everything in [mulle-objc](//github.com/mulle-objc)
* Everything in [MulleFoundation](//github.com/MulleFoundation)
* Everything in [MulleWeb](//github.com/MulleWeb)

There is a script [mulle-objc-clone-all](//gist.github.com/mulle-nat/4859038254afbd24b03fb99959ce520d) which can do this for you.

In this case everything has been cloned to `${HOME}`. You'll have to correct the paths for the actual locations
on your filesystem.

Then add all these directories to `PATH` in `.bash_profile` or `.bashrc`. Now the development versions can take preference over any installed versions.

```sh
PATH="${HOME}/mulle-bashfunctions:$PATH"
PATH="${HOME}/mulle-craft:$PATH"
PATH="${HOME}/mulle-dispense:$PATH"
PATH="${HOME}/mulle-domain:$PATH"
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

It's quite the same for developing the mulle-sde extensions. Set the `MULLE_SDE_EXTENSION_PATH` to give precedence to the development versions of some extensions:

```sh
MULLE_SDE_EXTENSION_PATH="\
${HOME}/mulle-bashfumction/src:\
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

Also set the mulle-env plugin path up:

```sh
MULLE_ENV_PLUGIN_PATH="${HOME}/mulle-sde/src/mulle-env/plugins"
export MULLE_ENV_PLUGIN_PATH
```

Finally, to use your downloaded repositories in preference to the remote versions see [Add a post-init hook](//github.com/mulle-sde/mulle-sde/wiki/Add-a-post-init-hook). Execute this script in the mulle-sde project you are going to build.
