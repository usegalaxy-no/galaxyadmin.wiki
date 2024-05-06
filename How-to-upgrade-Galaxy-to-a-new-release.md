# Ansible preparations
The upgrade process can be performed by running the Galaxy upgrade playbook on your local computer. You don't have to login to the UseGalaxy.no server to do this, but you do need [login access](https://github.com/usegalaxy-no/galaxyadmin/wiki/How-to-ssh) to the nodes as the "sysadmin" user. If you haven't obtained the [playbooks](https://github.com/usegalaxy-no/infrastructure-playbook) before, you can do so with the command
```bash
git clone https://github.com/usegalaxy-no/infrastructure-playbook.git
cd infrastructure-playbook
```
If you already have the playbook, do a `git pull` in the playbook directory to get the latest changes. (Note that the last upgrade was made with the branch "[upgrade_to_23.2](https://github.com/usegalaxy-no/infrastructure-playbook/tree/upgrade_to_23.2/env/common)" and these modifications have not been merged into the master branch yet, so you should then start from this branch with `git checkout upgrade_to_23.2`!)

In order to run the playbook, you need the _vault password_, which you can find in the file `/home/sysadmin/README_secret.txt` on the "usegalaxy.no" server. Save this password in a file called `vault_password` on your local computer, in either the `env/main` or `env/test` directory, depending on whether you are upgrading the production stack or test stack. Also, if you don't have Ansible already, you must install this first.

It can also be wise to check that you are using the latest version of the "[galaxyproject.galaxy](https://github.com/galaxyproject/ansible-galaxy)" Ansible role in the file `requirements.yml` (found in `env/common/`). If not, update the version number in that file and run the command 

```bash
ansible-galaxy install -r requirements.yml -p roles
```


# The Galaxy upgrade playbook

To upgrade to a new Galaxy release, it should normally be sufficient to just run the official "[galaxyproject.galaxy](https://github.com/galaxyproject/ansible-galaxy)" role against the Galaxy server itself, followed by a set of [tasks that apply the NeLS-related files](https://github.com/usegalaxy-no/infrastructure-playbook/blob/upgrade_to_23.2/env/common/tasks/nels_branding.yml) on top of the installation. The file below is a simple example of such a playbook. It does not include a _restart handler_, so Galaxy must be [started manually](https://github.com/usegalaxy-no/galaxyadmin/wiki/How-to-restart-Galaxy) afterwards. The "flower" role is optional, but might be necessary to run if you want it. (Redis also required by Celery, but it should not be necessary to reinstall this).


**galaxy_upgrade_playbook.yml**
```yaml
- hosts: galaxyserver
  become: true
  tags:
    - galaxyserver
  vars_files:
    - group_vars/env.yml      # contains some settings that are different in test and production deployments
    - group_vars/galaxy.yml   # contains all variables needed by the galaxyproject.galaxy role and all settings needed by Galaxy itself
    - secret_group_vars/global.vault # contains encrypted passwords and such

  roles:
    - galaxyproject.galaxy
#   - geerlingguy.redis    # Celery related
    - usegalaxy_eu.flower  # Celery related

  tasks:
    - name: Apply NeLS branding
      include: tasks/nels_branding.yml
      tags:
        - branding
```
# Preparing the upgrade
The first thing to do when preparing for a version upgrade is to look at the [release notes](https://docs.galaxyproject.org/en/master/releases/24.0_announce.html) to see what is new. Make note of any [changes to configuration files](https://docs.galaxyproject.org/en/master/releases/24.0_announce.html#configuration-changes) and look at the [administration notes](https://docs.galaxyproject.org/en/master/releases/24.0_announce.html#administration-notes) and [deprecation notices](https://docs.galaxyproject.org/en/release_22.01/releases/22.01_announce.html#deprecation-notices) (examplefrom v22.01) to see if there are major changes to other requirements, such as the supported Python version.

# Upgrade in test
We currently have an official test stack on [test.usegalaxy.no](https://test.usegalaxy.no), which is a complete deployment of all the services (albeit on somewhat smaller VMs), and also a development installation on [nfs.usegalaxy.no](https://nfs.usegalaxy.no). The latter uses the "slurmctld.usegalaxy.no" node as both database node and single compute node, and it lacks some of the services that the full deployment offers. For instance, it does not include Squid proxies or a CVMFS Stratum 0 server. When upgrading, it is recommended to experiment and prepare the upgrade playbook first on the development stack to iron out all problems, then run the playbook against the test stack to check that it runs smoothly, before finally deploying the upgrade in production.

To run the playbook against the test stack, change into the `env/test` directory and execute the "ansible-playbook" command:

```bash
cd env/test
ansible-playbook galaxy_upgrade_playbook.yml
```
This will target the nodes listed in the `env/test/hosts` file. If you want to target the development stack (nfs.usegalaxy.no+slurmctld.usegalaxy.no), you can add the `-i <hostfile>` option to specify 

```bash
cd env/test
ansible-playbook -i hosts_nfs galaxy_upgrade_playbook.yml
```

After upgrading the Galaxy server, restart Galaxy manually with `sudo systemctl start galaxy.target`, and then go through the [Upgrade checklist](https://github.com/usegalaxy-no/galaxyadmin/blob/main/documents/upgrade_checklist.md) to make sure that everything works.

# Upgrade in production
Before upgrading in production, the users should be given notice at least a week in advanced via a [Server Alert](https://github.com/usegalaxy-no/galaxyadmin/wiki/How-to-add-a-Server-Alert-on-the-welcome-page) on the welcome page or via the new [notification system](https://docs.galaxyproject.org/en/latest/releases/23.1_announce_user.html#galaxy-notification-framework) that was introduced in Galaxy v23.1. Then, a few days before the announced upgrade time, turn off job submissions by enabling the "Job Lock" on top of the [Jobs page](https://usegalaxy.no/admin/jobs) in the Admin interface. This will prevent new jobs from being scheduled on the clusters and instead hold back the jobs in the queue until the Job Lock is disabled again. On the day of the upgrade, shut down the Galaxy services and make [snapshots](https://github.com/usegalaxy-no/lvm-snapshotting) of all the volumes on the hypervisor so that you can roll back any changes you have made in case things go south. (Sondre knows how to do this.) 

Run the playbook inside the "`env/main`" directory. This will run it against the production stack defined in the file `env/main/hosts`.
```bash
   cd env/main
   ansible-playbook galaxy_upgrade_playbook.yml
```
After upgrading the Galaxy server, restart Galaxy manually with `sudo systemctl start galaxy.target`, and then go through the [Upgrade checklist](https://github.com/usegalaxy-no/galaxyadmin/blob/main/documents/upgrade_checklist.md) to make sure that everything works.

# Troubleshooting
- If Ansible complains about undefined variables when executing a playbook (for instance the variable `galaxy_mutable_data_dir`), the reason is probably that you are missing the required _roles_. If it complains about missing modules, you are missing some required Python packages. If you have already installed the required dependencies in a virtual environment, remember to activate this before you run the playbook!

To install Python requirements: (You should probably create a virtual environment for this)
```bash
cd <playbook_dir>
pip install -r requirements.txt
```

To install Ansible roles required by the playbook:
```bash
cd <playbook_dir>/env/common/
ansible-galaxy install -r requirements.yml -p roles
```

- If Ansible complains about incompatible package versions during execution of the playbook, especially related to _node_ and _yarn_ packages during the "client build" step, you can try to delete (or rename) the `/srv/galaxy/venv` directory on the Galaxy node (`usegalaxy.no` or `test.usegalaxy.no`) and run the playbook again. This will force the playbook to create the virtual environment used by Galaxy from scratch, hopefully with correct package versions. 
- For other issues, consult our [Playbook troubleshooting guide](https://github.com/usegalaxy-no/galaxyadmin/wiki/Playbooks-troubleshooting-guide).
  