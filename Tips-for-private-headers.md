>In mulle-sde library projects the public headers are placed into `include/<projectname>` 
> but the private headers end up in `include/<projectname>private/`. Though a clean 
> separation, it leads to problems when those headers include other headers.
 
## Do not `#include` or `#import` any headers in your private headers.

If you adhere to this convention with respect to publishing header files, your life becomes much easier.

Why ?

Consider that when you use the *c* and *cmake* extensions of mulle-sde-developer, your private header files will be place into `../include/<library>/private/<header>.h`.

You can not include sibling project headers with \"\" anymore, since they are now in a directory above and the search-path for headers is now different. Using \<\> during project build is awkward and ugly and also not safe with respect to search-path.

* No rule without exception

It is OK to include another sibling private header with \"\".

Memo: This may be outdated soon