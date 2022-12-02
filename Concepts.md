## Patternfile

Patternfiles are used during `reflect` to determine the source files that
should be built and header that that should be installed.

* [Patternfile](//github.com/mulle-sde/mulle-match/wiki/Patternfile)
* [Pattern](//github.com/mulle-sde/mulle-match/wiki/Pattern)


### Tips

* [Folder search order of ignore.d and match.d](//github.com/mulle-sde/mulle-match/wiki/Folder-search-order-of-ignore.d-and-match.d)
* [Patternfile naming scheme](//github.com/mulle-sde/mulle-match/wiki/Patternfile---naming-scheme)

## Task

Tasks are run during reflection.
Tasks are setup by an [Extension](#Extension) for you. You rarely interact
with them directly


* [Task](Task)


## Callback

Callbacks are used during reflection to select the [Tasks](#Task) to run.
Callbacks are setup by an [Extension](#Extension) for you. You rarely interact
with them directly. 

* [Callback](Callback)

The callbacks executed during a `mulle-sde reflect` are stored in `MULLE_SDE_REFLECT_CALLBACKS`.


## Extension

An extension is a collection of files and scripts that is used to provide
some functionality to your mulle-sde project.

* [Anatomy of an extension](Anatomy-of-an-extension)

### Tips

* [Add an init script](Add-an-init-script)
* [Creating an extension](Creating-an-extension)
* [Extension types](Extension-types)
* [Placement-and-sharing-of-an-extension](Placement-and-sharing-of-an-extension)


## Subproject

A subproject is a mulle-sde project, contained in another mulle-sde projezt,
but... it's not a dependency. Complicated and not recommended.

* [Thoughts on subproject](Subproject)


