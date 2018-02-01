There are several extension types:

Type      | Description
----------|---------------------------------------------------------------
buildtool | The buildtool with which to build the project
common    | The basic extension used to create a README.md and such things. This is run first.
extra     | Any other extension, of which multiple can be had.
runtime   | The combination of language and expected libraries


#### buildtool

A buildtool extension interfaces mulle-sde with a tool such as `cmake`, `meson` or maybe even just `make`.

#### common

A common extension places things like README.md and LICENSE files and stuff that is generally not dependent on the language or buildtool into the project folder. It is sort of like an "extra", but it is run first.

#### extra

Extra extensions are special, as multiple extensions can be specified. An extra might be to setup a git repository for the project. Or enable mulle-project on it.

#### runtime

A runtime extension, provides template files for the library and language combination. It also provides files to categorize files into headers and sources.


 