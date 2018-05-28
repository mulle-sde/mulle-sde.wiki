### Why not just use docker ?

* Docker runs on linux with linux containers
* Docker runs on macos with linux containers
* Docker does not run on macos with macos containers *beep beep: problem detected*
* Docker does not run everywhere

The **bash shell** pretty much does though.

### How I would use docker 

I'd fill up the docker with required tools and third-party libraries using 
`apt-get`. Then mount the source and build directories to and from the docker.
Run the build shell in the docker.

#### Problems: 

* It's hard to integrate with an existing IDE. The IDE runs outside of the docker
or maybe even in its own docker ?
* It's hard to cross-develop for non-linux targets, say macos, as you'd need to `brew install` os x packages on linux (else where's the point of the docker ?)
* I habe my own ample set of libraries, which are usually in-flux and not yet in apt packages. I need to manage them therefore outside of docker. But how ? Using **mulle-sde** maybe ?
* Must tweak containers to get good compile speed


### What is the lifetime docker ?

* Docker is from 2013, how long will it last until something better comes along ?
* The **bash shell** is from 1987 and I would expect to see a compatible shell
to exist until the lifetime of myself.
