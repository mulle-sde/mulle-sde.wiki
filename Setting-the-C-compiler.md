Conventionally you set the C-compiler with the `CC` environment variable, and then assume/hope that every build tool you are using will respect this setting.

This will work in mulle-sde as well, but with some caveats.

#### Place CC in the environment

mulle-sde keeps the environment in various scopes. For some projects it will be clear, that you only want to use
mulle-clang, so you could say `mulle-sde environment --global set CC mulle-clang`. This would be picked up by the
project and all dependencies. 

If you don't want to see this on macOS, you would still do the global setting as fallback, but would modify the
OS specific setting: `mulle-sde environment --os-darwin set CC ""`

These setting will percolate down to all dependencies during a build. But they won't be inherited by projects
that use your project as a dependency.

#### Set CC on a per project basis

If you want your project to build with a special CC, but not it's dependencies, you use `mulle-sde definition set CC mulle-clang`. Again you can scope this with `mulle-sde definition --os-darwin set CC ""`.

This setting will not affect dependencies, but it _will_ be bequeathed to other projects. 

#### Set CC for a dependency

For a dependency that you want to build with a special compiler, you use a craftinfo. Let's assume the dependency is called "foo".

If you want a single project to build with a special CC, but not it's dependencies, you use `mulle-sde craftinfo set foo CC mulle-clang`. Again you can scope this with `mulle-sde craftinfo --os-darwin set foo CC "mulle-clang"`.

This setting will be bequeathed to other projects. Currently there is no way to override such a inherited setting from one of your dependencies.




 