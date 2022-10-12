# Contents
* [Overview](#overview)
  * [Hosts](#hosts)
  * [Playbooks](#playbooks)
  * [Requirements](#requirements)

* [Playbooks](#playbooks-1)
  * [galaxy.yml](#galaxyyml)
    * [Galaxy](#galaxy)
       * [NeLS Galaxy customizations](#nels-galaxy-customizations)
       * [Galaxy Reports server](#galaxy-reports-server) 
    * [NGINX](#nginx)
       * [SSL settings and certificates](#ssl-settings-and-certificates)
    * [CVMFS](#cvmfs)
  * [database.yml](#databaseyml)
  * [system.yml](#systemyml)
  * [slurm.yml](#slurmyml)
  * [ecc.yml](#eccyml)
  * [cvmfsproxy.yml](#cvmfsproxyyml)
  * [cvmfs-server.yml](#cvmfs-serveryml)
  * [nga.yml](#ngayml)
  * [workflows.yml](#workflowsyml)

# Overview
The [Ansible playbook](https://github.com/usegalaxy-no/infrastructure-playbook) used to set up the UseGalaxy.no infrastructure was inspired by the [UseGalaxy.eu playbook](https://github.com/usegalaxy-eu/infrastructure-playbook), but our repository is not a fork of the European playbook. Rather, our playbooks were written from scratch based on lessons learned at the [Galaxy Admin Training](https://github.com/galaxyproject/admin-training/tree/2020-barcelona) course in Barcelona 2020.

The playbooks can be found under the [`env`](https://github.com/usegalaxy-no/infrastructure-playbook/tree/master/env) directory in the [repository](https://github.com/usegalaxy-no/infrastructure-playbook). There are separate playbooks for the production stack in [`env/main`](https://github.com/usegalaxy-no/infrastructure-playbook/tree/master/env/main) and the test stack in [`env/test`](https://github.com/usegalaxy-no/infrastructure-playbook/tree/master/env/test). However, most of the files are common for the two setups and are just symlinks to files residing under [`env/common`](https://github.com/usegalaxy-no/infrastructure-playbook/tree/master/env/common). 

The execute a playbook, either enter the `env/main` directory (for production) or `env/test` directory (for test) and run the playbook from there. This will then run the playbooks against either the production servers listed in the [`env/main/hosts`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/main/hosts) file or the test servers in [`env/test/hosts`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/test/hosts). You will also need our _ansible vault_ password which should be saved to a file named `vault_password` inside the directory. Ask another admin if you don't have the password already.

## Hosts
The UseGalaxy.no services are split across multiple nodes with different purposes. The original production setup consisted of 3 VMs (Main, Database and Compute) created on a hypervisor running on hardware that we purchased specifically to host the Norwegian Galaxy server (located at UiB). More nodes from NREC were added later to increase the compute capacity. The test stack is almost identical to the production stack, but it only runs on NREC VMs (usually smaller), and the domain names are on the form `*.test.usegalaxy.no`.

| Node | Domain name | Ansible hosts group |
| ---- | -------------- | ---------------- |
| Main | **`usegalaxy.no`** | galaxyserver |
| Database | **`db.usegalaxy.no`** | database |
| Compute | **`slurm.usegalaxy.no`** + `nrec2.usegalaxy.no` | slurm |
| Dynamic compute | `eccN.usegalaxy.no` <sub><sup>(_N_ is a number between 1 and 6?)</sup></sub>| slurm |
| Squid proxies | `cvmfsproxy01.usegalaxy.no` and `cvmfsproxy02.usegalaxy.no` | cvmfsproxy |

## Playbooks

| Playbook     | Description                                  | Code |
| ------------ | -------------------------------------------- | ---- |
| [galaxy.yml](#galaxyyml)     | Sets up Galaxy itself, plus an NGINX reverse proxy and some other services on the Main node | [galaxy.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/galaxy.yml)  |
| [database.yml](#databaseyml) | Sets up Postgres and some other services on the Database node | [database.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/database.yml) |
| [system.yml](#systemyml) | General boot strapping of all servers | [system.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/system.yml) |
| [slurm.yml](#slurmyml) | Sets up the Slurm Workload Manager (controller and compute nodes)| [slurm.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/slurm.yml) |
| [ecc.yml](#eccyml) | Sets up the Elastic Compute Cloud service (ECC) | [ecc.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/ecc.yml) |
| [cvmfsproxy.yml](#cvmfsproxyyml) | Sets up caching proxies (Squid) for CVMFS and configures the CVMFS clients to use these| [cvmfsproxy.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/cvmfsproxy.yml) |
| [cvmfs-server.yml](#cvmfs-serveryml) | Sets up a local CVMFS stratum 0 server for our `/cvmfs/data.usegalaxy.no` reference data repository | [cvmfs-server.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/cvmfs-server.yml) |
| [nga.yml](#ngayml) | Sets up the NeLS Galaxy API service (NGA) | [nga.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/nga.yml) |
| [workflows.yml](#workflowsyml) | Automatic installation of workflows to Galaxy server | [workflows.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/workflows.yml) |

**Unused or deprecated playbooks:**
| Playbook     | Description                                  | Code |
| ------------ | -------------------------------------------- | ---- |
| dns.yml | For setting up CloudFlare DNS entries? (not used)| [dns.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/dns.yml) |
| pulsar.yml | Sets up Pulsar service at NMBU (for testing)| [pulsar.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/pulsar.yml) |
| jenkins.yml | Sets up Jenkins on the Main node (not used)| [jenkins.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/jenkins.yml) |
| logrotate.yml | Sets up logrotate? (test)| [logrotate.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/test/logrotate.yml) |

## Requirements

All the Ansible _roles_ required by the playbooks should already be included in the repository, but if you get complaints about missing roles or undefined variables when running the playbook, you can try to reinstall them by running the following command inside either `env/main` or `env/test`.
```bash
ansible-galaxy install -r requirements.yml
```
Note that the versions of the roles are pinned in the [`env/common/requirements.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/requirements.yml) file. Future upgrades of UseGalaxy.no should probably use more recent versions of the roles also.

If you get complaints about missing _modules_ when running a playbook, you may have to install some Python dependencies by running the following command in the repository's root directory. (You can create a virtual environment to install the modules in if you want.)
```bash
pip install -r requirements.txt
```
# Playbooks

## galaxy.yml
The [galaxy.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/galaxy.yml) playbook installs Galaxy, the NGINX web proxy and some other stuff on the Main node. This is the playbook that should be run whenever we need to upgrade Galaxy to a new version. Most of the work in the playbook is handled by "official" ansible [roles](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/galaxy.yml#L51-L72) developed by the Galaxy community.

| Service | Installed by Ansible role | Code
| ------- | -------------------------------------------- | ---- |
| Galaxy  | [galaxyproject.galaxy](https://galaxy.ansible.com/galaxyproject/galaxy) | [galaxyproject.galaxy](https://github.com/galaxyproject/ansible-galaxy)
| NGINX | [galaxyproject.nginx](https://galaxy.ansible.com/galaxyproject/nginx) | [galaxyproject.nginx](https://github.com/galaxyproject/ansible-nginx)
| CVMFS | [galaxyproject.cvmfs](https://galaxy.ansible.com/galaxyproject/cvmfs) | [galaxyproject.cvmfs](https://github.com/galaxyproject/ansible-cvmfs) | 


### Galaxy
The [Galaxy role](https://galaxy.ansible.com/galaxyproject/galaxy) installs Galaxy itself (plus dependencies in a virtual environment) guided by the configuration in [`group_vars/galaxy.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/group_vars/galaxy.yml). 

The role will fetch the [Galaxy codebase from GitHub](https://github.com/galaxyproject/galaxy), using the branch specified by the [`galaxy_commit_id`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/37cebb0a2283b67a1d944b25cae2b2aa94575988/env/main/group_vars/env.yml#L4) variable. Unlike most other Galaxy-related settings, we decided to place this particular variable in the [`group_vars/env.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/main/group_vars/env.yml) file. This file is one of very few that have different versions for [test](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/test/group_vars/env.yml) and [production](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/main/group_vars/env.yml) in our playbook. 

Besides `galaxy_commit_id`, one of the most important variables used by the role is [`galaxy_layout`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/group_vars/galaxy.yml#L11). This is a high-level setting that controls where all the files are placed on the server. We use the "root-dir" layout, which means that all the Galaxy code and configuration files by [default](https://github.com/galaxyproject/ansible-galaxy/blob/main/vars/layout-root-dir.yml) will be installed into subdirectories of the [`galaxy_root`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/group_vars/galaxy.yml#L12) directory. In our setup, the root directory is `/srv/galaxy/`. The Galaxy codebase will end up under `/srv/galaxy/server/`, and static configuration files are placed in `/srv/galaxy/config/`. For security reasons, these files are owned by the "root" OS user, whereas the Galaxy service is run by the "galaxy" OS user. This means that Galaxy does not have permission to change these files itself, so if a hacker somehow manages to run custom code through the Galaxy interface, they cannot destroy these files. Configuration files that Galaxy needs to modify dynamically are placed in `/srv/galaxy/var/` and are owned by the "galaxy" OS user. These include the HTML display "whitelist" file and anything related to tools installed from tool sheds, such as the tool wrappers themselves in `/srv/galaxy/var/shed_tools/`. Data files uploaded or created by users in their Galaxy histories are placed under the directory specified by the [`galaxy_file_path`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/37cebb0a2283b67a1d944b25cae2b2aa94575988/env/common/group_vars/galaxy.yml#L21) setting, which points to `/data/part0/` on our server. 

All the settings listed under [`galaxy_config`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/group_vars/galaxy.yml#L24-L112) in `group_vars/galaxy.yml` are copied directly into the main Galaxy configuration file `/srv/galaxy/config/galaxy.yml` (after substituting Ansible variables, of course). These settings also refer to several other configuration files, which are [copied](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/group_vars/galaxy.yml#L120-L155) from the [`env/common/files/galaxy/config`](https://github.com/usegalaxy-no/infrastructure-playbook/tree/master/env/common/files/galaxy/config) and [`env/common/templates/galaxy/config`](https://github.com/usegalaxy-no/infrastructure-playbook/tree/master/env/common/templates/galaxy/config) directories in the playbook.

Our playbook also installs some [basic dependencies](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/galaxy.yml#L14-L27) on the Main node that are needed by the Galaxy role. And after the Galaxy setup is complete, it installs [Singularity and the Slurm DRMAA package](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/galaxy.yml#L76-L82). Finally, the playbook ensures that [certain files and directories have the right access permissions and ownerships](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/galaxy.yml#L87-L137), so that these can be accessed by the services that need them. Starting and stopping the Galaxy service and mule handlers is handled by [**systemd**](https://github.com/usegalaxy-no/infrastructure-playbook/blob/37cebb0a2283b67a1d944b25cae2b2aa94575988/env/common/group_vars/galaxy.yml#L166-L172), as set up by the [`usegalaxy_eu.galaxy_systemd`](https://github.com/usegalaxy-eu/ansible-galaxy-systemd/tree/0.1.2/) role.

#### NeLS Galaxy customizations
UseGalaxy.no has a few customizations compared to the out-of-the-box Galaxy server installed by the [galaxyproject.galaxy](https://galaxy.ansible.com/galaxyproject/galaxy) role, including a [few files that replace standard Galaxy codebase files](https://github.com/usegalaxy-no/galaxyadmin/wiki/Which-core-Galaxy-files-are-replaced-with-customized-substitutions-from-our-playbooks). Most of this customization is handled by tasks defined in [`tasks/galaxy.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/tasks/galaxy.yml) and executed [here](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/galaxy.yml#L38-L40). This includes changes to the [welcome page](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/tasks/galaxy.yml#L2-L20) and [visual style](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/tasks/galaxy.yml#L22-L31), [adding the NeLS OIDC backend](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/tasks/galaxy.yml#L232-L268) and changing the [login page](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/tasks/galaxy.yml#L270-L277), adding [webhooks for history import/export between Galaxy and NeLS Storage](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/tasks/galaxy.yml#L33-L79) and adding the [NeLS Storage remote data source plugin](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/tasks/galaxy.yml#L279-L287) (configured [here](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/templates/galaxy/config/file_sources_conf.yml.j2#L2-L20)). 

Previously, we also used the [`usegalaxy-no.nels_storage`](https://github.com/usegalaxy-no/ansible-nels_storage) role to [install](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/galaxy.yml#L70-L72) two tools in the Tools Panel to import and export datasets between NeLS Storage and Galaxy. These tools are [not used anymore](https://github.com/usegalaxy-no/infrastructure-playbook/commit/542c3dbfc859f57baa48b82446b3e631f7d252cb), but the role also [creates](https://github.com/usegalaxy-no/ansible-nels_storage/blob/6175040c32fa2c6d9314572c1b083bfa6165babc/tasks/main.yml#L35-L39) a [configuration file](https://github.com/usegalaxy-no/ansible-nels_storage/blob/master/templates/nels_storage_config.loc.j2) for the NeLS Storage API which is [used by the NeLS Storage plugin](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/templates/galaxy/config/file_sources_conf.yml.j2#L6) (and possibly NGA). The values used for the settings in this configuration file is encrypted in the [vault](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/main/secret_group_vars/global.vault).

The [`tasks/galaxy.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/tasks/galaxy.yml) file also performes a few miscellaneous tasks, for instance setting up [log directories and log rotation](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/tasks/galaxy.yml#L106-L117) (via [`tasks/logrotate.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/tasks/logrotate.yml)), [configure some environment variables](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/tasks/galaxy.yml#L119-L160) used by the [**gxadmin**](https://github.com/galaxyproject/gxadmin) utility ([previously installed](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/galaxy.yml#L69) by the `usegalaxy_eu.gxadmin` role which no longer exists?), installing some [telegraf plugins](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/tasks/galaxy.yml#L162-L180), setting up [cronjobs to remove deleted Galaxy history files and other tmp-files](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/tasks/galaxy.yml#L214-L229), and some [SELinux related stuff](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/tasks/galaxy.yml#L182-L203).

#### Galaxy Reports server
The Galaxy codebase comes bundled with a separate [_reports server_](https://docs.galaxyproject.org/en/latest/admin/reports.html) which can optionally be deployed alongside Galaxy to summarize and visualize statistics about users, data, tools and jobs obtained from the Galaxy database. We have deployed this Reports server at [https://usegalaxy.no/reports](https://usegalaxy.no/reports). The configuration template for the server can be found in [`env/common/templates/galaxy/config/reports.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/templates/galaxy/config/reports.yml), and the resulting file is placed in [`/srv/galaxy/config/reports.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/cea24447bce6a3f70620419d035e3b3593a5d262/env/common/group_vars/galaxy.yml#L146-L147). We use [systemd](https://github.com/usegalaxy-no/infrastructure-playbook/blob/cea24447bce6a3f70620419d035e3b3593a5d262/env/common/group_vars/galaxy.yml#L168) to manage this service instead of running the  [`run_reports.sh`](https://github.com/galaxyproject/galaxy/blob/dev/run_reports.sh) script. This is handled by the [`usegalaxy_eu.galaxy_systemd`](https://github.com/usegalaxy-eu/ansible-galaxy-systemd/blob/249be6ee5ab63028a3a1fd627b5a843f60a3ca66/defaults/main.yml#L52-L55) role.

### NGINX
The Galaxy service running on [port 8080](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/group_vars/galaxy.yml#L88) on the Main node is reverse proxied by an [NGINX](https://www.nginx.com/) web server [set up on the same node](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/galaxy.yml#L62) by the [`galaxyproject.nginx`](https://galaxy.ansible.com/galaxyproject/nginx) role. 
Most of the [configuration settings for this role](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/group_vars/galaxy.yml#L213-L258) are defined in [`group_vars/galaxy.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/group_vars/galaxy.yml). The role is configured to set up [3 web servers](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/group_vars/galaxy.yml#L215-L220) (virtual hosts): 

| Virtual host| Port | Configuration template | local file destination|
| ------ | ---- | ---------------------- | ---------- |
| galaxy | 443  | [env/common/templates/nginx/galaxy.j2](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/templates/nginx/galaxy.j2) | /etc/nginx/sites-enabled/galaxy |
| galaxy-gie-proxy | 443  | [env/common/templates/nginx/galaxy-gie-proxy.j2](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/templates/nginx/galaxy-gie-proxy.j2) | /etc/nginx/sites-enabled/galaxy-gie-proxy |
| redirect-ssl| 80 | [env/common/templates/nginx/redirect-ssl.j2](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/templates/nginx/redirect-ssl.j2) | /etc/nginx/sites-enabled/redirect-ssl |

The unsecure `redirect-ssl` host just redirects all plain HTTP traffic coming in to port 80 to the secure 443 port. The `galaxy-gie-proxy` host enables support for _interactive tools_ and will [redirect requests](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/templates/nginx/galaxy-gie-proxy.j2#L11-L20) coming to `*.interactivetool.usegalaxy.no` to the "GIE proxy server" which is [set up](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/galaxy.yml#L68) by the [`usegalaxy_eu.gie_proxy`](https://github.com/usegalaxy-eu/ansible-gie-proxy) role. _Note that we do not currently support interactive tools!_

All other HTTPS requests are handled by the `galaxy` host, which mostly just redirects them to Galaxy's internal [uWSGI server on port 8080](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/templates/nginx/galaxy.j2#L27). However, "static" files located in the `/srv/galaxy/server/static/` directory on the server and accessed from the [https://usegalaxy.no/static/](https://usegalaxy.no/static/) subdirectory are [served directly by NGINX itself](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/templates/nginx/galaxy.j2#L60-L78). A few other subdirectories are also recognized and redirected to other services. For instance, requests referring to the [https://usegalaxy.no/reports](https://usegalaxy.no/reports) subdirectory will be [redirected to the Reports server on port 9001](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/templates/nginx/galaxy.j2#L100-L106), and requests referring to [https://usegalaxy.no/nga](https://usegalaxy.no/nga) will be [redirected to the NGA server on port 8888](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/templates/nginx/galaxy.j2#L120-L122).

#### SSL settings and certificates
We have [configured the NGINX role](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/group_vars/galaxy.yml#L223) to use [Certbot](https://certbot.eff.org/) (via the [`usegalaxy_eu.certbot`](https://github.com/usegalaxy-eu/ansible-certbot) role) to automatically obtain, install and renew SSL certificates from [Let's Encrypt](https://letsencrypt.org/). The certificates are placed under [`/etc/letsencrypt/live/`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/group_vars/galaxy.yml#L224-L225) on the server. Additional configuration settings for Certbot can be found in the [`group_vars/galaxy.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/group_vars/galaxy.yml#L191-L211) file.

[Other SSL-related settings for NGINX](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/group_vars/galaxy.yml#L224-L258), such as ciphers and the location of certificates, are inserted into the `galaxyproject.nginx` role's [`ssl.conf.j2`](https://github.com/galaxyproject/ansible-nginx/blob/main/templates/ssl.conf.j2) template file and [copied](https://github.com/galaxyproject/ansible-nginx/blob/ce8274719b96fd7a32d698aa6eae1b8cfc2de3fc/tasks/ssl-common.yml#L16-L25) into `/etc/nginx/conf.d/ssl.conf`.


### CVMFS
The Galaxy community has set up [CVMFS](https://cernvm.cern.ch/fs/) servers to share a large number of [reference datasets](http://datacache.galaxyproject.org/), including full genome sequences for several standard model organisms and corresponding indexes for many popular sequence mapping tools. Installing and configuring a CVMFS client on any machine allows this repository to be mounted locally as a read-only FUSE file system under `/cvmfs/data.galaxyproject.org/`. Files and metadata are fetched on-the-fly (and only when needed) from the CVMFS server using the HTTP protocol and then stored in a small local cache behind the scenes. This gives the appearance of having direct access to a large file repository (>4 TB) on the local machine without actually spending lots of resources.

CVMFS clients are installed on both the Main node (in the [`galaxy.yml` playbook](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/galaxy.yml#L63)) and every Compute node (in the [`slurm.yml` playbook](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/slurm.yml#L121)) using the [`galaxyproject.cvmfs`](https://github.com/galaxyproject/ansible-cvmfs) ansible role. 

[Configuration in galaxy.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/group_vars/galaxy.yml#L37)

CVMFS configuration for Compute nodes in "group_vars/slurm.yml":
https://github.com/usegalaxy-no/infrastructure-playbook/blob/e37cdcd8b36f503af0bc995333f194ee81eda5b7/env/common/group_vars/slurm.yml#L91-L108

By setting the "galaxy_cvmfs_repos_enabled" variable to "config-repo" the "galaxyproject.cvmfs" role will automatically configure the CVMFS client with repositores for "data.galaxyproject.org" using a [config repository](https://cvmfs.readthedocs.io/en/stable/cpt-configure.html#the-config-repository) (files can be found under `/cvmfs/cvmfs-config.galaxyproject.org`)


Also on the Main node: 
https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/cvmfsproxy.yml#L99-L134

And on compute nodes ("slurm" hosts group): 
https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/cvmfsproxy.yml#L136-L240

And on the Database node:
https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/cvmfsproxy.yml#L242-L277

Both the Main node and Compute nodes run the command "cvmfs_config probe <repo>" against all the CVMFS repositories to check that they work
https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/cvmfsproxy.yml#L279-L298

In addition to the , we have also set up our own Stratum 0 server on the Database node to host . This is done by the ['cvmfs-server.yml'](#cvmfs-serveryml) playbook described below.


## database.yml
The [`database.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/database.yml) playbook installs a [PostgreSQL](https://www.postgresql.org/) database, which is used by Galaxy, on the Database node `db.usegalaxy.no`. The main work of this playbook is handled by the [`galaxyproject.postgresql`](https://galaxy.ansible.com/galaxyproject/postgresql) ansible role, and the [database_connection](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/group_vars/galaxy.yml#L31) setting in Galaxy's `config/galaxy.yml` file is specified by the `db_connection` variable defined in [`group_vars/global.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/65ab3e9ecd1556b260b90f079d4356890de8598a/env/common/group_vars/global.yml#L84). The connection string includes the [database user](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/group_vars/global.yml#L75) defined in the same file, the [database host](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/group_vars/global.yml#L73) taken from the hosts file, the name of the database defined in [`group_vars/env.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/52e9b9e668a9d1088cb5909affe71930688e3553/env/main/group_vars/env.yml#L6) (different for the test setup and production setup) and the database password encrypted in the vault in [`secret_group_vars/global.vault`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/main/secret_group_vars/global.vault).

The playbook also installs a [MySQL server](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/database.yml#L66-L68) using the [`geerlingguy.mysql`](https://github.com/geerlingguy/ansible-role-mysql) ansible role, an [Apache server](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/database.yml#L65) using the [`geerlingguy.apache`](https://github.com/geerlingguy/ansible-role-apache) role, and a [RabbitMQ server](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/database.yml#L35-L38) via tasks defined in [`tasks/rabbitmq.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/tasks/rabbitmq.yml). The MySQL database is used by Slurm (the "slurmdbd"  daemon), the Apache server is used to proxy the RabbitMQ service and RabbitMQ is used by [NGA](https://github.com/usegalaxy-no/nels-galaxy-api).





## system.yml
The [`system.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/system.yml) playbook is meant to be run against _all_ the nodes in our infrastructure to perform some common setup tasks.

For instance, it [sets the hostname](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/system.yml#L27-L29) of the VM, [installs some basic utilities/dependencies](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/system.yml#L21-L26), [disables IPv6 in the kernel](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/system.yml#L16-L20), [sets the SELinux policy](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/system.yml#L10-L15) and also [sets the time zone](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/system.yml#L31-L33). 

OS users and groups are [created](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/system.yml#L34-L36) in [`tasks/users_groups.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/tasks/users_groups.yml) (which also includes [`tasks/_system_users.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/tasks/_system_users.yml)). The configuration in [`group_vars/global.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/group_vars/global.yml#L1-L41) specifies which users/groups to create (viz. _galaxy_, _galaxyadmin_, _sysadmin_, _slurm_ and _docker_). The playbook also [installs](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/tasks/_system_users.yml#L47-L55) the [`sudoers`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/files/sudoers/sudoers) file and [adds SSH keys for galaxyadmins and sysadmins](https://github.com/usegalaxy-no/infrastructure-playbook/blob/65ab3e9ecd1556b260b90f079d4356890de8598a/env/common/tasks/_system_users.yml#L26-L44) to the `~/.ssh/authorized_keys` files for these users. The SSH keys are stored in vault-encrypted files that can be found under [`env/common/files/ssh`](https://github.com/usegalaxy-no/infrastructure-playbook/tree/master/env/common/files/ssh).

The playbook also performs [miscellaneous tasks](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/system.yml#L37-L38) in [`tasks/system.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/tasks/system.yml) to [install](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0abb44904270a6ea685d02e15d4a0a20c0ff2ba8/env/common/tasks/system.yml#L1-L26) some [scripts](https://github.com/usegalaxy-no/infrastructure-playbook/tree/master/env/common/files/bin) that are used by Telegraf to obtain status information from the system. 

[node-specific tasks](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0abb44904270a6ea685d02e15d4a0a20c0ff2ba8/env/common/tasks/system.yml#L28-L66)

Via pre-made [ansible roles](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/system.yml#L39-L49) the playbook installs [Fail2ban](https://www.fail2ban.org/wiki/index.php/Main_Page) (an intrusion prevention software framework), [Telegraf](https://www.influxdata.com/time-series-platform/telegraf/) (for monitoring and metrics collection), the [Postfix](https://www.postfix.org/) mail server, the [EPEL repository](https://fedoraproject.org/wiki/EPEL) (Extra Packages for Enterprise Linux) and _dhclient_ (Dynamic Host Configuration Protocol Client).

## slurm.yml

## ecc.yml

## cvmfsproxy.yml
For clusters of nodes with CVMFS clients, the [CVMFS documentation](https://cvmfs.readthedocs.io/en/stable/cpt-squid.html) recommends setting up _two or more forward proxy servers_ to act as caching proxies. This will _"reduce the latency for the local worker nodes, which is critical for cold cache performance [and] also reduce the load on the Stratum 1 servers"_.

The [`cvmfsproxy.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/cvmfsproxy.yml) playbook [first](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/cvmfsproxy.yml#L1) installs [Squid](http://www.squid-cache.org/) proxies on all the nodes in the "[cvmfsproxy](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/main/hosts#L15-L17)" hosts group (which currently contains the two NREC VMs "cvmfsproxy01._(test)_.usegalaxy.no" and "cvmfsproxy02._(test)_.usegalaxy.no" ). It also [configures](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/cvmfsproxy.yml#L99-L298) the other nodes running CVMFS clients to use these proxies by changing the  [`CVMFS_HTTP_PROXY`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/cvmfsproxy.yml#L118-L134) directive in the `/etc/cvmfs/default.local` configuration files to point to these proxies. (The default value for this setting is DIRECT, which means that no proxies are used and the CVMFS clients should contact the Stratum server directly.)

#### Setting up Squid proxies
The playbook [first installs the packages](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/cvmfsproxy.yml#L26-L34) for Squid and [Firewalld](https://firewalld.org/) via standard package managers. These _services_ should be managed by **systemd** and are thus [enabled and started](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/cvmfsproxy.yml#L36-L45) by the playbook. The [`squid -z`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/cvmfsproxy.yml#L58-L63) command will trigger Squid to create any missing cache directories, if necessary. The configuration file for Squid is [copied](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/cvmfsproxy.yml#L88-L97) from the template in [`env/common/templates/cvmfs/squid.conf.j2`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/templates/cvmfs/squid.conf.j2) and installed into `/etc/squid/squid.conf` on the proxy node. Some of the settings used in the configuration are defined in the [`group_vars/cvmfsproxy.yml`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/main/group_vars/cvmfsproxy.yml) file (which is different for test and production since it contains hardcoded references!).

The "[ssh](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/main/group_vars/cvmfsproxy.yml#L1)" port (22) is [added to the "public zone"](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/cvmfsproxy.yml#L47-L56) of the firewall to allow admins (and Ansible) to login via SSH. The "[squid](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/main/group_vars/cvmfsproxy.yml#L2)" port (3128) is next [added to the "internal zone"](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/cvmfsproxy.yml#L66-L75) to allow communication between Squid and the CVMFS clients. (Firewalld already knows about both of these services, which is why they can be referenced by name instead of port number. See `/usr/lib/firewalld/services/`.) The [IP ranges of potential CVMFS clients](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/main/group_vars/cvmfsproxy.yml#L3) are also be [added as _sources_ to the "internal zone"](https://github.com/usegalaxy-no/infrastructure-playbook/blob/0f2cd5486dc4cbc4e1348e4654add6fe97e58ab1/env/common/cvmfsproxy.yml#L77-L86). 

## cvmfs-server.yml

## nga.yml

## workflows.yml
