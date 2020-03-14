For more sophisticated setup needs, you need to write an `init` script for your extension.
The `init` script lies in the top level of your extension (besides `type` and `version`).

The init script gets two flags, you can ignore the flags if you want.

Flag        | Always passed | Description
------------|---------------|-------------------
`--marks`   | YES           | Marks as defined by the parameters passed in by the user 
`-f`        | NO            | Allows clobbering of existing files

If you are initializing a subproject, `mulle-sde` will actually look for a script called `init-subproject` first
and use that, if found instead of `init`. Likewise there may exist a `init-project` script that would supersed `init` for projects, but that's just a detail for orthogonality.

The interesting information is stored in environment variables. Here is a list that 
you get for both _project_ and _subproject_ inits.

Variable             | Description
---------------------|-----------------------
`OPTION_UPGRADE`     | Set to YES if upgrading
`OPTION_REINIT`      | Set to YES it reinitting
`OPTION_INIT_TYPE`   | Either `project` or `subproject`
`PROJECT_DIALECT`    | Language dialect being used (usually empty, can be "objc")
`PROJECT_EXTENSIONS` | Source file extensions used, colon separated (e.g. m:aam)
`PROJECT_LANGUAGE`   | Language like 'c', all lowercase
`PROJECT_NAME`       | Name of the project
`PROJECT_TYPE`       | Usually either `library` or `executable`
`MULLE_VIRTUAL_ROOT` | The project directory

Subprojects get some additional variables:

Variable                    | Description
----------------------------|-----------------------
`PARENT_PROJECT_DIALECT`    | Language dialect used y the parent project
`PARENT_PROJECT_EXTENSIONS` | Source file extensions used by the parent project
`PARENT_PROJECT_LANGUAGE`   | Language like 'c' of the parent project, all lowercase
`PARENT_PROJECT_NAME`       | Name of the parent project
`PARENT_PROJECT_TYPE`       | Parent project type
`PARENT_DIR`                | The parent project directory

## Example

Lets create an "extra" extension that initializes a git repository.

```
mkdir -p my-vendor/git
cd my-vendor/git
echo "extra" > type
echo "0.0.0" > version
echo "Adds git" > usage
cat <<EOF > init
#! /bin/sh
git init
EOF
chmod 755 init
cd ../..
```

And test it on a new project:

```
MULLE_SDE_EXTENSION_PATH= \
   mulle-sde -DMULLE_SDE_EXTENSION_BASE_PATH="${PWD}" init --no-post-init -d test-project -e my-vendor/git executable
tree -a test-project
```

Et voila, there is a `.git` repository now in the otherwise empty mulle-sde project.

```
test-project/
├── .git
│   ├── branches
│   ├── config
│   ├── description
│   ├── HEAD
│   ├── hooks
│   │   ├── applypatch-msg.sample
│   │   ├── commit-msg.sample
│   │   ├── fsmonitor-watchman.sample
│   │   ├── post-update.sample
│   │   ├── pre-applypatch.sample
│   │   ├── pre-commit.sample
│   │   ├── prepare-commit-msg.sample
│   │   ├── pre-push.sample
│   │   ├── pre-rebase.sample
│   │   ├── pre-receive.sample
│   │   └── update.sample
│   ├── info
│   │   └── exclude
│   ├── objects
│   │   ├── info
│   │   └── pack
│   └── refs
│       ├── heads
│       └── tags
└── .mulle
    ├── share
    │   ├── env
    │   │   ├── auxscope
    │   │   ├── environment-plugin-os-darwin.sh
    │   │   ├── environment-plugin.sh
    │   │   ├── environment-project.sh
    │   │   ├── environment.sh
    │   │   ├── include-environment.sh
    │   │   ├── libexec
    │   │   │   └── mulle-env-bash-completion.sh
    │   │   ├── style
    │   │   ├── tool-plugin
    │   │   └── version
    │   └── sde
    │       ├── extension
    │       └── version
    │           └── my-vendor
    │               └── git
    └── var
        └── terodde
            └── match
```

> #### Notes
>
> `--no-post-init` is used to suppress user defined customizations defined in `~/bin/`, that run on any init.
> `MULLE_SDE_EXTENSION_PATH=` is used to suppress an environment variable possibly already defined by `~/.bashrc` 
> or some such, that defeats `MULLE_SDE_EXTENSION_BASE_PATH`.
>


