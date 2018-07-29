Here is a real life example. The project [farmhash-c](https://github.com/mulle-c/farmhash-c) just contains a header and a source file. Creating a library for this seems excessive.

#### Embed into `src` directory

* Use the `--address` option to place the dependency into the `src` source folder, so that the sources will be picked up by `mulle-sde update`.
* Use the `--embedded` option, so that this dependency will not be part of the **buildorder** for mulle-craft.

```
mulle-sde dependency add --address src/farmhash --embedded https://github.com/mulle-c/farmhash-c/archive/mulle-c.tar.gz
mulle-sde fetch
```

#### Check that files are found and run update

```
mulle-sde find
mulle-sde update
```

> Memo: You don't really need to do `fetch`, `find`, `update`. `craft` will do it all for you.


#### Include header files in your project

As the sources are part of you project include headers with `""` (not `<>`)

```
#include "farmhash.h"
```
 

