## Distributing a mulle-sde project

### Normal

Normally and most comfortably you distribute your project with the contents of the `.mulle` intact, except for the `.mulle/var`
folder. This way the receiver can use **mulle-sde** to build the project.


### Minimum

For the bare minimum do not distribute the `.mulle` folder (put it into `.gitignore`). The project will still be
buildable even without mulle-sde, but the receiver will have to provide the dependencies himself. 

