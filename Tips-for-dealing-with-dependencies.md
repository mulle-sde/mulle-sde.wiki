## Problems with cmake `-LIBRARY_NOT_FOUND` and 

If you use a library, like libexpat, it is important, that the name of the dependency or library as known to *mulle-sde* does not contain the `lib` prefix. Otherwise cmake will be searching for `liblibexpat` and will not find it.

Remedial action:

```
mulle-sde dependency add https://github.com/mulle-nat/libexpat/archive/RC_2.2.1.tar.gz
mulle-sde dependency list
mulle-sde dependency set libexpat address expat
```

## The header of the dependency is not found
