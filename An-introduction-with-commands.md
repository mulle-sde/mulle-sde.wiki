Let's write a small C application with mulle-sde. It will contain a library and an executable.

## Preparation

```
. `mulle-sde bash-completion`
```

## Create a library project

```
mulle-sde init -d my-lib -m mulle-sde/c-developer library
cd my-lib
mulle-sde craft
cd ..
```

## Create an executable project

```
mulle-sde init -d my-exe -m mulle-sde/c-developer executable
cd my-exe
# TODO simplify this
mulle-sde dependency add --nodetype symlink --marks no-share --address my-lib ../my-lib
mulle-sde craft
```

## Add a source file

```
touch src/foo.h
mulle-sde update
```

## Remove a source file

```
rm src/foo.h
mulle-sde update
```

## Add an external dependency

```
mulle-sde dependency add https://github.com/mulle-c/mulle-concurrent/archive/latest.tar.gz
mulle-sde dependency list
mulle-sde dependency move mulle-concurrent up
```

## Reflect changes

```
mulle-sde update
mulle-sde clean
mulle-sde clean project
mulle-sde clean dependency
mulle-sde clean all
mulle-sde craft
```

## Troubleshoot 

```
mulle-sde find
mulle-sde patternfile list --cat
mulle-sde environment list
mulle-sde dependency list
mulle-sde subproject list
mulle-sde library list
mulle-sourcetree -e list
```


