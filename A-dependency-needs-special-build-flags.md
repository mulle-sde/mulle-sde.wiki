You may need to tweak the build process of a dependency for a certain platform or in general.

This can be done by supplying a *craftinfo*.

As the canonical example, `zlib` needs to be built with C compiler flag `-fPIC` on linux, so it can be part of a shared library. We could fork `zlib` and patch the Makefile, but we can do it easier with a *craftinfo*.

#### Get list of known craftinfo keys

`mulle-make definition keys` will output a list of known craftinfo keys. Of most interest are usually `CFLAGS`, `LDFLAGS` or `CONFIGUREFLAGS`. You can also specify your own custom keys, that will be passed to the buildsystem when **mulle-make** is invoked by **mulle-craft**.

#### Tweak a key for linux

We want to add `-fPIC` to the `CFLAGS` when building on linux. 

```
mulle-sde dependency craftinfo --platform linux set zlib -+ CFLAGS -fPIC
```

> If this tweak was valid on all platforms, you'd remove the `--platform linux` part from the command.

#### What technically happens

Craftinfos are little auxiliary dependencies, that come with their own CMakeLists.txt. For each tweaked dependency there will be a new local dependency added to the project. This local dependency is placed into `craftinfo`.  

> This is done with the *oneshot* extension mechanism. 

This will be created: 

```
craftinfo
craftinfo/zlib
craftinfo/zlib/CMakeLists.txt
craftinfo/zlib/mulle-make
craftinfo/zlib/mulle-make/.ignore
craftinfo/zlib/zlib.linux
craftinfo/zlib/zlib.linux/plus
craftinfo/zlib/zlib.linux/plus/CFLAGS
```

> The mulle-make folder is there to suppress compilation of the project, as it just gets installed.

As you can see there is a platform specific `zlib.linux` folder that contains a `plus/CFLAGS` file. This contains the `-fPIC` compile flag.

The craftinfo is moved to the top of the list of dependencies. Therefore it will be installed into `${DEPENDENCY_DIR}/share/mulle-craft` before the build of `zlib`. When **mulle-craft** builds the dependecies, it will pickup the craftinfo from there and feed it to **mulle-make**.


## Tip

Later on it may be more convenient to manipulate the craftinfo with **mulle-make** directly:


```
mulle-make definition --info-dir craftinfo/zlib/zlib.linux list
```


