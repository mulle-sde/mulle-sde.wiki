If your dependency is called `zlib`, by default **mulle-sde** will expect the header to reside in the filesystem as `${DEPENDENCY_DIR}/include/zlib/zlib.h` and emit `#include <zlib/zlib.h>`. But `zlib.h` is actually a top-level header and the emitted code should be `#include <zlib.h>`.

This can be easily fixed with

```
mulle-sde dependency set zlib include zlib.h
```

> Libraries are assumed to be top level by default. If a `foo.h`, is actually included as `whatever/foo.h` 
> then likewise use: `mulle-sde library set that-library include whatever/foo.h

