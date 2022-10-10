# Overview
The [Ansible playbook](https://github.com/usegalaxy-no/infrastructure-playbook) used to set up the UseGalaxy.no infrastructure was inspired by the [UseGalaxy.eu playbook](https://github.com/usegalaxy-eu/infrastructure-playbook), but our repository is not a fork of the European playbook. Rather, our playbooks were written from scratch based on lessons learned at the [Galaxy Admin Training](https://github.com/galaxyproject/admin-training/tree/2020-barcelona) course in Barcelona 2020.

The playbooks can be found under the [`env`](https://github.com/usegalaxy-no/infrastructure-playbook/tree/master/env) directory in the [repository](https://github.com/usegalaxy-no/infrastructure-playbook). There are separate playbooks for the production stack in [`env/main`](https://github.com/usegalaxy-no/infrastructure-playbook/tree/master/env/main) and the test stack in [`env/test`](https://github.com/usegalaxy-no/infrastructure-playbook/tree/master/env/test). However, most of the files are common for the two setups and are just symlinks to files residing under [`env/common`](https://github.com/usegalaxy-no/infrastructure-playbook/tree/master/env/common). 

The execute a playbook, either enter the `env/main` directory (for production) or `env/test` directory (for test) and run the playbook from there. This will then run the playbooks against either the production servers listed in the [`env/main/hosts`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/main/hosts) file or the test servers in [`env/test/hosts`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/test/hosts). You will also need our _ansible vault_ password which should be saved to a file named `vault_password` inside the directory. Ask another admin if you don't have the password already.

## Hosts
The UseGalaxy.no services are split across multiple nodes with different roles. The original production setup consisted of 3 VMs (Main, Database and Compute) created on a hypervisor running on hardware that we purchased specifically for this purpose (located at UiB). Additional nodes from NREC were later added. The test stack is almost identical to the production stack, but it only runs on NREC VMs (usually with smaller capacity) and the domain names are on the form `*.test.usegalaxy.no`.

| Node | Domain name | 
| ---- | -------------- |
| Main | **`usegalaxy.no`** |
| Database | **`db.usegalaxy.no`** |
| Compute | **`slurm.usegalaxy.no`** + `nrec2.usegalaxy.no`
| Dynamic compute | `eccN.usegalaxy.no` <sub><sup>(_N_ is a number between 1 and 6?)</sup></sub>|
| Squid proxies | `cvmfsproxy01.usegalaxy.no` and `cvmfsproxy02.usegalaxy.no` |

## Playbooks

| Playbook     | Description                                  | Code |
| ------------ | -------------------------------------------- | ---- |
| [galaxy.yml](#galaxyyml)     | Sets up Galaxy itself and some other services on the Main node | [galaxy.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/galaxy.yml)  |
| [database.yml](#databaseyml) | Sets up Postgres and some other services on the Database node | [database.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/database.yml) |
| [system.yml](#systemyml)     | General boot strapping of all servers        | [system.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/system.yml) |


### Requirements

All the Ansible _roles_ required by the playbooks should already be included in the repository, but if you get complaints about missing roles or undefined variables when running the playbook, you can try to reinstall them by running the following command inside either `env/main` or `env/test`.
```bash
ansible-galaxy install -r requirements.yml
```

If you get complaints about missing _modules_ when running a playbook, you may have to install some Python dependencies by running the following command in the repository's root directory. (You can create a virtual environment to install the modules in if you want.)
```bash
pip install -r requirements.txt
```

# galaxy.yml 

# database.yml

# system.yml

