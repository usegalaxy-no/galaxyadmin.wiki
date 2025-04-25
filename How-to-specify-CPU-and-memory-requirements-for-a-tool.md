You can configure the amount of memory and cores each tool is allotted in the file `/srv/galaxy/dynamic_rules/usegalaxy/tool_destinations.yaml`. (Remember to also update the [corresponding file in our Ansible playbook](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/files/galaxy/dynamic_rules/usegalaxy/tool_destinations.yaml)). Changes require a [restart of the Galaxy server](https://github.com/usegalaxy-no/galaxyadmin/wiki/How-to-restart-Galaxy).

### How to force a tool to run on a specific compute node
This is not possible at the moment...

### How to force a tool to run on the "local" node
If you are having trouble running a tool on the Slurm cluster nodes, you can force it to run on the "main" node instead, i.e. the same VM that runs Galaxy itself. Note that this is not usually recommended, since it will steal resources from the other services running on that VM.

To configure a tool to run on the local node, edit the file [`/srv/galaxy/dynamic_rules/usegalaxy/tool_destinations.yaml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/files/galaxy/dynamic_rules/usegalaxy/tool_destinations.yaml) and set the "runner" property in the tool's configuration to "local".
```
name_of_tool: { runner: local }
```