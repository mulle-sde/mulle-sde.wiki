
## Remove downloaded dependencies
You want to provide the dependencies yourself, so get rid of possibly downloaded projects:

```
mulle-sde clean tidy
```

At this point you can still execute `mulle-sde` commands, but the dependencies would just be fetched again.

## Rescue project build definitions

There may be build settings, that you would need to incorporate back into your make system. 

```
mulle-sde definition list
tree .mulle/etc/craft # look for other platforms
```

> Huge design wart: This is mostly for CC=mulle-clang.

## Remove information directories.

```
find .  \( -name ".mulle" \) -type d -exec rm -rf {} \;
find .  \( -name "craftinfo" \) -depth 1 -type d -exec rm -rf {} \;
```
Now you will not be able to run mulle-sde commands anymore. You would have to `mulle-sde init` again.
Your project will still compile though, if the dependencies are available from elsewhere and the information in mulle-make definition files has been moved into the Makefiles. 

## Remove transient directories

* `kitchen` is conventionally used to hold build product. You may have configured it to reside elsewhere though with `KITCHEN_DIR` or `BUILD_DIR`.
* `stash` is conventionally used to hold shared dependencies (which are usually the majority). You can remove this folder. You may have configured it to reside elsewhere with `MULLE_SOURCETREE_SHARE_DIR` though.
