
Let's design a very bare-bones **mulle-sde** on paper.  

## My problem, that mulle-sde should solve

I have a C executable that links against three C libraries. These libraries are a mix of third party stuff and my own. I want my project to be easily buildable by other people on as many platforms as possible. 

### Make a list of libraries involved

Luckily there are only three, it's `libcoolshit`, `libfrobnicate` and `pthreads`. [Pthreads](https://en.wikipedia.org/wiki/POSIX_Threads) is a system library, `libcoolshit` is some open-source stuff on Github, and `libfrobnicate` is my own. 

So I make a list:

```
https://github.com/mulle-nat/libfrobnicate.git  # doesn't exist yet, I worry later
https://github.com/cool-org/libcoolshit.git
pthreads
```

and I store it somewhere. Hm, let's write a little tool for this called **mulle-sourcetree**. It manages my list of libraries.

### Get the libraries

So I need two `git clone` statements. I put them into a small shell script so I don't have to type them ever again. Or.. since mulle-sourcetree has the list already I could just let it do the fetching for me. 

As to not overburden mulle-sourcetree with that aspect I write a tool **mulle-fetch** that does the actual [git](https://git-scm.com/) call, when presented with an URL. As `libfrobnicate.git` doesn't exist yet on github, mulle-fetch will have to find the local repository instead somehow. 

### Compile the libraries

At this point I have `libcoolshit` and `libfrobnicate` checked out. `libcoolshit` uses [autoconf](//www.gnu.org/software/autoconf/autoconf.html), which is an endless source of bewilderment to me, as you sometimes just run `./configure ; make` and sometimes you have to run various autoconf tools beforehand. But it is detectable how to do this, so let write a script to make it easy: **mulle-make**. 

I step into `libcoolshit` and run mulle-make and then into `libfrobnicate` and [cmake](//cmake.org) and [ninja](https://ninja-build.org/) it. No, wait a second... let mulle-make do cmake/ninja too.

### Compiled the libraries, now what ?

My executable needs to include the headers of `libcoolshit` and `libfrobnicate`. 

Generally I would prefer just one search path for both. Like a `/usr/local` just for my project, where both libraries and their headers reside. 

> I call these libraries dependencies. It sounds a bit like a health risk, which is exactly what a third party library is to a project. :)

I re-run mulle-make and tell it to install the product files into `dependency`. With autoconf that would be `./configure --prefix "$PWD/dependency" ; make install`.

So now my project just needs to do `-I./dependency/include` and `-L./dependency/lib`. Say what? `libcoolshit` actually installed into `dependency/usr/local/include` instead? Let's write a script **mulle-dispense** to correct that.

### Build the project and done!

Everything is now in place so that I can build my project. It's cmake based, so I can just go `mkdir build ; cd build ; cmake .. ; make ; cd ..`. Or... hmm I could just use **mulle-make**. And done!


## This could be more convenient though

If I gave my project source with the mulle-sourcetree list and my tools to a friend, he would still have to be told how to invoke **mulle-make**, **mulle-dispense**, **mulle-sourcetree** in the right order. 

The solution is another abstraction called **mulle-craft**, which can perform all the above steps. So that is just one command to know instead of three. It's starting to look quite convenient for the person just building the project. 

Me though. I have to know the mulle-sourcetree command set and the mulle-craft command set, so it'd be nicer for me to wrap this up into a single command set similar how `git` does it. That's where **mulle-sde** comes into play as it's the frontend for all tools. 

> This text was very specific with regards to the tools used like git or cmake. It's 
> up to reader to imagine, that **mulle-sde** is more general in principle.

[Continue](What-does-the-other-stuff-do-%3F)