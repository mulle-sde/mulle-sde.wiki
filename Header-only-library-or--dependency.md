> Addendum: Check the --headeronly option of `mulle-sde add`

A header-only library or dependency is a collection of headers with no linkable library.
The dependency therefore needs the special *mark* `no-link` to suppress any attempts to find such a library file:

```
mulle-sde dependency mark <url> no-link
```

> This should be valid for all languages and extensions, that support the `no-link` mark.

## It's just a single file!

OK, OK just get the URL of the raw single file like f.e. `https://raw.githubusercontent.com/mulle-objc/MulleObjC/release/src/ns_objc_type.h`. Place it in your `${PROJECT_SOURCE_DIR}` like it was yours:

```
mulle-sde dependency add --embedded \
                         --nodetype file \
                         --address "${PROJECT_SOURCE_DIR:-src}/my-type-now.h" \
                         https://raw.githubusercontent.com/mulle-objc/MulleObjC/release/src/ns_objc_type.h
```
