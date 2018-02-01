Extensions are installed during `init`. Therefore logically, they must reside outside of the project folder (and `dependencies`).

Each extension has **name** and a **vendor**. The vendor is there to be able to differentiate between multiple incarnations of the same runtime, like possibly for instance `mulle:objc` and `gnustep:objc`.

`mulle-sde` searches in the following places:

Directory 
---------------
`/usr/local/share/mulle-sde/extensions/<vendor>/`
`/usr/share/mulle-sde/extensions/<vendor>`

## Installing an extension

Use a package manager, such as `brew` or `apt` to install the extension. The package should ensure, that all prerequisites are installed. If you provide an extension for Fortran, make sure a Fortran compiler is installed. 
If you depend on another mulle-sde extension (like f.e. mulle:mulle-objc depends on mulle:mulle-c), make sure that this dependency is resolved by the package manager as well.
