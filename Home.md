# About

* [mulle-sde what is it ?](mulle-sde,-what-is-it-%3F)
* [What does the other stuff do ?](What-does-the-other-stuff-do-%3F)
* [Advantages of using mulle-sde](Advantages-of-using-mulle-sde)
* [Why not just use docker ?](Why-not-just-use-docker-%3F)


## Cheatsheet


### Dependencies only

Minimally these are the commands you need for building dependencies only:

* `mulle-sde init` to prepare an existing project (like `git init`).
* `mulle-sde dependency add <url>` to add dependencies (`remove`, `list`)
* `mulle-sde craft` to build everything
* `mulle-sde clean all` to remove all build products
* `mulle-sde clean tidy` to remove all build products and downloads
* `mulle-sde clean cache` to remove all centrally cached archives and git repos


### Project and dependencies

In addition to the above commands you need:

* `mulle-sde init executable` to initialize a new project
* `mulle-sde add src/filename.c` to add templated source files,
* `mulle-sde reflect` to pick up filesystem changes (renames, moves, deletes)


### What reflect does

`mulle-sde reflect` takes information from `config` and the project file
systems and updates the `reflect` folders:

![pix/reflect.png](pix/reflect.png)

###  What craft does

You can see how dependencies are fetched from the internet, deposited into
`stash`, built into `kitchen` and finally installed into `dependency`:

![pix/craft.png](pix/craft.png)


# Documentation


## mulle-sde

* [An introduction with commands](An-introduction-with-commands)


#### Tips

* [Add a post-init hook](Add-a-post-init-hook)
* [Change the project name](Change-the-project-name)
* [Remove mulle-sde from a project](Remove-mulle-sde-from-a-project)
* [Sublime Text build system](Sublime-Text-3-Build-system) and [Another Sublime Text 3 build system](Another-Sublime-Text-3-Build-system)
* [Various Tips and Tricks](Various-Tips-and-Tricks)


## mulle-sde-developer

* [Package management with cmake](Package-management-with-cmake)
* [Tips for private headers](Tips-for-private-headers)
* [include.h, import.h explanation and tweakage](include.h,-import.h-explaination-and-tweakage)
* [Update CMakeLists.txt (or some other project file) to a newer version](Update-CMakeLists.txt-(or-some-other-project-file)-to-a-newer-version)
* [Multiple executable targets in one CMakeLists.txt](Multiple-executable-targets-in-one-CMakeLists.txt)

# Concepts

## Patternfile

* [Patternfile](//github.com/mulle-sde/mulle-match/wiki/Patternfile)
* [Pattern](//github.com/mulle-sde/mulle-match/wiki/Pattern)


#### Tips

* [Folder search order of ignore.d and match.d](//github.com/mulle-sde/mulle-match/wiki/Folder-search-order-of-ignore.d-and-match.d)
* [Patternfile naming scheme](//github.com/mulle-sde/mulle-match/wiki/Patternfile---naming-scheme)

## Dependency

* [Header-less C library or dependency](Header-less-C-library-or-dependency)
* [Header-only library or dependency](Header-only-library-or--dependency)
* [Specify the dependency build flags](Specify-the-dependency-build-flags)
* [Embed remote project sources](Add-an-embedded-dependency-(no-linking))

#### Tips

* [Copy dependencies from another project](Copy-dependencies-from-another-project)
* [Mix dependency with library](Mix-dependency-with-library)
* [Specify the dependency or library header](Specify-the-dependency-or-library-header)
* [Use a script to build a dependency](Use-a-script-to-craft)

## Extension

* [Anatomy of an extension](Anatomy-of-an-extension)

#### Tips

* [Add an init script](Add-an-init-script)
* [Creating an extension](Creating-an-extension)
* [Extension types](Extension-types)
* [Placement-and-sharing-of-an-extension](Placement-and-sharing-of-an-extension)

## Subproject

* [Thoughts on subproject](Subproject)

## Task

* [Task](Task)

## Callback

* [Callback](Callback)


## Hacking

* [Development setup](Development-setup)
* [Distributing mulle-sde projects](Distributing-a-mulle-sde-project) (e.g. git)
* [Understanding the .mulle directory](The-.mulle-folder-explained)
* [Command verbs](Command-Verbs)


