Inside .mulle-env shell scripts are sourced. If you download a malicious project and mulle-env into it, you could compromise your computer.

The same problem exists with executing ./configure scripts and Makefiles and the like, which can all execute arbitrary stuff. Let's someone else fix it first there. :)