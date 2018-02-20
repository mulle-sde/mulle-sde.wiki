| Homepage |
|----------|
|[mulle-sde](//github.com/mulle-sde)|

### Advantages of the mulle-sde

* You are not tied to a closed source vendor IDE.
* A signed vendor IDE executable won't run in a couple of years. mulle-sde will run as long as the bash lives, which is foreseeable forever.
* You are not tied to your vendor platform. mulle-sde runs everywhere the bash runs.
* Your projects will build without mulle-sde installed (as long as the buildsystem still exists).
* Switching buildsystems *can* be as easy as installing a new extension and reconfiguring.
* Third party dependencies are automatically downloaded and built for you.
* Isolation from other projects by a custom environment. 
* Automatic recompilation and testing of your project, whenever a file changed is observed.

### Advantages of mulle-sde with cmake

* Automatic generation of cmake files by mulle-sde. You don't have to touch cmake files ever.
* cmake can generate project files for your vendor IDE. You can keep on using Xcode or Visual Studio.

### Advantages of mulle-sde with cmake and C languages

* use the plug-and-play architecture of **mulle-sde-cmake** and **mulle-c-developer**, to add and remove dependencies transparently. No need to add `#include` statements or linker configurations manually. 

