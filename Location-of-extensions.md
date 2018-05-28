Extensions are installed during `init`. Therefore logically, they must reside outside of the project folder (and `dependencies`).

Each extension has **name** and a **vendor**. The vendor is there to be able to differentiate between multiple incarnations of the same runtime, like possibly for instance `mulle-objc/objc-developer` and `gnustep/objc-developer`.

`mulle-sde` searches in the following places:

OS               | Directory 
-----------------|--------------------------------------------
All except macos | `~/.config/mulle-sde/extensions/<vendor>/`
macos            | `~/Library/Preferences/mulle-sde/extensions/<vendor>/`
All              | `/usr/local/share/mulle-sde/extensions/<vendor>/`
All              | `/usr/share/mulle-sde/extensions/<vendor>`
