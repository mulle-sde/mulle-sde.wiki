You are starting your project with a blank sheet and you intend to use the [mulle-objc-runtime](//github.com/mulle-objc/mulle-objc-runtime). This is what you would have to do without **mulle-sde**:

1. Download mulle-objc-runtime as a git repository or a source archive
2. Download all missing dependencies of mulle-objc-runtime and the dependencies of the dependencies...
3. Build dependencies from bottom to top.  
4. Now you can `#include <mulle-objc-runtime/mulle-objc-runtime.h>` in your source
5. Add a `-lmulle-objc-runtime` option for the linker command
6. Add `-l` options for all the dependencies
7. Add platform specific `-l` linker options (e.g. -lpthread on linux, but not on darwin)

But this can be all done for you by **mulle-sde** and here is how:

```
mulle-sde dependency add 'https://github.com/mulle-objc/mulle-objc-runtime/archive/latest.tar.gz'
mulle-sde craft
```

## Getting the header inclusion and the library link for free

The way **mulle-sde** fetches and builds dependencies for steps 1-3 has already been [covered](mulle-sde,-what-is-it-%3F) and won't be explained. So let's see how Steps 4 and 5 are done.

### Header

Since **mulle-sde** has the information about the dependency, it is easy to generate the appropriate `#include <mulle-objc-runtime/mulle-objc-runtime.h>` line, if conventions are followed. This line is written into `src/_<project>-include.h` when you use mulle-sde with the **mulle-sde-c** extension. This header in turn gets included by `src/include.h`. `include.h` then gets included by the source files. 

> See [include.h, import.h explained](include.h,-import.h-explained) for additional information about
> header inclusion.

Since changes to the dependencies only affect `_<project>-include.h`, your sources don't change, when dependencies appear and disappear. 

> Coincidentally the project skeletons installed by 
> [mulle-sde-developer](//github.com/mulle-sde/mulle-sde-developer) 
> already `#include "include.h"`. So if you adhere to that scheme, it is for free. 


### Library

Linking is quite the same. Here the required cmake `find_library` is written to `_Dependencies.cmake`, when you use mulle-sde with the **mulle-sde-developer** extension:

```
if( NOT MULLE_OBJC_RUNTIME_LIBRARY)
   find_library( MULLE_OBJC_RUNTIME_LIBRARY NAMES mulle-objc-runtime)
   set( DEPENDENCY_LIBRARIES
      ${MULLE_OBJC_RUNTIME_LIBRARY}
      ${DEPENDENCY_LIBRARIES}
   )
endif()
```

So the headers inclusion of `<mulle-objc-runtime/mulle-objc-runtime.h>` works and if the dependent headers are all in the include searchpath as well, we are done with this part. Linking with `-lmulle-objc-runtime` works, but we still need to link against the dependencies.

There are two ways do this. The painstaking way is to either add the missing `find_library` calls by hand or add them into the sourcetree. But there is a more convenient way, since **mulle-objc-runtime** participates in the `DependenciesAndLibraries.cmake` inclusion scheme. 

## Getting all the header inclusions and the library links for free

`DependenciesAndLibraries.cmake` includes the aforementioned `_Dependencies.cmake` file. Now if a library publishes both files (they are stored along with the C headers in `include`). The including files can inherit the necessary `find_library` calls for the dependents.

#### Example:

mulle-objc-runtime depends on mulle-thread which in turn depends on pthreads.

What we need for linking are the following three find_library calls:

```
find_library( MULLE_OBJC_RUNTIME_LIBRARY mulle-objc-runtime)
find_library( MULLE_THREAD_LIBRARY mulle-thread)
find_library( PTHREAD_LIBRARY pthread)
```

mulle-objc-runtime publishes its direct descendant and includes the `DependenciesAndLibraries.cmake` of them:

`include/mulle-objc-runtime/cmake/DependenciesAndLibraries.cmake`:

```
find_library( MULLE_THREAD_LIBRARY mulle-thread)
include( ${MULLE_OBJC_RUNTIME_LIBRARY}/../include/mulle-thread/cmake/DependenciesAndLibraries.cmake)
```

And mulle-thread does the same 
`include/mulle-thread/cmake/DependenciesAndLibraries.cmake`:

```
find_library( PTHREADS_LIBRARY pthreads)
```

Now everything is in place to build.

## Advantages

* Your C code in terms of `#include` statements has been freed off it's dependencies and is more reusable.
* You don't need to hunt down the dependencies of your dependencies. It's basically a developer package management

## Now wait a second!

I re-read the [steps 1-3](mulle-sde,-what-is-it-%3F) pamphlet, and I see how mulle-sde will download mulle-objc-runtime. But how does it know to download the dependencies of mulle-objc-runtime ?

The dependencies of MulleObjC are luckily also **mulle-sde** projects. They have their own sourcetree, which mulle-sde will use to download and build all necessary sub-projects in the correct order.