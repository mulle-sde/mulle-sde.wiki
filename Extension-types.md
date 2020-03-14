There are two classes of extension, each class has one ore more types. One class are the upgradable extensions and the other class are the oneshot extensions. 

### Upgradable

Type      | Required | Description
----------|----------|----------------------------------------------------
buildtool | YES      | The buildtool with which to build the project
extra     | NO       | Any other extension, of which multiple can be specified.
runtime   | YES      | The combination of language and expected libraries
meta      | NO       | Combines a buildtool with a runtime extension and optionally adds several extra extensions

### Oneshot

Type      | Required | Description
----------|----------|----------------------------------------------------
oneshot   | NO       | Use this for creating source files or other project files

### Types

#### buildtool

A buildtool extension interfaces mulle-sde with a tool such as `cmake`, `meson` or maybe even just `make`. You can inherit from other builtool extensions, but each project can only have one "buildtool" type extension installed.  You specify the buildtool extension during init only, and typically a meta extension will do this for you

> **Example** 
> [mulle-sde/c-cmake](//github.com/mulle-sde/mulle-sde-developer/tree/release/src/mulle-sde/c-cmake)

#### extra

Extra extensions are special, as multiple extensions of type "extra" can be specified. An extra extension might be used to setup a git repository for the project for example. Extra extensions can be added after init.

> **Example** 
> [mulle-sde/vscode](//github.com/mulle-sde/mulle-sde-developer/tree/release/src/mulle-sde/vscode)

#### meta

A meta extension exists to save typework and combines several extensions under one name. You specify the meta extension during init only.

> **Example** 
> [mulle-sde/c-developer](//github.com/mulle-sde/mulle-sde-developer/tree/release/src/mulle-sde/c-developer)

#### runtime

A runtime extension, provides template files for the library and language combination. It also provides files to categorize files into headers and sources. Also it will widen the mulle-sde environment for the required tools like compilers and linkers. Each project can only have one "runtime" type extension installed.  You specify the runtime extension during init only, and typically a meta extension will do this for you.

> **Example** 
> [mulle-sde/c](//github.com/mulle-sde/mulle-sde-developer/tree/release/src/mulle-sde/c)

#### oneshot

A oneshot extension typically installs a templated file in the project filesystem. It could be a C source file or header for example. Oneshot extensions can be added after init and repeatedly.

> **Example** 
> [mulle-sde/file.c](//github.com/mulle-sde/mulle-sde-developer/tree/release/src/mulle-sde/file.c)

 