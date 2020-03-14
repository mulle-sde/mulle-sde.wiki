> Currently just a collection of thoughts...

1. A subproject is like a dependency that is "built in". It also produces a static library that is placed into "dependency"
2. A subproject therefore can also contain a mulle-sde project.
3. It is assumed that the subproject is not shared with other projects.
4. A subproject can be moved outside of its project and built standalone but you need to `mulle-sourcetree reset` the database.
5. Since the subproject builds it own static library, the sources of the static library must be ignored in the main project. `mulle-sde` should maintain an ignore patternfile for subprojects.
6. Therefore `mulle-sde reflect` must start a subprojects `mulle-sde reflect` if it is under mulle-sde control.
7. Since the mulle-sourcetree database in the subproject is from the main project (**explain why this is neccesary**) it must only be updated by the main project. Otherwise: 😢

## Open Questions

Q: Does a subproject need to be a mulle-sde project ?

C: I think it makes things easier and what is the advantage of sticking foreign projects inside it ?
