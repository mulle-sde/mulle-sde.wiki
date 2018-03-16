The `.mulle-sde` directory is structured like the unix filesystem. The idea is to make it more transparent, what the purpose of a file is and what you can do with it.


Folder    | Static | .gitignore | Description
----------|--------|------------|-------------
`etc`     |  NO    | NO         | User edits in this folder are safe. They will not be overwritten, except if you use -f during `mulle-sde init`
`bin`     |  NO    | NO         | Location of callbacks.  
`libexec` |  NO    | NO         | Like `bin` but for tasks. 
`var`     |  NO    | YES        | Generally unsafe and ephemeral. Caches and logs live here.
`share`   |  YES   | NO        | Various files installed by extensions. Do not edit these files. 

### Cleaning

A clean will wipe the `var`, as they contain content that can (and will) be recrated.

### Can an extension place a file in `/etc` ?

The answer is no. 
