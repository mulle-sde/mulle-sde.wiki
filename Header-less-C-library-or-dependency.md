> Addendum: Check the --headerless option of `mulle-sde add`

A header-less library or dependency does not supply public headers. That's unusual, but it can happen :)

For **mulle-sde** with **mulle-c-developer** this would be a problem, since **mulle-c-developer** autogenerates the file `src/_dependencies.h` with an `#include` statement for each dependency or library.

The library or dependency therefore needs the special *mark* `no-header` to suppress this.


```
mulle-sde dependency mark <url> no-header
```

or


```
mulle-sde library mark <url> no-header
```

