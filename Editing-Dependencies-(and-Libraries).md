Dependencies and libraries are managed via the "sourcetree" `config` file. The sourcetree is like `git submodules` or `npm install` on steroids.

To display the contents of the file, there is an whole array of options. Usually you would say `mulle-sde dependency list` or `mulle-sde library list`. But you could also say `mulle-sourcetree list` to see both dependencies and libraries. By default you will see only the current level of your sourcetree. Use the `-r` option, to get a complete overview. 

The information of your project (not recursively though) can also be viewed in other formats:

### As the native format

The native format is "german" [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) with semicolons, instead of commas and no quoting.

``` bash
cat .mulle/{share,etc}/sourcetree/config"
```

### As CSV (SQL)

With `mulle-sourcetree-export-csv` you can get a CSV that is easily parseable by spreadsheet editors. You can make changes in the editor and then run `mulle-sourcetree-import-csv` to apply the changes. The convenience script `mulle-sourcetree-edit` does this cycle for you.

If you import the CSV into a sqlite database, you could use SQL to manage the data. You could then use `mulle-sourcetree-import-sqlite` to recreate the sourcetree. 

### As JSON

The output of `mulle-sourcetree-export-json` is quite readable and a nice way to get a overview about all the details. After changes use `mulle-sourcetree-import-json` to update the sourcetree. 

### An example

Here is an example from [MulleObjCMathFoundation](//github.com/MulleFoundation/MulleObjCMathFoundation) in JSON:

``` json
[
   {
      "address":      "math",
      "marks":        "no-all-load,no-build,no-cmake-inherit,no-delete,no-dependency,no-fs,no-import,no-platform-windows,no-share,no-update",
      "userinfo":     {
                          "aliases": "m"
                      },
      "nodetype":     "none",
      "uuid":         "D8EEFBC1-C5F7-434D-881E-F5D620BC0B21"
   },
   {
      "address":      "MulleObjCValueFoundation",
      "branch":       "${MULLE_OBJC_VALUE_FOUNDATION_BRANCH}",
      "marks":        "no-singlephase",
      "tag":          "${MULLE_OBJC_VALUE_FOUNDATION_TAG:-latest}",
      "nodetype":     "${MULLE_OBJC_VALUE_FOUNDATION_NODETYPE:-tar}",
      "url":          "${MULLE_OBJC_VALUE_FOUNDATION_URL:-https://github.com/MulleFoundation/MulleObjCValueFoundation/archive/${MULLE_TAG}.tar.gz}",
      "uuid":         "56B2CBA6-7880-4D6F-ABF8-B7C4E0EFFE7F"
   },
   {
      "address":      "mulle-objc-list",
      "branch":       "${MULLE__OBJC__LIST_BRANCH}",
      "marks":        "no-all-load,no-bequeath,no-cmake-inherit,no-header,no-link",
      "tag":          "${MULLE__OBJC__LIST_TAG:-latest}",
      "nodetype":     "${MULLE__OBJC__LIST_NODETYPE:-tar}",
      "url":          "${MULLE__OBJC__LIST_URL:-https://github.com/mulle-objc/mulle-objc-list/archive/${MULLE_TAG}.tar.gz}",
      "uuid":         "66850869-503F-44E5-960A-9C78C22B4948"
   }
]
```

### "math"

The `"address"` gives the default name of the library and the `"nodetype"` and `"marks"` discern this as library and not a dependency. The `"nodetype"` `none` is required for a library, as it is outside of the sourcetree management. It will not be fetched, compiled or deleted, which also spelled out with the marks `no-build,no-cmake-inherit,no-delete,no-dependency,no-fs,no-share,no-update` marks. The `no-all-load,no-import` marks distinguish is a C library and not an Objective-C library . The `no-platform-windows` mark avoids header inclusion and linkage on the windows platform, where it is not needed. `"userinfo"` is a dictionary (hashtable) that contains the entry "`aliases`". Aliases are synonyms used for searching the library. The math library is actually to be found as `libm.a` and not `libmath.a`. 


### "MulleObjCValueFoundation"

"MulleObjCValueFoundation" is a dependency that builds a library. It needs to fetched from "`url`" and placed into "`address`". "`branch`" and "`tag`" can be used for git repositories. There is a way though that archives can also use "`tag`" and this is what is done in the "`url`". The value can be replaced by a environment variable (which is usually unset). `MULLE_TAG` is the variable expanded value of "`tag`". The "`marks`" can be empty for an Objective-C dependency. If it uses `mulle-sde`, you can specify `no-singlephase` for improved parallelism during builds. The `"nodetype"` `tar` is for fetching compressed or uncompressed tar archives.

### "mulle-objc-list"

"mulle-objc-list" is a dependency that builds a tool for use in building the project "MulleObjCMathFoundation". As no attempt should be made to link against "libmulle-objc-list.a" `no-link` is given in the "marks" and `no-header` prevents the inclusion of "<mulle-objc-list/mulle-objc-list.h>". As "mulle-objc-list" is just used for the local build process "no-bequeath" is given. This instructs users of "MulleObjCMathFoundation" as a dependency itself, to ignore this entry.

This graphic shows how the marks of "math" affect various components of the mulle-sde
system.

!["math" marks](pix/marks.svg)

See [mulle-sourcetree](//github.com/mulle-sde/mulle-sourcetree) for more
detailed information about marks and nodetype.




