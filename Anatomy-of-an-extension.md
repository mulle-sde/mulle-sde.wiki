File            | Required | Description
----------------|----------|--------------
`./type`        | YES      | Every extension must have a `type` file in it's folder root. It will specify one of `buildtool`, `common`, `extra`, `runtime`
`./dependency`  | NO       | Specify an extension of the same typpe to inherit from. Specify as `<vendor>:<extensionname>`. E.g. `builtin:c`.
`./usage`       | NO       | Adds some text to the help text of `mulle-sde init`.


Folder                 | Required | Description
-----------------------|----------|--------------
`./project/empty`      | YES      | This folder should be empty. 
`./project/library`    | YES      | The contents of this folder are recursively copied to your library project. Filenames and contents are expanded according to the template scheme (see other wiki entry)
`./project/executable` | YES      | The contents of this folder are recursively copied to your executable project. Filenames and contents are expanded according to the template scheme (see other wiki entry)
`./bin`                | NO       | This folder is recursively copied to .mulle-sde. No template expansion. No correction of executable flags.
`./etc`                | NO       | This folder is recursively copied to .mulle-sde. No template expansion.
`./libexec`            | NO       | This folder is recursively copied to .mulle-sde. No template expansion.
`./share`              | NO       | This folder is recursively copied to .mulle-sde. No template expansion.

