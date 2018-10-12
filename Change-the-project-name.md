Your project is called "foo" but you want to rename it to "bar" or you forked off a project and want to 
rename it.

## Change `PROJECT_NAME`

The project name is defined by the environment variable `PROJECT_NAME`.
Have a look at it's current definition with `mulle-sde environment list`.

It should appear there as

```
...
project
...
PROJECT_NAME='foo'
...
```

Change the name in the `project` scope with `mulle-sde environment --scope project set PROJECT_NAME "bar"`.
If you check again with `mulle-sde environment list`, you should see the change. Get the change into your shell with `mulle-env-reload` if you are in a mulle-sde subshell.

This is not enough though.

## Update `CMakeLists.txt` for the new name

The next operation is somewhat dangerous, as it will clobber Makefiles.

> Backup your `CMakeLists.txt` `cmake/DependenciesAndLibraries.cmake ` `cmake/HeadersAndSources.cmake` 
> before doing this, preferably as a git commit, so you can easily diff the changes.

```
mulle-sde -f reinit --allow-project
```

> Or hand-edit `cmake/DependenciesAndLibraries.cmake ` `cmake/HeadersAndSources.cmake` 
> and run `mulle-sde -f upgrade`. Check that `share/cmake` files have been upgraded.


## Run update to reflect name change back to generated files


```
mulle-sde update
```

Check the newly generated files like `_bar-dependencies.h` and remove the old ones.


## Reset sourcetree UUIDs

This step is only required if you made a copy of your project and you are renaming it.

```
mulle-sourcetree -e reuuid
```
