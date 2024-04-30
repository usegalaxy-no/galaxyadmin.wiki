# Ansible preparations
The upgrade process can be performed by running the Galaxy upgrade playbook on your local computer. You don't have to login to the UseGalaxy.no server to do this, but you do need [login access](https://github.com/usegalaxy-no/galaxyadmin/wiki/How-to-ssh) to the nodes as the "sysadmin" user. If you haven't obtained the [playbooks](https://github.com/usegalaxy-no/infrastructure-playbook) before, you can do so with the command
```bash
git clone https://github.com/usegalaxy-no/infrastructure-playbook.git
cd infrastructure-playbook
```
If you already have the playbook, do a `git pull` in the playbook directory to get the latest changes. (Note that the last upgrade was made with the branch "[upgrade_to_23.2](https://github.com/usegalaxy-no/infrastructure-playbook/tree/upgrade_to_23.2/env/common)" and these modifications have not been merged into the master branch yet, so you should then start from this branch with `git checkout upgrade_to_23.2`!)

In order to run the playbook, you need the _vault password_, which you can obtain from the file `/home/sysadmin/README_secret.txt` on the "usegalaxy.no" server. Save this password in a file called `vault_password` on your local computer, in either the `env/main` or `env/test` directory, depending on whether you are upgrading the production stack or test stack. Also, if you don't have Ansible already, you must install this first.

It can also be wise to check that you are using the latest version of the "[galaxyproject.galaxy](https://github.com/galaxyproject/ansible-galaxy)" Ansible role in the file `requirements.yml` (found in `env/common/`). If not, update the version number in that file and run the command 

```bash
ansible-galaxy install -r requirements.yml -p roles
```


# The Galaxy upgrade playbook

To upgrade to a new Galaxy release, it should normally be sufficient to just run the official "[galaxyproject.galaxy](https://github.com/galaxyproject/ansible-galaxy)" role against the Galaxy server itself, followed by a set of tasks that apply the NeLS-related files on top of the installation. The file below is a simple example of such a playbook. It does not include a _restart handler_, so Galaxy must be [started manually](https://github.com/usegalaxy-no/galaxyadmin/wiki/How-to-restart-Galaxy) afterwards. The "flower" role is optional, but might be necessary to run if you want it. (Redis also required by Celery, but it should not be necessary to reinstall this).

```yaml
- hosts: galaxyserver
  become: true
  tags:
    - galaxyserver
  vars_files:
    - group_vars/env.yml
    - group_vars/galaxy.yml
    - secret_group_vars/global.vault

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


# Upgrade in test
We currently have an official test stack on [test.usegalaxy.no](https://test.usegalaxy.no), which is a complete deployment of all the services (albeit on somewhat smaller VMs), and also a development installation on [nfs.usegalaxy.no](https://nfs.usegalaxy.no). The latter uses the "slurmctld.usegalaxy.no" node as both database node and single compute node, and it lacks some of the services that the full deployment offers. For instance, it does not include Squid proxies or a CVMFS Stratum 0 server. When upgrading, it is recommended to experiment and prepare the upgrade playbook first on the development stack to iron out all problems, then run the playbook against the test stack to check that it runs smoothly, before finally deploying the upgrade in production.


The test server should always be upgraded first and tested thoroughly before the production server is upgraded. To keep the changes you make to the playbook separate, you should create a new branch in the repository, e.g.:
```bash
git checkout -b upgrade_21.01
```

Open the file "`env/test/group_vars/env.yml`" in an editor and update the setting "galaxy_commit_id" to point to the latest Galaxy release, e.g. "release_21.01".

The new release may include features that have to be configured in the "galaxy.yml" config file. Read the [release notes](https://docs.galaxyproject.org/en/master/releases/index.html) carefully to find out if this is the case. If modifications to "galaxy.yml" are needed, open the file "`env/common/group_vars/galaxy.yml`" in an editor (this file is shared between test and production), and add/modify the settings in the "galaxy" block under "galaxy_config".
```yaml
galaxy_config:
  galaxy:
    brand: "Norway"
    admin_users: "{{ galaxy_admin }}"
    ...
    Add_new_setting_here: some_value
```

To run the playbook on the test server, change into the "`env/test`" directory and execute the command:

```bash
ansible-playbook -v galaxy.yml
```
This will run against the hosts defined in the file "`env/test/hosts`", which is the test stack. The playbook will restart the Galaxy server automatically after the upgrade. If the playbook finishes without problems, you can start testing afterwards. You should also commit the upgrade branch to the GitHub repository in case you or someone else needs to run the same playbook again.

```bash
git commit -a -m "Upgraded playbook to Galaxy version 21.01 for test instance"
git push origin
```
If you don't have write access to the repository, you must set up a pull request instead [[Howto?]](How-to-update-playbooks).

***

When you are done testing, you should prepare the playbook for upgrade to production.
Open the file "`env/main/group_vars/env.yml`" in an editor and update the setting "galaxy_commit_id" to point to the same release that you just used for the test server. Then commit the changes to your upgrade branch, merge the changes into the master branch and push them back to GitHub.
```bash
git commit -a -m "Upgraded playbook to Galaxy version 21.01 for prod instance"
git checkout master
git merge upgrade_21.01
git push origin
```

# Upgrade in production
This description assumes that someone has followed the steps above to upgrade the test server first and that the playbook repository has been updated.

Change into the playbook directory and do a "`git pull`" to get the latest updates. Make sure you are on the "master" branch. (`git checkout master`). Check that the version in the playbook is correct by running 
```bash
grep "galaxy_commit_id" env/main/group_vars/env.yml  
```
If the version is incorrect, the repository needs to be updated first. (See above).

Run the playbook inside the "`env/main`" directory. This will run it against the production stack defined in "`env/main/hosts`".
```bash
   cd env/main
   ansible-playbook -v galaxy.yml
```

# Testing
For upgrade testing, a new issue with a testing checklist should be created in our issue tracker. The following list can serve as a template:
[https://github.com/usegalaxy-no/galaxyadmin/blob/main/documents/upgrade_checklist.md](https://github.com/usegalaxy-no/galaxyadmin/blob/main/documents/upgrade_checklist.md)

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
  