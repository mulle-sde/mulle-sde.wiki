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

In case above fix is not enough, consider that your build is running in a virtual environment.
Environment variables are shielded. So you need to use the `-D` option to set an environment variable like `CC`.

``` bash
mulle-sde -DCC=gcc craft
```

To make it permanent use:

``` bash
mulle-sde environment set CC gcc
```


