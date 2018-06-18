## Problems with cmake `-LIBRARY_NOT_FOUND` and 

If you use a library, like libexpat, it is important, that the name of the dependency or library as known to *mulle-sde* does not contain the `lib` prefix. Otherwise cmake will be searching for `liblibexpat` and will not find it.

Remedial action:

```
mulle-sde dependency add https://github.com/mulle-nat/libexpat/archive/RC_2.2.1.tar.gz
mulle-sde dependency list
mulle-sde dependency set libexpat address expat
```

### The header of the dependency is not found

The `_<name>-dependencies` file includes a <foo.h> or <foo/foo.h>, but it is not found.

Check that a header exists at all with `find dependency/include -name "foo.h" -print`

#### It is a headerless library

Remedial action:

```
mulle-sde dependency mark foo no-include # replace "dependency" with "library" if needed
mulle-sde update
```

#### The header should be <foo.h> but the #include is <foo/foo.h>

```
mulle-sde dependency foo set include foo.h  # replace "dependency" with "library" if needed
mulle-sde update
```

#### The header should be <foo/foo.h> but the #include is <foo.h>

```
mulle-sde library foo set include foo.h  # replace "library" with "dependency" if needed
mulle-sde update
```



