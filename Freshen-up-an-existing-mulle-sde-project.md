The installed scripts and configurations file might stale away over time, due
to progress. They are copies after all. If you haven't modified them, you can
freshen them with the following steps:

Figure out which extensions are used:

```
cat `.mulle-sde/etc/extensions`
```

Use this information to construct the proper init string. Use the `-n` option
as to not overwrite existing project files and use the `-f` flag to overwrite
the contents of `.mulle-sde`. Note that `.mulle-env` should be unaffected by
this.

As an example:

```
mulle-sde -f init -n -b cmake -r c
```
