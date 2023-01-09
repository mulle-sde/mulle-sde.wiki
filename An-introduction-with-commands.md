Let's write a small C application with mulle-sde. It will contain a library and an executable.

## Create the library project

``` bash
mulle-sde init -d my-lib -m mulle-sde/c-developer library
cd my-lib
mulle-sde craft
cd ..
```

## Create the executable project

``` bash
mulle-sde init -d my-exe -m mulle-sde/c-developer executable
cd my-exe
mulle-sde dependency add https://127.0.0.1/need-not-exist/my-lib.git
mulle-sde craft
```


## Add a source file (with header)

``` bash
mulle-sde add src/foo.c
```

## Remove source files

``` bash
rm src/foo.c src/foo.h
mulle-sde reflect
```

## Add an external dependency

``` bash
mulle-sde dependency add https://github.com/mulle-c/mulle-concurrent/archive/latest.tar.gz
mulle-sde dependency list
mulle-sde dependency move mulle-concurrent up
```

## Reflect changes

``` bash
mulle-sde reflect
# mulle-sde clean
# mulle-sde clean project
# mulle-sde clean dependency
# mulle-sde clean all
mulle-sde craft
```

## Examine 

``` bash
mulle-sde list
mulle-sde doctor
mulle-sde patternfile list --cat
mulle-sde environment list
mulle-sde dependency list
mulle-sde subproject list
mulle-sde library list
mulle-sourcetree -e list
```

## Rebuild

``` bash
mulle-sde clean
mulle-sde clean all
mulle-sde clean tidy
mulle-sde clean gravetidy
```

