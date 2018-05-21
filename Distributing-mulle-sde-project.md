

### Distributing a .mulle-sde project

#### Minimum

For the bare minimum do not distribute any .mulle-* folder (put them into `.gitignore`). The receiver will have to fetch the dependencies himself and will have to build himself using cmake or some other tool.

#### Spartanic

If the user has **mulle-sde** installed he can use `mulle-sde reinit` to repopulate the .mulle-* folders.
For that you need to distribute enough information to reconstitute your mulle-sde project: 

| Files                        |
|------------------------------|
| `.mulle-*/etc/`              |
| `.mulle-env/share/style`     |
| `.mulle-sde/share/extension` |


### Normal

Normally and most comfortably you distribute the contents of the .mulle-sde folders, except for the `var`
subdirectories.
