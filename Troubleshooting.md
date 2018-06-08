## Dependencies, Libraries, Subprojects

### Get an overview 

From inside the mulle-sde subshell use `mulle-sourctree status`


### Something is missing

Find your sourcetrees:

```
find . -name ".mulle-sourcetree" -print 
```

From the parent directory of each sourcetree list the contents.
e.g. `/tmp/foo/.mulle-sourcetree`

```
cd  /tmp/foo
mulle-sourcetree -e -N list
```
