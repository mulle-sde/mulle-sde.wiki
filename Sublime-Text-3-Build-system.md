This is a [Sublime Text 3 build system](https://www.sublimetext.com/docs/3/build_systems.html) definition for mulle-sde projects:

```
{
   "shell_cmd": "PATH=\"$project_path/.mulle/var/.env/bin:\\$PATH\" NO_COLOR=YES mulle-sde -f craft",
   "working_dir": "$project_path",
   "selector": "source.objc",
   "keyfiles": [ ".mulle", ".mulle/share/sde/extensions" ],
   "file_regex": "^[./]*(..[^:]*):([0-9]+):?([0-9]+)?:? (.*)$",
   "cancel": {"kill": true}
}
```

Diagnostics regular expression `file_regex` check with expression editor: [File_regex](https://regex101.com/r/eC8eU4/36).

