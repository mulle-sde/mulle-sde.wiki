## Location

Extensions reside outside of the project folder.

Each extension has **name** and a **vendor**. The vendor is there to be able to differentiate between multiple incarnations of the same runtime, like possibly for instance `mulle-objc/objc-developer` and `gnustep/objc-developer`.

`mulle-sde` searches in the following places:

OS               | Directory
-----------------|--------------------------------------------
All except macos | `~/.config/mulle-sde/extensions/<vendor>/`
macos            | `~/Library/Preferences/mulle-sde/extensions/<vendor>/`
All              | `/usr/local/share/mulle-sde/extensions/<vendor>/`
All              | `/usr/share/mulle-sde/extensions/<vendor>`


## Distribution

Use a package manager, such as `brew` or `apt` to install the extension. The package should ensure, that all prerequisites are installed. If you provide an extension for Fortran, make sure a Fortran compiler is installed.
If you depend on another mulle-sde extension (like f.e. `mulle/mulle-objc` depends on `mulle/mulle-c`), make sure that this dependency is resolved by the package manager as well.