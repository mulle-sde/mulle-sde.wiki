First set the paths where you cloned the projects. I usually clone mulle-bashfunctions into a different placen
than the rest:

```
SRC_M=/Users/foo/repos/mulle-nat
SRC_S=/Users/foo/repos/mulle-sde
```

Now expand PATH of your bash or zsh to get the commands

```
PATH="${SRC_M}/mulle-bashfunctions:$PATH"

PATH="${SRC_S}/mulle-craft:$PATH"
PATH="${SRC_S}/mulle-dispense:$PATH"
PATH="${SRC_S}/mulle-domain:$PATH"
PATH="${SRC_S}/mulle-env:$PATH"
PATH="${SRC_S}/mulle-fetch:$PATH"
PATH="${SRC_S}/mulle-make:$PATH"
PATH="${SRC_S}/mulle-match:$PATH"
PATH="${SRC_S}/mulle-monitor:$PATH"
PATH="${SRC_S}/mulle-platform:$PATH"
PATH="${SRC_S}/mulle-project:$PATH"
PATH="${SRC_S}/mulle-sourcetree:$PATH"
PATH="${SRC_S}/mulle-sde:$PATH"
PATH="${SRC_S}/mulle-sde-developer:$PATH"
PATH="${SRC_S}/mulle-semver:$PATH"
PATH="${SRC_S}/mulle-template:$PATH"
PATH="${SRC_S}/mulle-test:$PATH"
```

Finally we need to make some extensions known for mulle-env and mulle-sde

```
MULLE_SDE_EXTENSION_PATH="\
${SRC_M}/mulle-bashfunctions/src:\
${SRC_S}/mulle-sde/src:\
${SRC_S}/mulle-project/src:\
${SRC_S}/mulle-sde-developer/src:\
${SRC_S}/mulle-test/src"
export MULLE_SDE_EXTENSION_PATH
```

and

```
MULLE_ENV_PLUGIN_PATH="${SRC_S}/mulle-sde/src/mulle-env/plugins"
export MULLE_ENV_PLUGIN_PATH
```

This should be all to get bare mulle-sde going.

