## Background
Galaxy tools can access shared reference datasets that are described in _Data Tables_. A data table can be specific to a single tool or be used by several tools. For instance, the data tables "`all_fasta`" and "`gene_annotations`" contain, respectively, full genome sequences in FASTA format and feature annotations in GFF/GTF format, and they are both used by many different tools. On the other hand, the table "`bowtie2_indexes`" contains index-files that are specific to the Bowtie2 tool. The contents of a data table are described in _location files_ (or ".loc"-files), which usually provide the _identifier_, _name_ and _genome build_ for each dataset in addition to the full _path_ pointing to the location where the dataset can be found. Usually, a data table is made up of multiple location files that are merged together into a single table. If you have access to the Admin page in Galaxy, you can click on "Data Tables" in the left panel to see an overview of all registered data tables and the corresponding loc-files they are made up of. If you click on the name of a table in the left-most column you can also see the full contents of the table.

On UseGalaxy.no, we have two repositores with reference datasets that are shared via CVMFS. The first, located in the directory "`/cvmfs/data.galaxyproject.org/`" is prepared and maintained by the greater Galaxy community. The second, located in "`/cvmfs/data.usegalaxy.no/`" is a local repository maintained by Elixir Norway to host reference datasets that we have prepared ourselves.

## Adding new datasets to the local repository

There are two ways to add new reference datasets to our local CVMFS repository

1. [Manually adding datasets and updating configuration files](#manually-adding-datasets-and-updating-configuration-files)
2. [Using a Data Manager tool](#using-a-data-manager-tool)

### Manually adding datasets and updating configuration files

1. Prepare the reference dataset in advance so that it is easily accessible. This could simply mean finding the URL for a reference dataset online or optionally downloading it. For tool-specific indexes, you will probably have to install the tool somewhere yourself and run a specific command in order to create the index file(s).

2. Login as "sysadmin" to the VM containg the local reference CVMFS ([Howto?]()). 
The name of the VM is `data.usegalaxy.no` for the production server and `data.test.usegalaxy.no` for the test server.

3. Become _root_ and make the CVMFS repository writable with the following commands
```bash
sudo -s  
cvmfs_server transaction
```

4. Create a new directory (if necessary) and add the data to the CVMFS in the right location

```bash
cd /cvmfs/data.usegalaxy.no/byhand/
```
(On the test server use `"cd /cvmfs/data.test.usegalaxy.no/byhand/"`).

Reference datasets under the `"byhand"` directory are usually organized first by genome build and then by data table. E.g. Bowtie indexes for hg19 should be located under `"hg19/bowtie_index/"`. Whole genome sequences in FASTA format is usually placed in a directory called `"seq"`, e.g. `"hg38/seq/"`. Create a new directory for the genomebuild and/or table, if needed, and download/copy the reference dataset file(s) into this directory.
Note that the data in the local CVMFS will not be version-controlled by Git, but we will make weekly backups of the repository.

5. Next, you must add a new entry for the reference dataset in the _location file_ for the data table
The contents (or ".loc"-files)

### Using a Data Manager tool

Lorem ipsum
 