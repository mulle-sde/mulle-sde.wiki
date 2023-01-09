## Distributing a mulle-sde project

### Normal

Normally and most comfortably you distribute the contents of the `.mulle` except for the `.mulle/var`
folder. The receiver can use **mulle-sde** to build the project.


### Minimum

For the bare minimum do not distribute the `.mulle` folder (put it into `.gitignore`). The receiver will have to fetch the dependencies himself and will have to build them himself.

