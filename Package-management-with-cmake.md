You are starting your project with a blank sheet and you intend to use [MulleObjC](//github.com/mulle-objc/MulleObjC). This is what you would have to do without mulle-sde:

1. Download MulleObjC
2. Download all missing dependencies of MulleObjC and the dependencies of the dependencies...
3. Build dependencies from bottom to top.  
4. Now you can `#import <MulleObjC/MulleObjC.h>` in your source
5. Add -lMulleObjC statement for the linker
6. Add -l statements for all the dependencies
7. Add platform specific -l statements (e.g. -lpthread on linux, but not on darwin)

But this can be all done for you by **mulle-sde** and here is how:

```
mulle-sde dependency add 'https://github.com/mulle-objc/MulleObjC/archive/latest.tar.gz'
mulle-sde update
```

## Getting the header inclusion and the library link for free

The way **mulle-sde** fetches and builds dependencies for steps 1-3 has already been [covered](mulle-sde,-what-is-it-%3F) and won't be explained. So let's see how Steps 4 and 5 are done.

### Header

Since **mulle-sde** has the information about the dependency, it is easy to generate the appropriate `#import <MulleObjC/MulleObjC.h>` line, if conventions are followed. This line is written into `_dependencies.h` when you use mulle-sde with the **mulle-sde-c** extension. This header in turn gets included by `dependencies.h`. `dependencies.h` then is included by the source files. 

Since changes to the sourcetree only affect `_dependencies.h`, your sources don't change, when dependencies appear and disappear. 

> Coincidentally the project skeletons installed by [mulle-sde-developer](//github.com/mulle-sde/mulle-sde-developer) 
> already `#include "dependencies.h"`. So if you adhere to that scheme, it is for free. 

### Library

Linking is quite the same. Here the required cmake `find_library` is written to `_Dependencies.cmake`, when you use mulle-sde with the **mulle-sde-developer** extension:

```
if( NOT MULLE_OBJC_LIBRARY)
   find_library( MULLE_OBJC_LIBRARY NAMES MulleObjC)
   set( DEPENDENCY_LIBRARIES
      ${MULLE_OBJC_LIBRARY}
      ${DEPENDENCY_LIBRARIES}
   )
endif()
```

So the headers inclusion of `<MulleObjC/MulleObjC.h>` works and if the dependent headers are all in the include searchpath as well, we are done with this part. Linking with `-lMulleObjC` works, but we still need to link against the dependencies."

There are two ways do this. The painstaking way is to either add the missing `find_library` calls by hand or add them into the sourcetree. But there is a more convenient way, since MulleObjC participates in the `DependenciesAndLibraries.cmake` inclusion scheme. 

## Getting all the header inclusions and the library links for free

`DependenciesAndLibraries.cmake` includes the aforementioned `_Dependencies.cmake` file. Now if a library publishes both files (they are stored along with the C headers in `include`). The including files can inherit the necessary `find_library` calls for the dependents.

#### Example:

MulleObjC depends on mulle-objc-runtime which in turn depends on pthreads.

What we need for linking are the following three calls:

```
find_library( MULLE_OBJC_LIBRARY MulleObjC)
find_library( MULLE_OBJC_RUNTIME_LIBRARY mulle-objc-runtime)
find_library( PTHREAD_LIBRARY pthread)
```

MulleObjC publishes its direct descendant and includes the `DependenciesAndLibraries.cmake` of them:

`include/MulleObjC/DependenciesAndLibraries.cmake`:

```
find_library( MULLE_OBJC_RUNTIME_LIBRARY mulle-objc-runtime)
include( ${MULLE_OBJC_RUNTIME_LIBRARY}/../include/mulle-objc-runtime/DependenciesAndLibraries.cmake)
```

And mulle-objc does the same 
`include/mulle-objc-runtime/DependenciesAndLibraries.cmake`:

```
find_library( PTHREADS_LIBRARY pthreads)
```

Now everything is in place to build.

## Advantages

* Your C code in terms of `#include` statements has been freed off it's dependencies and is more reusable.
* You don't need to hunt down the dependencies of your dependencies. It's basically a developer package management

## Now wait a second!

I re-read the [steps 1-3](mulle-sde,-what-is-it-%3F) pamphlet, and I see how mulle-sde will download MulleObjC. But how does it know to download the dependencies of MulleObjC ?

The dependencies of MulleObjC are luckily also **mulle-sde** projects. They have their own sourcetree, which mulle-sde will use to download and build all necessary sub-projects in the correct order.