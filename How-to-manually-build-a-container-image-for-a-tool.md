**Note**: Before you start building your own container for a tool, it could be wise to check if a suitable container already exists in some public repository, such as [BioContainers](https://biocontainers.pro)

# Building a container image with Planemo
If the container building step fails in Galaxy, you can try to build the container manually from scratch. The most convenient way to do this is with the help of [Planemo](https://planemo.readthedocs.io/en/latest/). If you have Docker (and Docker access) on your own machine, you can install Planemo there, but Planemo has also been installed in the home directory of the SysAdmin user on `test.usegalaxy.no`:

```bash
ssh sysadmin@test.usegalaxy.no

cd planemo
source .venv/bin/activate
```
Obtain the XML tool wrapper file for the tool and execute the following command to create a docker image based on the `<requirements>` listed in the wrapper. 

```bash
planemo mull <toolwrapper.xml>
```

Note thay you may have to run this command (and other Docker commands below) as "sudo", at least if you are sysadmin on test.usegalaxy.no. (E.g. `sudo /home/sysadmin/planemo/.venv/bin/planemo mull <toolwrapper.xml>`)

If some of the required packages are in non-standard Conda channels, such as e.g. HCC, you can use the `--conda_channels` option to explicitly list them:

```bash
planemo mull --conda_channels "HCC,iuc,bioconda,conda-forge,defaults" <toolwrapper.xml>
```

The `planemo mull` command will create the Docker image and place it somewhere on your machine. You can find the name ("IMAGE ID") of the image by running:

```bash
docker image list
```
To convert the Docker image to a Singularity image, you first have to export the Docker image to a tarball file:

```bash
docker save <imageID> -o dockerimagefile.tar
```
Then you can run the following command to convert it to a Singularity image file (assuming you have Singularity installed also)

```bash
singularity build <singularityImageName> docker-archive://dockerimagefile.tar
```

Give the Singularity image file the [proper name expected by Galaxy](How-to-find-the-container-for-a-particular-tool#1-finding-the-container-name-from-the-biocontainers-web-site) and place it in the directory `/srv/galaxy/containers/singularity/mulled/`. Remember to also the change the owner and group of the file to "galaxy" (with "chown" and "chgrp" commands).

You can manually check that the container works by running the tool command inside it. You can find the tool command from the tool wrapper. 
```bash
singularity exec /path/to/container/image <command>
```

### Tips
* If the container is not built properly, try specifying the `--conda_channels` in a different order. Sometimes, a package may be broken in one channel but work in another. For instance, the GnuPlot package from the "conda-forge" does not include the needed "libGL.so.1" file, but the GnuPlot package from BioConda works.