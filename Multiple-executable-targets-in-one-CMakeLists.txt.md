If you have two executables with a wildly diverging set of sources in one project, the best setup is to split this into three projects. Two executables and one library on which both depend.

Otherwise its possible to have multiple targets in a mulle-sde-developer CMakeLists.txt.

The end of the original `CMakeLists.txt` file set for an *executable* build will look like this:

```
...
### Executable
include( Executable)
include( InstallExecutable)
include( FinalOutput OPTIONAL)
# only for Executable
include( Motd OPTIONAL)
```

These includes can happen multiple times. You need to change the value for `EXECUTABLE_NAME` and
`EXECUTABLE_SOURCES` though:

```
### Executable #1
set( EXECUTABLE_NAME "EXE_1")
set( EXECUTABLE_SOURCES ${EXE_1_SOURCES})
include( Executable)
include( InstallExecutable)
include( FinalOutput OPTIONAL)
# only for Executable
include( Motd OPTIONAL)

### Executable #2
set( EXECUTABLE_NAME "EXE_2")
set( EXECUTABLE_SOURCES ${EXE_2_SOURCES})
include( Executable)
include( InstallExecutable)
include( FinalOutput OPTIONAL)
# only for Executable
```
To split the default contents of `SOURCES` you need to create either new patternfiles with the appropriate categories `exe-1-source` and `exe-2-source` or define them "manually" in `cmake/Source.cmake`.

