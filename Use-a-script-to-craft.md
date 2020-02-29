
> _"I've had enough and I WANT OUT!"_ -  "You can't walk away now."

But there is a way out if all available craft plugins fail to build a dependency and that is a "build script".

## Anatomy of a build script

Your script will be called like this.

```
buildscript --build-dir "'${builddir}'" \
            --configuration "'${configuration}'" \
            --install-dir "'${dstdir}'" \
            --platform "'${platform}'" \
            --sdk "'${sdk}'" \
            "'${command}'"
```

Parameter             | Description
----------------------|------------------
`--build-dir <dir>`   | Your build directory where intermediates should be stored.
`--install-dir <dir>` | The root where your build should place the products. Like *configure*s `--prefix`
`--configuration <c>` | Either "Release" or "Debug". Could be something else in theory like "Profile".
`--platform <p>`      | Usually "Default". Could be something like "macos" or "iphoneos".
`--sdk <sdk>`         | SDK to use, a macos specific value usually used for the compilers `-isysroot` flag.
`command`             | Will be either "build" or "install". Actually will be "install" in 99% of all cases


## Installing a build script

### Enable script use

First enable the use of scripts for this project. Scripts are by default turned off.

```
mulle-sde environment --global set MULLE_CRAFT_USE_SCRIPT YES
```


### Build script for a dependency

In this example we build `openssl` with the supplied [config](https://github.com/openssl/openssl/blob/master/INSTALL) script and make. Their installation instructions are:

```
$ ./config --prefix=/opt/openssl --openssldir=/usr/local/ssl
$ make
$ make test
$ make install
```

#### Steps
 
Add the dependency to openssl version with:

```
mulle-sde depedency add https://www.openssl.org/source/openssl-1.1.1a.tar.gz
```

Set the dependency to *singlephase* since a script build will not support multi-phase crafting:

```
mulle-sde dependency mark openssl singlephase
```

Now we define the build script, which does not need to exist yet, with: 

```
mulle-sde dependency craftinfo set openssl BUILD_SCRIPT openssl-build
```

This will create a craftinfo directory, with a demo build-script in `bin`. It is important that the script name
given to `dependency craftinfo set` is correct and execute permissions are given:

```
cd craftinfo/openssl/bin
mv openssl-build.example openssl-build
chmod 755 openssl-build  # should be superflous
```

Now we change the openssl prefix to the parameter we get as `--install-dir <directory>`:

```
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

### Build script for a project

> A build script for the main project is probably the rarer case.

Define your build script with `mulle-sde definition set BUILD_SCRIPT <script>`.
Ensure that the script is in your path. Preferably use an absolute path. This absolute path will 
be evaluated at compile time:

```
mulle-sde definition set BUILD_SCRIPT '${PROJECT_DIR}/bin/my-buildscript'
```


