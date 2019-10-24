Symbolic links to source files are generally unproblematic. Obviously absolute paths are problematic, if a project is in use on multiple machines with a different filesystem structure.

Headerfiles have a problem in conjunction with cmake/ninja, as cmake `install` will install a symlink and not copy the header file. This will work locally for absolute symlink paths, but is likely to fail with relative symlinks. It is also not clear, how other build systems behave.

Therefore symbolic links should be avoided.