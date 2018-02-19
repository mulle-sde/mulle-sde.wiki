A headerless library does not supply public headers. That's unusual, but it can happen :)
For **mulle-sde** with **mulle-c-developer** this would be a problem, since it autogenerates the file `src/_dependencies.h` with an `#include` statement for all dependencies.

The dependency therefore needs the special *mark* `no-c-header` to suppress this.
