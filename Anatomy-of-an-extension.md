 A project, setup with a hypothetically "spellcheck" 
mulle-sde extension, might look like this:

![](//github/mulle-sde/mulle-sde/dox/mulle-sde-extension-fs.png)

There is a *patternfile* `00-text-all` to classify interesting files to
spellcheck. There is a *callback* `text-callback` that gets activated via this
*patternfile* that will schedule the *task* `aspell-task.sh`. The
extension also installs a template file `demo.txt` to get things going quickly.

## Extension files

These are the top level files, `mulle-sde` takes into account during `mulle-sde init`:

File            | Required | Description
----------------|----------|--------------
`dependencies`  | NO       | Add dependencies to a project, see `mulle-sde dependency help`
`environment`   | NO       | Add environment variables to a project, see `mulle-sde environment help`. These variables take part in template expansion.
`inherit`       | NO       | Specify an extension of the same type to inherit from. Specify as `<vendor>/<extensionname>`. E.g. `mulle-sde/c`. In a *meta* extension, you can specify multiple extensions to inherit. You must add the *extension* type, separated by a semicolon to the line. e.g. `mulle-sde/c;runtime`. **It is important to specify the runtime extension ahead of a buildtool extension**`
`inheritmarks`  | NO       | You can selectively turn off features from the extensions you inherit from with this setting. e.g. `no-sourcetree` will not ignore `library` and `dependency` from inherited extensions.
`library`       | NO       | Add libraries to a project, see `mulle-sde library help`
`tool`          | NO       | Add tools to a project, see `mulle-sde tool help`. Each line specifies a tool. Make a a tool with `<toolname>;optional`. Remove a previously specified tool with  `<toolname>;remove`. You can additionally specify per-OS tools by adding a file `tool.<os-name>`. e.g. `tool.darwin`. 
`type`          | YES      | Every extension must have a `type` file in it's folder root. It will specify one of `buildtool`, `common`, `extra`, `meta`, `runtime`
`usage`         | NO       | Information for your extension, shown by `mulle-sde extension usage`.
`version`       | YES      | Version of your extension in major.minor.patch format

## Folders

`mulle-sde` knows a few folder names, all other folders are ignored.

Folder               | Description
---------------------|-------------
`clobber/<type>`     | These folders are like the demo subfolders. But they contain necessary files. During an upgrade, these files will be re-installed. Files in this folder clobber existing files. So be very careful with this. . There can also be a `all` folder  in project.
`demo/<type>`        | These folders contain "fluff" demo files for each project type, that a user can live without. The contents are recursively copied to the project directory. During an upgrade demo files will not be re-installed. 
`demo/all`           | This folder also contains "fluff" demo, that are always installed regardless of project type. 
`project/<type>`     | These folders are like the demo subfolders. But they contain necessary files. During an upgrade, these files will not be re-installed, except if the user indicates to do so. Files in this folder don't clobber existing files. There can also be a `all` folder  in project.
`etc`                | The contents of this folder are installed into `.mulle/etc`. These files are not upgradable.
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

### Filename expansion

Filenames in the `clobber`, `project` and `demo` folder are string-replaced with the following simple scheme:

String                        | Description
------------------------------|--------------
`PROJECT_NAME`                | The name of the project. It may contain '-' (minus)
`PROJECT_IDENTIFIER`          | The name of the project, with '-' replaced with '_' (underscore)
`PROJECT_UPCASE_IDENTIFIER`   | An all uppercase version of `PROJECT_IDENTIFIER`   
`PROJECT_DOWNCASE_IDENTIFIER` | An all lowercase version of `PROJECT_IDENTIFIER`   
`VENDOR_NAME`                 | The name of you as a software "vendor"

#### Example

Your project is called "V-f-L". Then `Foo-PROJECT_UPCASE_IDENTIFIER.h` becomes `Foo-V_F_L.h`.


### Contents expansion

Expansion of the file's contents are slightly more sophisticated. Keywords to subtitute must be enclosed with '<|' and '|>'-. You can substitute any *environment variable* defined via **mulle-sde**. Also these additional keywords are provided by **mulle-sde**:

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
