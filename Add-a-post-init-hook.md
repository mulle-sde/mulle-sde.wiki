Sometimes its convenient to add some user/host specific environment variables to each project when it's being created. To that effect you can use the `post-mulle-sde-init` hook. Place it into `~/bin`:

This example sets the `MULLE_FETCH_SEARCH_PATH` for local development on a per host basis. 
 
``` sh
#! /bin/sh

searchpath="${HOME}/mulle-c"
searchpath="${searchpath}:${HOME}/mulle-concurrent"
searchpath="${searchpath}:${HOME}/mulle-core"
searchpath="${searchpath}:${HOME}/mulle-objc"
searchpath="${searchpath}:${HOME}/MulleFoundation"
searchpath="${searchpath}:${HOME}/MulleWeb"

# use --host instead of --this-host for older mulle-sde versions
mulle-sde environment --this-host set MULLE_FETCH_SEARCH_PATH "${searchpath}" 
```
