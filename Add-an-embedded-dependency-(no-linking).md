Here is a real life example. The project [farmhash-c](https://github.com/mulle-c/farmhash-c) just contains a header and a source file. Creating a library for this seems excessive.

### Embed into `src` directory

* Use the `--address` option to place the dependency into the `src` source folder, so that the sources will be picked up by `mulle-sde update`.
* Use the `--embedded` option, so that this dependency will not be part of the *buildorder* for mulle-craft.

```
mulle-sde dependency add --address src/farmhash --embedded https://github.com/mulle-c/farmhash-c/archive/mulle-c.tar.gz
mulle-sde fetch
```

### Check that files are found and run update

```
mulle-sde find
mulle-sde update
```

### Handle uninteresting files 

In this case `farmhash` provides `farmhash-test.c` which should not be part of the library. There are two options: 

* ignore file
* create a new *patternfile* to keep track of it for creating a test target later on 

##### Ignore file

Ignore the specific file with an ignore *patternfile*:

```
echo "farmhash-test.c" | mulle-sde patternfile -i add -p 30 ignored -
```

##### Capture file

Or capture the file with a new *patternfile*, so that it is not caught. Here we use a wildcard, because it could come in handy later on:

```
echo "*-test.c" | mulle-sde patternfile -i add -p 50 source -c test-sources -
```


### Include header files in your project

As the sources are part of you project include headers with `""` (not `<>`)

```
#include "farmhash.h"
```
 

