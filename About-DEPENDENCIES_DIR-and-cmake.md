Generally `DEPENDENCIES_DIR` is `${PROJECT_DIR}/dependencies`. So why is it a variable ?
In the case of multiple projects in a sourcetree, the `DEPENDENCIES_DIR` is shared amongst the projects. 

* If **mulle-craft** or **mulle-sde** (or the environment) set `DEPENDENCIES_DIR`, then the cmake files should not modify this value. 
* the cmake files should use a default for `DEPENDENCIES_DIR`, if not set, so that the project can build without **mulle-sde**.

Questions:

* If run outside of **mulle-sde**, should **mulle-craft** define `DEPENDENCIES_DIR` ?
 Answer is yes, since **mulle-sde** is still capabable of crafting sourcetrees.



