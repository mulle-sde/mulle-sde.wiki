Your project is called "Foo" but you want to rename it to "Bar" or you forked off a project and want to 
rename it.

## Conveniently

It's a little bit dangerous as a lot of search and replace is taking place. If you named your project 'if', you will end up with a lot of broken `if` statements in your code. (but you can suppress this with options)

```
mulle-sde project rename "Bar"
```


## Manually

### Change `PROJECT_NAME`, `PROJECT_IDENTIFIER`, `PROJECT_UPCASE_IDENTIFIER`, `PROJECT_DOWNCASE_IDENTIFIER`

The project name is defined by the environment variable `PROJECT_NAME`. There are also a few variables
derived from `PROJECT_NAME`. They are `PROJECT_IDENTIFIER`, `PROJECT_UPCASE_IDENTIFIER`, `PROJECT_DOWNCASE_IDENTIFIER`.

Have a look at their current definition with `mulle-sde environment list`.

They should appear there as

```
...
project
...

PROJECT_NAME='Foo'
PROJECT_IDENTIFIER="Foo"
PROJECT_DOWNCASE_IDENTIFIER="foo"
PROJECT_UPCASE_IDENTIFIER="FOO"

...
```

> The identifier replaces everything that is notin the characterset [A-Za-z0-9_] with an underscore

Change the name and the identifiers in the `project` scope with 

```
mulle-sde environment --scope project set PROJECT_NAME "Bar"
mulle-sde environment --scope project set PROJECT_IDENTIFIER "Bar"
mulle-sde environment --scope project set PROJECT_DOWNCASE_IDENTIFIER "bar"
mulle-sde environment --scope project set PROJECT_UPCASE_IDENTIFIER "BAR"
```

If you check again with `mulle-sde environment list`, you should see the changes. Get the changes into your shell with `mulle-env-reload` if you are in a mulle-sde subshell.

This is not enough though.

#### Update `CMakeLists.txt` for the new name

The next operation is somewhat dangerous, as it will clobber Makefiles.

> Backup your `CMakeLists.txt` `cmake/DependenciesAndLibraries.cmake ` `cmake/HeadersAndSources.cmake` 
> before doing this, preferably as a git commit, so you can easily diff the changes.

```
mulle-sde -f reinit --allow-project
```

> Or hand-edit `cmake/DependenciesAndLibraries.cmake ` `cmake/HeadersAndSources.cmake` 
> and run `mulle-sde -f upgrade`. Check that `share/cmake` files have been upgraded.


#### Run reflect to reflect file name changes back to generated files


```
mulle-sde reflect
```

Check the newly generated files like `_Bar-dependencies.h` and remove the old ones.


## Reset sourcetree UUIDs

This step is only required if you made a copy of your project and you are renaming it.

```
mulle-sourcetree -e reuuid
```
