Again we use the canonical [zlib](https://github.com/madler/zlib) example. zlib is an OS supplied library on [darwin](https://en.wikipedia.org/wiki/Darwin_(operating_system)) but will be downloaded and compiled on other platforms. So in **mulle-sde** terms its both a *dependency* and a *library*.

First up, mulle-sde needs two different names for the *dependency* and the *library*.

## Library

Add the library as `z`. This is convenient, because the actually searched library will be `libz.a` on **darwin**, we don't need to specify any aliases. Then we mark this library as only available on darwin.

``` sh
mulle-sde library add z
mulle-sde library mark -e z only-os-darwin 
mulle-sde library set z include zlib.h
```

See [Specify the dependency header](Specify-the-dependency-header) for an explanation of the additional necessary tweak of the header file.

## Dependency 

Add the dependency as `zlib` using the URL of the archive. Then remove darwin from the list of platforms:

``` sh
mulle-sde dependency add https://github.com/madler/zlib/archive/v1.2.11.tar.gz
mulle-sde dependency mark -e zlib no-os-darwin 
mulle-sde dependency set z include zlib.h
```
