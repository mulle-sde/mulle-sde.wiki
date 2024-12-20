
> _"I've had enough and I WANT OUT!"_ -  "You can't walk away now."

But there is a way out if all available craft plugins fail to build a dependency and that is a "build script".

## Anatomy of a build script

Your script will be called like this from mulle-make

``` bash
buildscript --build-dir "`mulle-sde kitchen-dir`/your-project" \
            --configuration "'${configuration}'" \
            --root-dir "`mulle-sde project-dir`" \
            --install-dir "dependency/${configuration}" \
            --platform "${platform}" \
            --sdk "${sdk}" \
            --logfile "${logfile}" \
            --teefile "${teefile}" \
            "'${command}'"
```

| Parameter             | Description
|-----------------------|------------------------------------------------------------------------------------
| `--root-dir <dir>`    | The main project directory. You may need this in rare circumstances.
| `--build-dir <dir>`   | Your build directory where intermediates should be stored.
| `--install-dir <dir>` | The root where your build should place the products. Like *configure*s `--prefix`
| `--configuration <c>` | Either "Release" or "Debug". Could be something else in theory like "Profile".
| `--platform <p>`      | Usually "Default". Could be something like "macos" or "iphoneos".
| `--target <t>`        | This won't be used by the mulle-make build process, but can be useful in manual operation.
| `--sdk <sdk>`         | SDK to use, a macos specific value usually used for the compilers `-isysroot` flag.
| `--teefile <teefile>` | Redirect your output to "logfile" and "teefile"
| `--logfile <logfile>` | Redirect your output to "logfile" and "teefile"
| `command`             | Will be either "build" or "install". Could also be "clean" in the future. Actually will be "install" in 99% of all cases


## Create a convenience build script

Since mulle-sde 2.1 you can use the `mulle-sde craftinfo script` command to get a build script defined quickly without the need for an editor. Even in more complicated settings, it's recommended to start with `mulle-sde craftinfo script` and then to edit the created script.
For a simple script, to build a dependency `swrast`, that has its `Makefile` in an unusual place, you could use:

``` bash
mulle-sde craftinfo script "swrast" 'cd .hidden && make -f Makefile.special'
```

You can also separate the build and install steps with:


``` bash
mulle-sde craftinfo script "swrast" \
                     --install-cmd 'cd .hidden && make -f Makefile.special install' \
                     --build-cmd 'cd .hidden && make -f Makefile.special' 
```

Notice that each step is run in a subshell, so state like a changed working directory does not affect another step.


## Installing a build script manually


### Enable script use

First enable the use of scripts for this project. Scripts are by default turned off.

``` bash
mulle-sde environment --global set MULLE_CRAFT_USE_SCRIPT YES
```

### Build script for a dependency with a Makefile

In this example we build [swrast](https://github.com/AgentD/swrast) with the supplied Makefile. We just
want to build the library and not the tests. We notice that there is a Makefile in `main`.

``` bash
( cd main; make )
```

This produces a `libraster.a`. There is an `include` folder with all the necessary include files. We
could install to `/usr/local/` like this:

``` bash
cp -a libraster.a "/usr/local/lib/"
mkdir -p "/usr/local/include/swrast/"
cp -Ra include/*.h "/usr/local/include/swrast/"
```

Add **swrast** as a  dependency to your project. Sinc it has no releases we use git instead of a tar archive:

``` bash
mulle-sde dependency add https://github.com/AgentD/swrast.git
```

Set the swrast dependency to *singlephase* since a script build will not support multi-phase crafting:

``` bash
mulle-sde dependency mark swrast singlephase
```

Because `libraster.a` doesn't match the dependency name `swrast`, we need to make this known to mulle-sde by providing an alias:

``` bash
mulle-sde dependency set swrast aliases raster
```

Now we define the build script, which does not need to exist yet, with: 

``` bash
mulle-sde dependency craftinfo set swrast BUILD_SCRIPT swrast-build
```

This will create a `craftinfo/swrast` directory, with a demo build-script in `bin`. It is important that the script name given to `dependency craftinfo set` is correct and execute permissions are given:

```
cd craftinfo/swrast/bin
mv swrast-build.example swrast-build
chmod 755 swrast-build  # should be superflous
```

We edit the `swrast-build` and change the `build_main` function to:

``` bash
build_main()
{
   log_entry "build_main" "$@"

   (
      rexekutor cd main &&
      exekutor make
   )
}
```

and `install_main` to:

``` bash
install_main()
{
   log_entry "install_main" "$@"

   if ! build_main "$@"
   then
      return 1
   fi

   cp -a main/libraster.a "${PREFIX}/lib/" &&
   mkdir -p "${PREFIX}/include/swrast" &&
   cp -Ra main/include/*.h "${PREFIX}/include/swrast/"
}
```

Now we are ready to craft with `mulle-sde craft`.
 

### Build script for a dependency with a custom script

In this example we build [openssl](https://github.com/openssl/openssl) with the supplied [config](https://github.com/openssl/openssl/blob/master/INSTALL) script and make. Their installation instructions are:

``` bash
$ ./config --prefix=/opt/openssl --openssldir=/usr/local/ssl
$ make
$ make test
$ make install
```

#### Steps
 
Add **openssl** using the desired version as a dependency to your project with:

``` bash
mulle-sde dependency add https://www.openssl.org/source/openssl-1.1.1a.tar.gz
```

Set the dependency to *singlephase* since a script build will not support multi-phase crafting:

``` bash
mulle-sde dependency mark openssl singlephase
```

Now we define the build script, which does not need to exist yet, with: 

``` bash
mulle-sde dependency craftinfo set openssl BUILD_SCRIPT openssl-build
```

This will create a `craftinfo/openssl' directory, with a demo build-script in `bin`. It is important that the script name
given to `dependency craftinfo set` is correct and execute permissions are given:

``` bash
cd craftinfo/openssl/bin
mv openssl-build.example openssl-build
chmod 755 openssl-build  # should be superflous
```

Now we change the openssl prefix to the parameter we get as `--install-dir <directory>`:

``` bash
cat <<EOF > openssl-build
#! /bin/sh
while [ $# -ne 0 ]
do
   case "$1" in
      --install-dir)
         shift

         INSTALL_DIR="$1"
      ;;
   esac

   shift
done


[ -z "${INSTALL_DIR}" ] && echo "install-dir is empty" >&2  && exit 1

./config --prefix="${INSTALL_DIR}" --openssldir="${INSTALL_DIR}"
make
make install
```

Now we are ready to craft with `mulle-sde craft`.

### Build script for a project

> A build script for the main project is probably the rarer case.

Define your build script with `mulle-sde definition set BUILD_SCRIPT <script>`.
Ensure that the script is in your path. Preferably use an absolute path. This absolute path will 
be evaluated at compile time:

``` bash
mulle-sde definition set BUILD_SCRIPT '${PROJECT_DIR}/bin/my-buildscript'
```


