If your dependency is called `zlib`, by default mulle-sde (or mulle-sde-developer for that matter) will expect the header to be included as `#include <zlib/zlib.h>` respectively residing in the filesyste as `${DEPENDENCY_DIR}/include/zlib/zlib.h`. But `zlib.h` is actually a top-level header and is `#include <zlib.h>`.

This can be easily fixed with

```
mulle-sde dependency set zlib include zlib.h
```

> Libraries are assumed to be top level by default. If a `foo.h`, is actually included as `whatever/foo.h` 
> then likewise use: `mulle-sde library set that-library include whatever/foo.h

