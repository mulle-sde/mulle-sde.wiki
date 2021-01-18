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
* `mulle-sde add src/filename.c` to add templated source files
* `mulle-sde list` to show files covered by reflection
* `mulle-sde reflect` to pick up filesystem changes (renames, moves, deletes)


