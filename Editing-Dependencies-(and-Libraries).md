Dependencies and libraries are managed via the "sourcetree" `config` file. 

To display the contents of the file, there is an whole array of options. Usually you would say `mulle-sde dependency list` or `mulle-sde library list`. But you could also say `mulle-sourcetree list` to see both dependencies and libraries. By default you will see only the current level of your sourcetree. Use the `-r` option, to get a complete overview. 

The information of your project (not recursively though) can also be viewed in other formats:

### As the native format

The native format is "german" [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) with semicolons, instead of commas and no quoting.

``` bash
cat .mulle/{share,etc}/sourcetree/config"
```

### As CSV (SQL)

With `mulle-sourcetree-export-csv` you can get a CSV that is easily parseable by spreadsheet editors. You can make changes in the editor and then run `mulle-sourcetree-import-csv` to apply the changes. The convenience script `mulle-sourcetree-edit` does this cycle for you.

If you import the CSV into a sqlite database, you could use SQL to manage the data. You could then use `mulle-sourcetree-import-sqlite` to recreate the sourcetree. 

### As JSON

The output of `mulle-sourcetree-export-json` is quite readable and a nice way to get a overview about all the details. After changes use `mulle-sourcetree-import-json` to update the sourcetree. 



