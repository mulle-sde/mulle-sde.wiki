An amalgamated project is a project that consists of two or more dependencies, of which it exposes the original headers and a new library to link. The reason for project amalgamations are

* less dependencies for the user
* faster build speed

## Setup Example

So your new project **foo** amalgamates projects **a** and **b**.  Most conveniently this is done with clib.  Prepare **a** and **b** by running `mulle-project-clib-json -o clib.json`. 

``` bash
cd ~/a
mulle-project-clib-json -o clib.json
cd ~/b
mulle-project-clib-json -o clib.json
```

You *embed* the dependencies into your projects (and use the --amalgamated switch).

``` bash
cd ~/foo
mulle-sde add --amalgamated clib:your-github-name/a
mulle-sde add --amalgamated clib:your-github-name/b
```

## Problems

### Another project c depends on a and is used by someone else

Tell `c` to prefer **foo** over **a** but use **a** as fallback:

``` bash
cd ~/c
mulle-sde dependency set a aliases foo,a
```