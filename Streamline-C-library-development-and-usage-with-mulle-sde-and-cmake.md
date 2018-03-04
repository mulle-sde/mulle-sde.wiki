Assume that you are starting with a blank sheet and you are intending to use [MulleObjC](//github.com/mulle-objc/MulleObjC). This is what you usually would have to do w/o mulle-sde:

1. Download MulleObjC
2. Download all missing dependencies from top to bottom
3. Build dependencies from bottom to top.  
4. Now you can `#import <MulleObjC/MulleObjC.h>` in your source
5. Add -lMulleObjC statement for the linker
6. Add -l statements for all the dependencies

But this can be all done for you my mulle-sde and here is how:

```
mulle-sde dependency add 'https://github.com/mulle-objc/MulleObjC/archive/latest.tar.gz'
mulle-sde update
```

## Getting the header inclusion and the library link for free

The way mulle-sde fetches and builds dependencies for steps 1-3 has already been [covered](mulle-sde,-what-is-it-%3F) and won't be explained. So let's see how Steps 4 and 5 are done.

Since mulle-sourcetree has the information about the dependency, it is easy to generate the appropriate `#import` line. This is written into `src/_dependencies.h`, which in turn gets included by `src/dependencies.h`. This file `dependencies.h` is included by the source file. Changes to the sourcetree only affect `src/_dependencies.h`, so the source doesn't change. Coincidentally the project skeletons installed by [mulle-sde-c](//github.com/mulle-sde/mulle-sde-c) already include `src/dependencies.h`.

Linking is quite the same. Here the required cmake `find_library` is written to `cmake/_Dependencies.cmake`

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

There are two ways do this. The painstaking way is to either add the missing `find_library` call by hand or add them into the sourcetree. But there is a better way, since MulleObjC participates in the `CMakeDependenciesAndLibraries.cmake` inclusion scheme. 

## Getting all the header inclusions and the library links for free

`CMakeDependenciesAndLibraries.cmake` includes the aforementioned `cmake/_Dependencies.cmake`
