## How to specify CPU and memory requirements for a tool
You can configure the amount of memory and cores each tool is allotted in the file `/srv/galaxy/dynamic_rules/usegalaxy/tool_destinations.yaml` (and also add them to our Ansible playbook). Changes require a restart of the Galaxy server with `sudo systemctl restart galaxy`.

### How to force a tool to run on a specific compute node
This is not possible at the moment...
