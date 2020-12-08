There are two ways to add local reference datasets

1. [Manually adding datasets and updating configuration files](#manually-adding-datasets-and-updating-configuration-files)
2. [Using a Data Manager tool](#using-a-data-manager-tool)

### Manually adding datasets and updating configuration files

1. Prepare the reference dataset in advance so that it is easily accessible. This . For tool-specific indexes, you will probably have to install the tool somewhere and run a specific command in order to create the index. 

2. Login as "sysadmin" to the VM containg the local reference CVMFS: `data.usegalaxy.no`  ([Howto?]())

3. Become root and make the CVMFS writable with the following commands
```bash
sudo -s  
cvmfs_server transaction
```

4. Create a new directory (if necessary) and add the data to the CVMFS in the right location under `/cvmfs/data.usegalaxy.no/byhand/`.

```bash
cd /cvmfs/data.usegalaxy.no/byhand/
```
Reference datasets under the "`byhand`" directory are usually organized first by genome build and then by table. E.g. Bowtie indexes for hg19 should be located under "`hg19/bowtie_index/`". Whole genome sequences in FASTA format is usually placed in a directory called "`seq`", e.g. "`hg38/seq/`". Create a new directory for the genomebuild and/or table, if needed, and download/copy the reference datasets into this directory.
Note that the data in the local CVMFS will not be version-controlled by Git, but we will make weekly backups of the repository.




### Using a Data Manager tool

Lorem ipsum
 