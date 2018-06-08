
## Remove downloaded dependency projects

You want to provide the dependencies yourself, so get rid of possibly downloaded projects:

```
mulle-sde clean fetched
```

At this point you can still execute `mulle-sde` commands, but the dependencies will be fetched again. So nothing would be gained.

## Rescue project build definitions

There may be build settings, that you would need to incorporate back into your make system. This will often be non-existant:

```
mulle-sde definition list
ls -lR .mulle-make*
```


## Remove "meta" information directories.

After this, you will not be able to run mulle-sde commands anymore. You would have to `mulle-sde init` again.

```
find .  \( -name ".mulle-env" -o -name ".mulle-sde" -o -name ".mulle-sourcetree" \) -type d -exec rm -rf {} \;
find .  \( -name ".mulle-make*" \) -depth 1 -type d -exec rm -rf {} \;rm -rf .mulle-make*
```
Your project will still compile now though, if the dependencies are available elsewhere and the information in .mulle-make is moved into the Makefiles. (

## Remove "ephemeral" directories

* `build` is conventionally used to hold build products, you may have configured to reside elsewhere with `BUILD_DIR` though
* `stash` is conventionally used to hold shared dependencies (which are usually the majority). You can remove this folder.
