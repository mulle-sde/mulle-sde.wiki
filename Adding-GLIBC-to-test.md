This should do the trick:

```
mulle-sourcetree -N add --nodetype 'tar' --marks 'no-all-load,no-import' --userinfo 'aliases=c' --url '${GLIBC_2_29_URL:-https://ftp.gnu.org/gnu/glibc/glibc-2.29.tar.xz}' --branch '${GLIBC_2_29_BRANCH}' 'glibc'
mulle-sourcetree -N move glibc top
mulle-sde dependency craftinfo set glibc CC_DEBUG '-O1 -g'
mulle-sde dependency craftinfo set glibc SKIP_AUTOCONF YES
```



