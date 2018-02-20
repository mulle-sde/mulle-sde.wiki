## Files

There are a few top level files, `mulle-sde` takes into account during `mulle-sde init`:

File            | Required | Description
----------------|----------|--------------
`./type`        | YES      | Every extension must have a `type` file in it's folder root. It will specify one of `buildtool`, `common`, `extra`, `meta`, `runtime`
`./inherit`     | NO       | Specify an extension of the same type to inherit from. Specify as `<vendor>:<extensionname>`. E.g. `mulle-sde:c`. In a *meta* extension, you can specify multiple extensions to inherit. You must add the *extension* type, separated by a semicolon to the line. e.g. `mulle-sde:c;runtime`
`./usage`       | NO       | Adds some text to the help text of `mulle-sde init`.

## Versioning

Your extension **must** install a file with a version info of the form `etc/version/<vendor>/<extension>`. Example: your vendor is called "vfl" and the extension is called "bochum" and the version is "18.4.8".

```
echo "18.4.8" > .mulle-sde/etc/version/vfl/bochum
```

## Folders

`mulle-sde` knows about a few folders, and these are used only.  All other folders are ignored.
The folder `project` has special meaning.

Folder                 | Description
-----------------------|-------------
`./demo/empty`         | This folder should be empty. 
`./demo/library`       | The contents of this folder are recursively copied to your library project. Filenames and contents are expanded according to the template scheme (see other wiki entry)
`./demo/executable`    | The contents of this folder are recursively copied to your executable project. Filenames and contents are expanded according to the template scheme (see other wiki entry)
`./project/empty`      | This folder should be empty. 
`./project/library`    | The contents of this folder are recursively copied to your library project. Filenames and contents are expanded according to the template scheme (see other wiki entry)
`./project/executable` | The contents of this folder are recursively copied to your executable project. Filenames and contents are expanded according to the template scheme (see other wiki entry)
`./bin`                | This folder is recursively copied to .mulle-sde. No template expansion. No correction of executable flags.
`./etc`                | This folder is recursively copied to .mulle-sde. No template expansion.
`./libexec`            | s.a.
`./share`              | s.a.. The contents of this folder and the folder itself will be write protected.

The difference between `demo` and `project` are simply the contents. `demo` contents are fluff files, like a hello world main.c to get things going. `project` files are necessary components. The user may chose to skip installation of demo files with `--no-demo`.

> He can also skip installation of project files with `--no-project`, but this is rarely useful.

## Template Expansion

Files in `project` are subject to template treatment. Folders are unaffected.

### Filename expansion

Filenames in the `project` folder are simply string-replace with the following simple scheme:

String                        | Description
------------------------------|--------------
`PROJECT_NAME`                | The name of the project. It may contain '-' (minus)
`PROJECT_IDENTIFIER`          | The name of the project, with '-' replaced with '_' (underscore)
`PROJECT_UPCASE_IDENTIFIER`   | An all uppercase version of `PROJECT_IDENTIFIER`   
`PROJECT_DOWNCASE_IDENTIFIER` | An all lowercase version of `PROJECT_IDENTIFIER`   


#### Example

Your project is called "V-f-L". Then `Foo-PROJECT_UPCASE_IDENTIFIER.h` becomes `Foo-V_F_L.h`.


### Contents expansion

Expansion of the file's contents are slightly more sophisticated. Keywords to subtitute must be enclosed with '<|' and '|>'-

Keyword                       | Description
------------------------------|--------------
`PROJECT_LANGUAGE`            | The language of the project
`PROJECT_UPCASE_LANGUAGE`     | The all uppercase variant of `PROJECT_LANGUAGE`
`PROJECT_DOWNCASE_LANGUAGE`   | The all lowercase variant of `PROJECT_LANGUAGE`
`PROJECT_NAME`                | The name of the project. It may contain '-' (minus)
`PROJECT_IDENTIFIER`          | The name of the project, with '-' replaced with '_' (underscore)
`PROJECT_UPCASE_IDENTIFIER`   | An all uppercase version of `PROJECT_IDENTIFIER`   
`PROJECT_DOWNCASE_IDENTIFIER` | An all uppercase version of `PROJECT_IDENTIFIER`   
`AUTHOR`                      | Contents of the environment variable AUTHOR (or USER as a fallback)
`ORGANIZATION`                | Contents of the environment variable ORGANIZATION
`DATE`                        | The current date in day.month.year format.
`TIME`                        | The current time in hour:minute:second format.
`USER`                        | Contents of the environment variable USER
`YEAR`                        | The current year

#### Example

The contents of a file `COPYRIGHT.md` 

```
(c) <|YEAR|>
```

would be expanded (at the time of writing) to 

```
(c) 2018
```


  


