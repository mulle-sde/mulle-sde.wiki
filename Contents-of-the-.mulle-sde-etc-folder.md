   
File            | Editable | Description
----------------|----------|-------------------------------------
`projectname`   | YES      | The name of the project as determined by `init`. It's maybe better to override this with the environment variable `PROJECT_NAME`, but then maybe not.
`projecttype`   | NO       | The project type as given to `init`. 
`mulle-sde`     | NO       | The mulle-sde version used when the project was created. Might come into use, when making big version jumps.
`extensions`    | YES      | The commandline given to `init`. This will be used for upgrading. Changing this will result in different extensions being installed.
`version`       | NO       | A folder that contains the versions of the installed extensions.


Otherwise `etc` is a user writable "safe" folder, to override folders in the `share` folder.
