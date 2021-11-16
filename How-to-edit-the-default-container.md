Which Singularity container a tool will run in is determined by its dependency requirements. If a tool wrapper specifies no package dependencies in its `<requirements>` block, the tool will run in a _default container_. The location of the default Singularity container is defined with the `singularity_default_container_id` setting in the [destination_specifications.yaml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/files/galaxy/dynamic_rules/usegalaxy/destination_specifications.yaml#L45) configuration file. 

The default container is built by the Ansible playbook. The build command can be found in this [`build.sh`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/files/galaxy/mulled/default-container/build.sh) script file, and the build is based on [this "definition file"](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/files/galaxy/mulled/default-container/galaxy-python.def). The build script will use PIP to install several packages from [PYPI](https://pypi.org/) and [wheels.galaxyproject.org](https://wheels.galaxyproject.org/simple). The packages to include are listed in this [`requirements.txt`]() file.


So, to install more (python) packages in the default container, just add them to the requirements.txt file in the playbook and run the playbook again.

The relevant files from the playbook are also available in the home directory of sysadmin on usegalaxy.no (although not necessarily the same versions as in the playbook), so you can play around with the “requirements.txt” file and “build.sh” script there to create the container image file in the same directory. Then you can run commands inside this container with

```bash
singularity exec galaxy-python.sif <command> 
```