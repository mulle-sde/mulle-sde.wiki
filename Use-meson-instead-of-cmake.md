**mulle-craft** already understands meson. But there is no extension in **mulle-sde** yet, to create a **meson** Makefile. The complication is, that meson doesn't understand "include". So the meson file has to be a concatenation of various parts into one single file. 

So you have to write an extension do do that. 

