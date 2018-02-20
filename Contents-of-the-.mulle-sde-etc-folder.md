   
File            | Editable | Description
----------------|----------|-------------------------------------
`extensions`    | YES      | Parts of the commandline given to `init`. This will be used for upgrading. Editing this will result in different extensions being installed on upgrade.
`mulle-sde`     | NO       | The mulle-sde version used when the project was created. Might come into use, when making big version jumps.
`projectname`   | YES      | The name of the project as determined by `init`. It's maybe better to override this with the environment variable `PROJECT_NAME`, but then maybe not.
`projecttype`   | NO       | The project type as given to `init`. 
`version`       | NO       | A folder that contains the versions of the installed extensions.


Otherwise `etc` is a user writable "safe" folder, to override folders in the `share` folder.
