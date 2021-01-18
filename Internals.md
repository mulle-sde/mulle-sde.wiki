## What cmake does

In [package management with cmake](Package-management-with-cmake) it is 
explaineds, how dependencies are transparently added and removed from a
project. No need for the user to touch any cmake files. This segues
in neatly with the next topic "What reflect does..." 


## What reflect does

`mulle-sde reflect` takes information from `config` and the project file
systems and updates the `reflect` folders:

![pix/reflect.png](pix/reflect.png)

##  What craft does

You can see how dependencies are fetched from the internet, deposited into
`stash`, built into `kitchen` and finally installed into `dependency`:

![pix/craft.png](pix/craft.png)

