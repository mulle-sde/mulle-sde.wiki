An extension is a directory with a predefined structure and filenames which control various aspects of the
install process. 

The [sublime-text extension](//github.com/mulle-sde/mulle-sde-developer/tree/release/src/mulle-sde/sublime-text) for example generates a nicely pre-configured project file for [Sublime Text](https://www.sublimetext.com/):

```
sublime-text
├── project
│   └── all
│       └── PROJECT_NAME.sublime-project
├── tool
├── type
├── usage
└── version
```

1. The `PROJECT_NAME.sublime-project` is the template file to install. `PROJECT_NAME` will be replaced with the name of the current project.
2. The `tool` contains the string `subl`. This will add the [subl](https://stackoverflow.com/questions/16199581/open-sublime-text-from-terminal-in-macos) command to the mulle-sde environment.
3. The `type` file contains the string `extra` and makes this an "extra" extension.
4. The `usage` file contains some text to explain to a user what this extension does.
5. Finally the `version` file contains the version of this extension in a major.minor.patch format.


## Extension files

These are the top level files, `mulle-sde` takes into account during extension installation:

File            | Required | Description
----------------|----------|--------------
`sourcetree`    | NO       | Contains `mulle-sourcetree add` command arguments. See `mulle-sourcetree add help`. You can qualify this per project type. E.g. use a file `sourcetree-exectuable` for executable projects.
`environment`   | NO       | Add environment variables to a project, see `mulle-sde environment help`. These variables take part in template expansion.
`inherit`       | NO       | Specify an extension of the same type to inherit from. Specify as `<vendor>/<extensionname>`. E.g. `mulle-sde/c`. In a *meta* extension, you can specify multiple extensions to inherit. You must add the *extension* type, separated by a semicolon to the line. e.g. `mulle-sde/c;runtime`. **It is important to specify the runtime extension ahead of a buildtool extension**
`inheritmarks`  | NO       | You can selectively turn off features from the extensions you inherit from with this setting. e.g. `no-sourcetree` will ignore `sourcetree` from inherited extensions.
`init`          | NO       | A shell script to run when installing the extension. You can qualify this per project type. F.e. init-library for library projects. 
`library`       | NO       | Add libraries to a project, see `mulle-sde library help`
`tool`          | NO       | Add tools to a project, see `mulle-sde tool help`. Each line specifies a tool. Make a a tool with `<toolname>;optional`. Remove a previously specified tool with  `<toolname>;remove`. You can additionally specify per-OS tools by adding a file `tool.<os-name>`. e.g. `tool.darwin`. 
`type`          | YES      | Every extension must have a `type` file in it's folder root. It will specify one of `buildtool`, `extra`, `meta`, `runtime`, `oneshot`
`usage`         | NO       | Information for your extension, shown by `mulle-sde extension usage`.
`version`       | YES      | Version of your extension in major.minor.patch format

## Folders

`mulle-sde` knows a few folder names, all other folders are ignored.

Folder               | Description
---------------------|-------------
`clobber/<type>`     | These folders are like the demo subfolders. But they contain necessary files. During an upgrade, these files will be re-installed. Files in this folder clobber existing files. So be very careful with this. . There can also be a `all` folder  in project.
`demo/<type>`        | These folders contain "fluff" demo files for each project type, that a user can live without. The contents are recursively copied to the project directory. During an upgrade demo files will not be re-installed. Typical contents would be "hello world" source code to get started.
`demo/all`           | This folder also contains "fluff" demo, that are always installed regardless of project type. 
`project/<type>`     | These folders are like the demo subfolders. But they contain necessary files. During an upgrade, these files will not be re-installed, except if the user indicates to do so. Files in this folder don't clobber existing files. There can also be a `all` folder  in project.
`etc`                | The contents of this folder are installed into `.mulle/etc`. These files are not upgradable, therefore will only be installed once.
`share`              | The contents of this folder are installed into `.mulle/share`. These files are always upgradable.

There are a few important subdirectories of **share**:

Share subfolder         | Description
------------------------|-------------
`share/monitor/libexec` | Put tasks here
`share/monitor/bin`     | Put callbacks and other scripts here
`share/match/ignore.d`  | Put negative patternfiles here
`share/match/match.d`   | Put positive patternfiles here

The user may chose to skip installation of demo files with `--no-demo`.

> He can also skip installation of project files with `--no-project`, but this is rarely useful.

## Template Expansion

Files in `clobber`, `project`, and `demo` are subject to template treatment. 

### Contents expansion

Keywords to substitute must be enclosed with '<|' and '|>'-. You can substitute any *environment variable* defined via **mulle-sde**. Also these additional keywords are provided by **mulle-sde**:

#### Group A

Keyword                       | Description
------------------------------|--------------
`PROJECT_LANGUAGE`            | The language of the project
`PROJECT_UPCASE_LANGUAGE`     | The all uppercase variant of `PROJECT_LANGUAGE`
`PROJECT_DOWNCASE_LANGUAGE`   | The all lowercase variant of `PROJECT_LANGUAGE`
`PROJECT_DIALECT`             | The language dialect of the project, generally objc or empty
`PROJECT_UPCASE_DIALECT`      | The all uppercase variant of `PROJECT_DIALECT`
`PROJECT_DOWNCASE_DIALECT`    | The all lowercase variant of `PROJECT_DIALECT`
`PROJECT_NAME`                | The name of the project. It may contain '-' (minus)
`PROJECT_IDENTIFIER`          | The name of the project, with '-' replaced with '_' (underscore)
`PROJECT_UPCASE_IDENTIFIER`   | An all uppercase version of `PROJECT_IDENTIFIER`   
`PROJECT_DOWNCASE_IDENTIFIER` | An all lowercase version of `PROJECT_IDENTIFIER`   
`PROJECT_SOURCE_DIR`          | Relative directory of where sources reside (src)

#### Group B

Keyword                       | Description
------------------------------|--------------
`INCLUDE_COMMAND`             | The keyword to use for including header files (include)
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
(c) 2020
```

### Oneshot contents expansion

In addition to the variables defined for regular expansion:

# Group C 

Keyword                       | Description
------------------------------|--------------
`ONESHOT_BASENAME`            | Filename without leading path components (e.g. src/foo.h -> foo.h)
`ONESHOT_CATEGORY`            | Assumed category parsed from filename (e.g. Foo+Bar.h -> Bar)
`ONESHOT_CLASS`               | Assumed class parse from filename (e.g. Foo+Bar.h -> Foo)
`ONESHOT_FILENAME`            | Filename to create (e.g. src/foo.h)
`ONESHOT_FILENAME_NO_EXT`     | Filename without extension to create (e.g. src/foo.h -> src/foo)
`ONESHOT_IDENTIFIER`          | Identifier base on filename (e.g. Foo-Bar.h -> Foo_Bar)
`ONESHOT_UPCASE_IDENTIFIER`   | An all uppercase version of `PROJECT_IDENTIFIER` 
`ONESHOT_DOWNCASE_IDENTIFIER` | An all lowercase version of `PROJECT_IDENTIFIER`   
`ONESHOT_NAME`                | Basename without extension (e.g. src/foo.h -> foo)

# Group D

Keyword                       | Description
------------------------------|--------------
`ONESHOT_CATEGORY`            | Assumed category parsed from filename (e.g. Foo+Bar.h -> Bar)
`ONESHOT_CLASS`               | Assumed class parse from filename (e.g. Foo+Bar.h -> Foo)
`ONESHOT_FILENAME`            | Filename to create (e.g. src/foo.h)
`ONESHOT_FILENAME_NO_EXT`     | Filename without extension to create (e.g. src/foo.h -> src/foo)
`ONESHOT_NAME`                | Basename without extension (e.g. src/foo.h -> foo)


### Filename expansion

Filenames in the `clobber`, `project` and `demo` folder are string-replaced with keywords
from Group A (above) and Group C (above) and Group E (below). In filename expansion there are no enlclosing `<|` and `|>`:

#### Group E

Keyword                       | Description
------------------------------|--------------
`VENDOR`                      | The chosen vendor of the oneshot extension


#### Example

Your project is called "V-f-L". Then `Foo-PROJECT_UPCASE_IDENTIFIER.h` becomes `Foo-V_F_L.h`.

 A project, setup with a hypothetically "spellcheck" 
mulle-sde extension, might look like this:

![](//github/mulle-sde/mulle-sde/dox/mulle-sde-extension-fs.png)

There is a *patternfile* `00-text-all` to classify interesting files to
spellcheck. There is a *callback* `text-callback` that gets activated via this
*patternfile* that will schedule the *task* `aspell-task.sh`. The
extension also installs a template file `demo.txt` to get things going quickly.
