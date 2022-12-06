The original `CMakeLists.txt` is multi-use, so you can switch from an
"executable" project to a "library" project and vice versa. If you don't need
that functionality you can strip out the "Framework" and "Library" paths from
`CMakeLists.txt`. This will give you a leaner file like this:


``` cmake
cmake_minimum_required( VERSION 3.13)

project( my-project C)


set( MULLE_PROJECT_TYPE "Executable")

### mulle-sde environment

# add cmake module paths to search path
list( INSERT CMAKE_MODULE_PATH 0 "${PROJECT_SOURCE_DIR}/cmake/share")
list( INSERT CMAKE_MODULE_PATH 0 "${PROJECT_SOURCE_DIR}/cmake/reflect")
list( INSERT CMAKE_MODULE_PATH 0 "${PROJECT_SOURCE_DIR}/cmake")

include( Environment)

include( Files)

include( IDESupport OPTIONAL)

### Executable

include( Dependencies)
include( Executable)

# use EXECUTABLE_COMPILE_TARGET for compiler options
target_compile_definitions( "${EXECUTABLE_COMPILE_TARGET}" PUBLIC)
target_compile_options( "${EXECUTABLE_COMPILE_TARGET}" PUBLIC)
# use EXECUTABLE_LINK_TARGET for linker options
if( LINK_PHASE)
   target_link_options( "${EXECUTABLE_LINK_TARGET}" PUBLIC)
endif()

include( InstallExecutable)

# only for Executable
include( Motd OPTIONAL)

# If you only ever want to build this as an executable, you can throw
# everything else until endif() away


include( FinalOutput OPTIONAL)
```

## Adding compiler flags

Comiler flags can be managed with *mulle-sde definition set DEFINITION_CFLAGS*
more profitably in the long run, but for quick changes, you could edit your
`CMakeLists.txt` like so:

``` cmake
target_compile_options( "${EXECUTABLE_COMPILE_TARGET}" PUBLIC -O0)
```

Defitions like '-D=FOO' can be more conveniently set with

``` cmake
target_compile_definitions( "${EXECUTABLE_COMPILE_TARGET}" PUBLIC FOO)
```

## Adding linker flags

Linker flags can be managed with *mulle-sde definition set DEFINITION_LDFLAGS*
more profitably in the long run, but for quick changes, you could edit your
`CMakeLists.txt` like so:

``` cmake
if( LINK_PHASE)
   target_link_options( "${EXECUTABLE_LINK_TARGET}" PUBLIC -L /opt/whatever/lib)
endif()
```

## Linking to other libraries

For mulle-sde projects, it is preferable to use the *mulle-sde library*
command to manage libraries. It's preferable, because your can more easily
adapt to different platforms through generated header and linker statements.
But you can use `CMakeLists.txt` as well.

So modify your `CMakeList.txt` like so:

``` cmake
if( LINK_PHASE)
   target_link_options( "${EXECUTABLE_LINK_TARGET}" PUBLIC -L /opt/whatever/lib)
   target_link_libraries( "${EXECUTABLE_LINK_TARGET}" whatever)
endif()
```

## Adding sources and headers

If for some reason, running a "Reflect" on your project does not find your
source or header file, you can in a pinch add them like this:


``` cmake
include( Files)

set( SOURCES
   ${SOURCES}
   wherever/my-file.m
)

set( PUBLIC_HEADERS
   ${PUBLIC_HEADERS}
   wherever/my-file.h
)
```

