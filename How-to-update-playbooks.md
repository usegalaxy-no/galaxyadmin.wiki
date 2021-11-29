This page describes how to make changes to the Ansible playbooks for the UseGalaxy.no infrastructure. A separate page describes how to [run the playbooks](How-to-run-Ansible-playbooks)
See the [last part of this page](How-to-update-playbooks#examples) for concrete examples.



---
The playbooks are stored in a [GitHub repository](https://github.com/usegalaxy-no/infrastructure-playbook). You should clone this repo to your _local computer_ and make the changes there. (You don't have to login to UseGalaxy.no).

```bash
git clone https://github.com/usegalaxy-no/infrastructure-playbook 
```
If you already have a clone of the repository, you can just run `git pull` to get the latest changes.

Next, change into either the `infrastructure-playbook/env/test` or `infrastructure-playbook/env/main` directory depending on whether you want to run the playbooks on the test servers or the production servers. 

```bash
cd infrastructure-playbook/env/test
```

### Adding secret content

Lorem ipsum

# Examples
## Changing configurations in "config/galaxy.yml"

## Adding new web content

## Adding new web content

To learn how to update the playbooks, have a look at some practical examples here: 

- [How to upgrade Galaxy to a new release](How-to-upgrade-Galaxy-to-a-new-release)
- [How to grant a new Galaxy Admin SSH access to the servers](How-to-grant-SSH-access-to-the-servers) 
- [How to update the playbooks to grant a Galaxy user access to the Admin page in Galaxy](How-to-grant-galaxy-web-admin-access)