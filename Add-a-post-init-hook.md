Sometimes its convenient to add some user/host specific environment variables to each project when it's being created. To that effect you can use the `post-mulle-sde-init` hook. Place it into `~/bin`:

This example sets the `MULLE_FETCH_SEARCH_PATH` for local development on a per host basis. 
 
```
#! /bin/sh

searchpath="/home/src/srcO/mulle-c"
searchpath="/home/src/srcO/mulle-objc:${searchpath}"
searchpath="/home/src/srcO/MulleFoundation:${searchpath}"

mulle-sde environment --host set MULLE_FETCH_SEARCH_PATH "${searchpath}" 
```
