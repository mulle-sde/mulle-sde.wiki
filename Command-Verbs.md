An ongoing effort to keep the verbage used in the various mulle-sde tools 
consistent:

## Use

Verb          | Description
--------------|-------------------------
`add`         |
`remove`      |
`list`        | Emit user information (like existing files, added dependencies)
`show`        | Emit availability information, like available extensions, searchpath
`reflect`     | Incorporate changes in the filesystem back into the project data
`upgrade`     | Upgrade a mulle-sde project



## Do not use

Verb          | Description
--------------|-------------------------
`find`        | Clashes with unix find and is bad to alias
`print`       | Use `list` or `show`  or something more specific like `craftorder`
