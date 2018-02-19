A header-only library is a collection of headers with no linkable library.

For **mulle-sde** with **mulle-sde-cmake** this would be a problem, since **mulle-sde-cmake** autogenerates the file `cmake/_CMakeDependencies.h` with a `find_library` statement for each dependency.

The dependency therefore needs the special *mark* `no-link` to suppress this.


```
mulle-sde dependency mark <url> no-link
```

> This is valid for all languages and extensions, that support the `no-link` mark.