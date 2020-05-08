Add this to you Sublime installation with "Tools/Build System/New Build System..." and name it
`mulle-sde.sublime-build`:

```
{
   "shell_cmd": "mulle-sde -DNO_COLOR=YES craft",
   "working_dir": "$file_path/..",
   "selector": "source.objc",
   "file_regex": "^../../(..[^:]*):([0-9]+):?([0-9]+)?:? (.*)$",
   "cancel": {"kill": true},
}
```

When you create a syntax error it should then show up in the open file looking like this:

![](https://www.mulle-kybernetik.com/weblog/images/wiki/sublime-screenshot.png)