**mulle-sde** comes with an extension, to create an extension. And **mulle-sde** can tell
you how to use it:

```
mulle-sde extension usage mulle-sde/extension-developer
```

If you create an extension project with *init*, you will get a lot of template files that contain more developer information.

## Golden Rule

An optimal mulle-sde project can be distributed without the '.mulle-env' and '.mulle-sde' folder and still be compiled (without mulle-sde). This means that all build relevant files like cmake files should be outside of those folders. That all environment settings would be lost in such a case, is unavoidable.

## Common pitfalls

1. A meta extension installs the runtime extension after the buildtool extension
2. The runtime extension writes buildtool files or vice versa

> Memo to self: Resist the itch to replace `mulle-craft` with **make** or some other tool.
> Rather write a *buildtool* extension to create Makefiles and write a
> **mulle-craft** plugin to let it deal with Makefiles.

