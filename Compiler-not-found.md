# Symptoms

You get a lot of errors like 

```
CMake Error at CMakeLists.txt:3 (project):
-- Configuring incomplete, errors occurred!
```

and when you look in the log you see

```
-- The C compiler identification is unknown
CMake Error at CMakeLists.txt:3 (project):
  The CMAKE_C_COMPILER:

    gcc

  is not a full path and was not found in the PATH.
```

Or some other compiler that you want.

## Fix

### Fix the virtual environment

You might be using a restrictive environment, and the compiler is not part of it. Add it:

``` bash
mulle-sde tool --global add --optional gcc
```

You may need to do this again for other development tools, like the linker, librarian etc.

### Tell cmake about the compiler

Your build is often shielded from the environment, so you need to use the `-D` option to set the
`CC` environment variable:

``` bash
mulle-sde -DCC=gcc craft
```


