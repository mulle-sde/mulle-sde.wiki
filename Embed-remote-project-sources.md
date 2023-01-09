Here is a real life example. The project [farmhash-c](https://github.com/mulle-c/farmhash-c) just contains two headers and two source files. Creating a library for this seems excessive.

### Embed into `src` directory

* Use the `--address` option to place the dependency into the `src` source folder, so that the sources will be picked up by `mulle-sde reflect`.
* Use the `--embedded` option, so that this isn't a "true" dependency that will be part of the *buildorder* for mulle-craft.

``` sh
mulle-sde dependency add --address src/farmhash \
                         --embedded \
                         https://github.com/mulle-c/farmhash-c/archive/mulle-c.tar.gz
mulle-sde fetch
```

### Check that files are found and run update

``` sh
mulle-sde find
mulle-sde reflect
```

### Handle uninteresting files

In this case `farmhash` provides `farmhash-test.c` which should not be part of the project. There are two options:

* ignore file
* keep track of it, but keep it out of compiled sources

##### Ignore file

Ignore a specific file with the *ignore* command. You can also use wildcards here, if you want. 

``` sh
mulle-sde ignore 'src/farmtest/farmhash-test.c'
```

This command will add the specific file to the ignore *patternfile* `00-user--none`. You can check its contents
with:

``` sh
mulle-sde patternfiles -i cat 00-user--none
```

##### Capture file

Or capture the file with a new *patternfile*, so that it is not caught. Here we use a wildcard, because it could come in handy later on:

```  sh
echo "*-test.c" | mulle-sde patternfile -i add -p 50 source -c test-sources -
```


### Include header files in your project

As the sources are part of you project, include headers with `""` (not `<>`)

``` c
#include "farmhash.h"
```

### Make farmhash header files private

You may not want to export the farmhash headers as public, so lets make them private. The next command will open *vi* or whatever `EDITOR` is configured. Add `src/farmhash/*.h` to the list of patterns.

``` sh
mulle-sde patternfile edit 80-source--private-headers
mulle-sde find
mulle-sde reflect
```

## Alternative

### Place farmhash outside of src

If you don't want it plunked into `src` but like to keep it separate in its own folder, then you have to widen the path of `MULLE_MATCH_FIND_LOCATIONS` and add 'farmhash' to it.

``` sh
mulle-sde dependency add --embedded https://github.com/mulle-c/farmhash-c/archive/mulle-c.tar.gz
mulle-sde environment --global set MULLE_MATCH_FIND_LOCATIONS '${MULLE_MATCH_FIND_LOCATIONS}:farmhash'
mulle-sde environment list --output-eval
```



