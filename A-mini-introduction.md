Let's write a small C application with mulle-sde. It will contain a library and an executable.

## Preparation

```
. `mulle-sde bash-completion`
```

## The library

```
. `mulle-sde bash-completion`
mulle-sde init -d my-lib -m mulle-sde/c-developer library
cd my-lib
mulle-sde craft
cd ..
```

## The executable

```
mulle-sde init -d my-exe -m mulle-sde/c-developer executable
cd my-exe
# TODO simplify this
mulle-sde dependency add --nodetype symlink --marks no-share --address my-lib ../my-lib
mulle-sde craft
```

## Adding a source file

```
touch src/foo.h
mulle-sde find
mulle-sde update
mulle-sde craft
```

## Removing a source file


```
rm src/foo.h
mulle-sde update
mulle-sde craft
```



