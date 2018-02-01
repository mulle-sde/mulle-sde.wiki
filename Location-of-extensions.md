Extensions are installed during `init`. Therefore logically, they must reside outside of the project folder (and `dependencies`).

Each extension has **name** and a **vendor**. The vendor is there to be able to differentiate between multiple incarnations of the same runtime, like possibly for instance `mulle:objc` and `gnustep:objc`.

`mulle-sde` searches in the following places:

Directory 
---------------
`/usr/local/share/mulle-sde/extensions/<vendor>/`
`/usr/share/mulle-sde/extensions/<vendor>`
