This is a [Sublime Text 3 build system](https://www.sublimetext.com/docs/3/build_systems.html) definition if you have multiple projects in the same workspace:

```
{
   "shell_cmd": "MULLE_NO_COLOR=YES mulle-sde craft",
   "file_regex": "(?>^\\.\\.\\/\\.\\.\\/)?(.+[^:]):(\\d+):(\\d+): (?:fatal )?((?:error|warning): .+)$",
   "path": "${project_path}/dependency/Debug/bin:${project_path}/dependency/bin;$PATH"
   "keyfiles": ".mulle/share/sde/extension",
   "working_dir": "${file_path:${folder}}"
}
```

If you only have one project:


```
{
   "shell_cmd": "MULLE_NO_COLOR=YES mulle-sde craft",
   "file_regex": "(?>^\\.\\.\\/\\.\\.\\/)?(.+[^:]):(\\d+):(\\d+): (?:fatal )?((?:error|warning): .+)$",
   "path": "${project_path}/dependency/Debug/bin:${project_path}/dependency/bin;$PATH"
   "keyfiles": ".mulle/share/sde/extension",
   "working_dir": "${project_path:${folder}}"
}
```

Diagnostics regular expression `file_regex` check with expression editor: [File_regex](https://regex101.com/r/eC8eU4/36).

