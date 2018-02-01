## Files

There are a few top level files, `mulle-sde` takes into account during `mulle-sde init`:

File            | Required | Description
----------------|----------|--------------
`./type`        | YES      | Every extension must have a `type` file in it's folder root. It will specify one of `buildtool`, `common`, `extra`, `runtime`
`./dependency`  | NO       | Specify an extension of the same typpe to inherit from. Specify as `<vendor>:<extensionname>`. E.g. `builtin:c`.
`./usage`       | NO       | Adds some text to the help text of `mulle-sde init`.

## Folders

`mulle-sde` knows about a few folders, and these are used only.  All other folders are ignored.
The folder `project` has special meaning.

Folder                 | Required | Description
-----------------------|----------|--------------
`./project/empty`      | YES      | This folder should be empty. 
`./project/library`    | YES      | The contents of this folder are recursively copied to your library project. Filenames and contents are expanded according to the template scheme (see other wiki entry)
`./project/executable` | YES      | The contents of this folder are recursively copied to your executable project. Filenames and contents are expanded according to the template scheme (see other wiki entry)
`./bin`                | NO       | This folder is recursively copied to .mulle-sde. No template expansion. No correction of executable flags.
`./etc`                | NO       | This folder is recursively copied to .mulle-sde. No template expansion.
`./libexec`            | NO       | s.a.
`./share`              | NO       | s.a.

## Template Expansion

Files in `project` are subject to template treatment. Folders are unaffected.

### Filename expansion

Filenames in the `project` folder are simply string-replace with the following simple scheme:

String                      | Description
----------------------------|--------------
`PROJECT_NAME`              | The name of the project. It may contain '-' (minus)
`PROJECT_IDENTIFIER`        | The name of the project, with '-' replaced with '_' (underscore)
`PROJECT_UPCASE_IDENTIFIER` | An all uppercase version of `PROJECT_IDENTIFIER`   

#### Example

Your project is called "V-f-L". Then `Foo-PROJECT_UPCASE_IDENTIFIER.h` becomes `Foo-V_F_L.h`.


### Contents expansion

Expansion of the file's contents are slightly more sophisticated. Keywords to subtitute must be enclosed with '<|' and '|>'-

Keyword                     | Description
----------------------------|--------------
`PROJECT_LANGUAGE`          | The language of the project
`PROJECT_UPCASE_LANGUAGE`   | The all upper case variant of `PROJECT_LANGUAGE`
`PROJECT_NAME`              | The name of the project. It may contain '-' (minus)
`PROJECT_IDENTIFIER`        | The name of the project, with '-' replaced with '_' (underscore)
`PROJECT_UPCASE_IDENTIFIER` | An all uppercase version of `PROJECT_IDENTIFIER`   
`AUTHOR`                    | Contents of the environment variable AUTHOR (or USER as a fallback)
`ORGANIZATION`              | Contents of the environment variable ORGANIZATION
`DATE`                      | The current date in day.month.year format.
`TIME`                      | The current time in hour:minute:second format.
`USER`                      | Contents of the environment variable USER
`YEAR`                      | The current year

#### Example

The contents of a file `COPYRIGHT.md` 

```
(c) <|YEAR|>
```

would be expanded (at the time of writing) to 

```
(c) 2018
```


  


