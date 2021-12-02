Which Singularity container a tool will run in is determined by its dependency requirements. If a tool wrapper specifies no package dependencies in its `<requirements>` block, the tool will run in a _default container_. The location of the default Singularity container is defined with the `singularity_default_container_id` setting in the [destination_specifications.yaml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/files/galaxy/dynamic_rules/usegalaxy/destination_specifications.yaml#L45) configuration file (currently the default container is `/srv/galaxy/containers/galaxy-python.sif`). 

The default container is built by the Ansible playbook<sup>[1](#notyet)</sup>. The build command can be found in this [`build.sh`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/files/galaxy/mulled/default-container/build.sh) script file, and the build is based on the "definition file" [`galaxy-python.def`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/files/galaxy/mulled/default-container/galaxy-python.def). The build script will use PIP to install several packages from [PYPI](https://pypi.org/) and [wheels.galaxyproject.org](https://wheels.galaxyproject.org/simple). The packages to include are listed in the [`requirements.txt`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/files/galaxy/mulled/default-container/requirements.txt) file.

So, to install more (python) packages in the default container, just [add](How-to-update-playbooks) them to the [`requirements.txt`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/files/galaxy/mulled/default-container/requirements.txt) file in the playbook and run the playbook again<sup>[1](#notyet)</sup>. If you want to install stuff in the container that is not available in PIP or wheels.galaxyproject.org, you can install these "manually" by adding code to the `%post` block of the [`galaxy-python.def`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/files/galaxy/mulled/default-container/galaxy-python.def) file.

### Testing first
The relevant files to build the default container from the playbook are also available in the home directory of the "sysadmin" user on UseGalaxy.no (although not necessarily the exact same versions as in the current playbook), so you can play around with the “requirements.txt” file and “build.sh” script there to create the container image file in the same directory. Then you can try to run commands inside this container with

```bash
singularity exec galaxy-python.sif <command> 
```

<a name="notyet">Not yet</a>: But soon? https://github.com/usegalaxy-no/infrastructure-playbook/issues/63
