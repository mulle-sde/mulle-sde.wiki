### Advantages of the mulle-sde

* you are not tied to a vendor IDE
* your signed vendor IDE executable, won't run in a couple of years
* you are not tied to a platform
* mulle-sde will run as long as the bash lives, which is foreseeable forever
* projects compile without mulle-sde installed (as long as the buildsystem still exists)
* switching buildsystems *can* be as easy as installing a new extension and recompiling
* third party dependencies are automatically downloaded and built

### Advantages of mulle-sde with cmake

* automatic generation of cmake files by mulle-sde. You don't have to touch cmake files ever.
* cmake can generate project files for your vendor IDE. You can keep on using Xcode or Visual Studio.

### Advantages of mulle-sde with cmake and C languages

* use the plug-and-play architecture of **mulle-sde-cmake** and **mulle-c-developer**, to add and remove dependencies transparently. No need to add `#include` statements or linker configurations manually. 
