
> _"I've had enough and I WANT OUT!"_
>
> "You can't walk away now."


So you can't walk away from mulle-sde, but there is a way out if all available craft plugins fail to build a dependency: "build scripts".

## Anatomy of a build script

Your script will be called like this:

```
buildscript --build-dir "'${builddir}'" \
            --install-dir "'${dstdir}'" \
            --configuration "'${configuration}'" \
            --sdk "'${sdk}'" \
            "'${command}'"
```

Parameter             | Description
----------------------|------------------
`--build-dir <dir>`   | Your build directory where intermediates should be stored.
`--install-dir <dir>` | The root where your build should place the products. Like *configure*s `--prefix`
`--configuration <c>` | Either "Release" or "Debug". Could be something else in theory like "Profile".
`--sdk <sdk>`         | SDK to use, a macos specific value usually used for the compilers `-isysroot` flag.
`command`             | Will be either "build" or "install". Actually will be "install" in 99% of all cases


## Script build a project

Define your build script with `mulle-sde definition set BUILD_SCRIPT <script>`.
Ensure that the script is in your path. Preferably use an absolute path. This absolute path will 
be evaluated at compile time:

```
mulle-sde definition set BUILD_SCRIPT '${PROJECT_DIR}/bin/my-buildscript.sh'
```

## Script build a dependency

Define your build script like so:

```
mulle-sde dependency craftinfo set my-dependency BUILD_SCRIPT my-dependency-build.sh
```

This will create a craftinfo directory, with a demo buildscript.

```
cd craftinfo/my-dependency/bin
mv my-dependency-build.sh.example my-dependency-build.sh
```

## Enable script use

```
mulle-sde environment MULLE_SDE_USE_SCRIPT YES
```


