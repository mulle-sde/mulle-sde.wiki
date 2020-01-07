| Homepage |
|----------|
|[mulle-sde](//github.com/mulle-sde)|

## Advantages of mulle-sde

* You are not tied to a closed source vendor IDE.
* A signed vendor IDE executable won't run in a couple of years. mulle-sde will run as long as the bash lives, which is foreseeable forever.
* You are not tied to your vendor platform. mulle-sde runs everywhere the bash runs.
* Your projects will build without mulle-sde installed (as long as the build-system e.g. `cmake` is present).
* Switching build-systems *can* be as easy as installing a new extension and reconfiguring.
* Third party dependencies are automatically downloaded and built for you.
* Isolation from other projects by a custom environment. 
* Automatic recompilation and testing of your project, whenever a file-change is observed.
* Projects are upgradeable to newer *extension* versions at any time

### Advantages of mulle-sde with cmake

* Automatic generation of cmake files by mulle-sde. You don't have to touch cmake files.
* cmake can generate project files for your vendor IDE. You can keep on using Xcode or Visual Studio.

### Advantages of mulle-sde with cmake and C languages

* use the plug-and-play architecture of **mulle-sde-developer**, to add and remove dependencies transparently. No need to add `#include` statements or linker configurations manually. 
* allows your source files to become **motile**. Move sources between libraries and projects at will without a need to edit them

## Disadvantages of mulle-sde

* **mulle-sde** has little to no benefit for an existing project that has no dependencies and that you are loathe to reorganize to fit the mulle-sde workflow.
* **mulle-sde** could be a bit faster. But on MINGW mulle-sde is really slow, due to Windows bad forking speed.
* You need to learn something new and very different