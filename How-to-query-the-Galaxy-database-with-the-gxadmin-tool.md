[gxadmin](https://github.com/galaxyproject/gxadmin?tab=readme-ov-file#gxadmin-make-galaxy-administration-magical-) is a command line tool for Galaxy administrators to run common queries against the Postgres database. It additionally includes some code for managing Galaxy and associated features, and other utilities. A tutorial can be found [here](https://training.galaxyproject.org/training-material/topics/admin/tutorials/gxadmin/tutorial.html).

The run the tool, login as the "sysadmin" user on the main node and set some necessary environment variables by sourcing the following script (located in `/home/sysadmin`) 

```bash
source gxadmin_env.sh
```
All commands are on the following format:

```bash
gxadmin <command> <subcommand> [arguments]
```
You can see a list of the available commands if you simply run `gxadmin` without any additional arguments. Run `gxadmin <command>` to see the available subcommands for a specific command. `gxadmin <command> <subcommand> --help` will give more detailed instructions for a specific subcommand

|Command|Explanation                   | 
|-----|--------------------------------|
|query|Run queries against the database. Use `tsvquery`, `csvquery` or `jsonquery` instead to return results in TAB-separated, comma-separated or JSON format.|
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

You can specify your own queries by adding them as functions to the file `/home/sysadmin/.config/gxadmin-local.sh`. The function names must be prefixed with `local_` and if the function represents a database query, this prefix must be followed by `query-`, e.g. `local_query-my-own-statistic`. The query can then be run with the `local` command:

```bash
gxadmin local query-my-own-statistic [arguments]
```

Additional arguments can be referenced in the BASH function as $1, $2, etc.

Currently, the following local queries have been defined:

* `query-monthly-jobs-in-error [year]`
* `query-users-active-jobs <start date> <end date>`

Use these as examples to write your own new queries. You can also find inspiration from the built-in queries, which are defined in `/usr/local/bin/gxadmin`.

> [!WARNING]  
> The `EOF` terminator at the end of a [HereDoc](https://linuxize.com/post/bash-heredoc/) block must _not be indented by spaces_, or else BASH will complain. Indention by TABs is allowed, since they will be stripped as per the minus sign at the end of the `<<-` operator. So, if you copy-paste an existing query to make a new one, make sure the TABs have not been converted to spaces, or you will get an error when trying to run the query.
