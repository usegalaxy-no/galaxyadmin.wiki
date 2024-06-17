[gxadmin](https://github.com/galaxyproject/gxadmin) is a command line tool for Galaxy administrators to run common queries against the Postgres database. It additionally includes some code for managing Galaxy and associated features, and other utilities. A tutorial can be found [here](https://training.galaxyproject.org/training-material/topics/admin/tutorials/gxadmin/tutorial.html).

The run the tool, login as the "sysadmin" user on the main node and set some necessary environment variables by sourcing the following script (located in `/home/sysadmin`) 

```bash
source gxadmin_env.sh
```
All commands are on the following format

```bash
gxadmin <command> <subcommand> [arguments]
```
You can see a list of the available commands if you simply run `gxadmin` without any additional arguments. Run `gxadmin <command>` to see the available subcommands for a specific command. `gxadmin <command> <subcommand> --help` will give more detailed instructions for a specific subcommand.

|Command|Explanation                   | 
|-----|--------------------------------|
|query|Run queries against the database. Use `tsvquery` or `csvquery` instead to return results in TAB- or comma-separated format.|
|local|Run user-defined queries against the database|
|report|Queries which return more complex and structured markdown reports|
|mutate|DB Mutations. These are like queries, except they mutate the database. All other queries are read-only. CSV/TSV queries are NOT available|
|server|Various overall statistics|
|config|Access Galaxy configuration and other assorted things|
|galaxy|Miscellaneous galaxy administration related commands like a cleanup wrapper|
|uwsgi|Galaxy Handler/Zergling management (SystemD only)|
|meta|More miscellaneous commands, and a built-in updating function.|
|filter|Some text filtering and processing commands|

For example, to see how many jobs have been run each month, use the following `query` command: 

```bash
gxadmin query monthly-jobs [year]
```

You can specify your own queries by adding them to the file `/home/sysadmin/.config/gxadmin-local.sh`. 
