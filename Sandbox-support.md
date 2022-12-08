If your platform supports sandboxing, you can probably run mulle-sde inside a
sandbox. Running in a sandbox protects large parts of your system from script
code gone wrong  (e.g. `sudo rm -rf /tmp/foo/../..`).
Landlock sandboxing is available on any modern linux kernel since 5.13.

## landlock sandbox

In your login script, which is probably `.bashrc` detect the availabilty of
sand boxing, and set a few environment variables:

``` bash
if command -v lljail > /dev/null
then
   MULLE_SDE_SANDBOX="mulle-sde-sandbox.linux"
   MULLE_SDE_SANDBOX_SRC_DIR="/home/src"
   MULLE_SDE_SANDBOX_VAR_DIR="${HOME}/.mulle"
   MULLE_SDE_SANDBOX_CACHE_DIR="${HOME}/.cache/mulle-fetch"

   export MULLE_SDE_SANDBOX
   export MULLE_SDE_SANDBOX_SRC_DIR
   export MULLE_SDE_SANDBOX_VAR_DIR
   export MULLE_SDE_SANDBOX_CACHE_DIR
fi
```

A script named `mulle-sde-sandbox.linux` will be used to start the sandbox.
`mulle-sde-sandbox.linux` uses linux landlock sandboxing and the
[lljail](https://github.com/mulle-nat/landlock-unveil) executable.

Edit the script, which is part of the mulle-sde distribution, to add more
directories if needed:

``` bash
#! /bin/sh
#
# ...
#
[ "${TRACE}" = 'YES' -o "${MULLE_SDE_SANDBOX_TRACE:-}" = 'YES' ] && set -x && : "$0" "$@"


home="${HOME:-/home/${USERNAME}}"

MULLE_SDE_SANDBOX_SRC_DIR="${MULLE_SDE_SANDBOX_SRC_DIR:-${home}/src}"
MULLE_SDE_SANDBOX_VAR_DIR="${MULLE_SDE_SANDBOX_VAR_DIR:-${home}/.mulle}"
MULLE_SDE_SANDBOX_CACHE_DIR="${MULLE_SDE_SANDBOX_CACHE_DIR:-${home}/.cache/mulle-fetch}"

if [ "${MULLE_SDE_SANDBOX_RUNNING}" = 'YES' ]
then
   "$@"
   return $?
fi

#
# Not having source directory fully open is just too complicated, in case
# source files need to be generated during craft
#
# var needs full access obviously
#
# /tmp needs full access
#
# for linux we need to write to /dev/null and also to /proc apparently
#
# c : create
# r : read
# w : write
# x : execute (also needed for shared libraries)
#
MULLE_SDE_SANDBOX_RUNNING='YES' \
lljail \
   -rx / \
   -crwx "${MULLE_SDE_SANDBOX_SRC_DIR}" \
   -crwx "${MULLE_SDE_SANDBOX_VAR_DIR}" \
   -crw "${MULLE_SDE_SANDBOX_CACHE_DIR}" \
   -rw /dev \
   -rw /proc \
   -crwx /tmp \
   -- \
   "$@"
```


You can use `mulle-sde unveil` to get a CSV list of needed directory
permissions to supplement above definitions

## Apparmor sandbox

You can confine mulle-sde with `apparmor`, which is likely more prevalent
in linux. I find apparmor a little more clumsy, as you need to install the
rules file for the absolute path of the executable. But the outcome should
be pretty much the same as with "Landlock". There is a
[`mulle-sde.apparmor`](https://raw.githubusercontent.com/mulle-sde/mulle-sde/release/mulle-sde.apparmor)
template you can use:


``` bash
# AppArmor policy for mulle-sde

#include <tunables/global>

# No template variables specified

/home/src/srcS/mulle-sde/mulle-sde {
  #include <abstractions/base>

  / mrix,
  /** mrix,

  # needed for curl
  network udp,
  network tcp,

  owner @{HOME}/.mulle/** mrlwix,
  owner @{HOME}/.cache/** rw,
  owner /home/src/** mrlwix,
  owner /tmp/** mrlwix,

  /proc/** rw,
  /dev/** rw,
  /var/log/** rw,
}
```

The `ix` mode will bequeath the current rule set unto forked executables. That
sounded sensible at the time of writing. After customization place the file
into `/etc/apparmor.d` and run

```bash
sudo aa-enforce /etc/apparmor.d/mulle-sde.apparmor
```

There is no need to set any environment variables.
