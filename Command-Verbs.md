An ongoing effort to keep the verbage used in the various mulle-sde tools 
consistent:

## Use

Verb          | Description
--------------|-------------------------
`add`         |
`remove`      |
`list`        | Emit user information (like existing files, added dependencies)
`show`        | Emit availability information, like available extensions, searchpath
`update`      | Update source files or dependencies
`upgrade`     | Upgrade a mulle-sde project



## Do not use

Verb          | Description
--------------|-------------------------
`find`        | Clashes with unix find and is bad to alias
`print`       | Use `list` or `show`  or something more specific like `buildorder`
