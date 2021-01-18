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


## Why not just use docker ?

* Docker runs on linux with linux containers
* Docker runs on macos with linux containers
* Docker does not run on macos with macos containers *beep beep: problem detected*
* Docker does not run everywhere

The **bash shell** pretty much does though.


#### Problems: 

* It's hard to integrate with an existing IDE. The IDE runs outside of the docker
or maybe even in its own docker ?
* It's hard to cross-develop for non-linux targets, say macos, as you'd need to `brew install` os x packages on linux (else where's the point of the docker ?)
* I have my own ample set of libraries, which are usually in-flux and not yet in apt packages. I need to manage them therefore outside of docker. But how ? Using **mulle-sde** maybe ?
* Must tweak containers to get good compile speed


### What is the lifetime docker ?

* Docker is from 2013, how long will it last until something better comes along ?
* The **bash shell** is from 1987 and I would expect to see a compatible shell
to exist until the lifetime of myself.
