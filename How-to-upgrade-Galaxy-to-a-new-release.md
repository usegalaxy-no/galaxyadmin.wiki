# Ansible preparations
The upgrade process can be performed by running the Galaxy upgrade Ansible playbook on your local computer. You don't have to login to the UseGalaxy.no server to do this, but you do need [login access](https://github.com/usegalaxy-no/galaxyadmin/wiki/How-to-ssh) to the nodes as the "sysadmin" user. If you haven't obtained the [playbooks](https://github.com/usegalaxy-no/infrastructure-playbook) before, you can do so with the command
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
The first thing to do when preparing for a version upgrade is to look at the [release notes](https://docs.galaxyproject.org/en/master/releases/24.0_announce.html) to see what is new. Make note of any [changes to configuration files](https://docs.galaxyproject.org/en/master/releases/24.0_announce.html#configuration-changes) in case we need to explicitly set values for some settings (although, in most cases, the default settings will work fine). Also look at the [administration notes](https://docs.galaxyproject.org/en/master/releases/24.0_announce.html#administration-notes) and [deprecation notices](https://docs.galaxyproject.org/en/release_22.01/releases/22.01_announce.html#deprecation-notices) (example from v22.01) to find out if there are major changes to other requirements, such as the supported Python version. 

### Changing the Galaxy Commit ID
The most important thing to remember before running the upgrade playbook is to update the [`galaxy_commit_id`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/75871833eb0d02f38025e292193a9817df092671/env/main/group_vars/upgrade23.2_galaxy.yml#L28) role variable to point to the new release version!

**group_vars/galaxy.yml**  (or similar)
```yaml
galaxy_commit_id: release_23.2
```

### Changes to configuration files
The main configuration settings in Galaxy are specified in the file `/srv/galaxy/config/galaxy.yml` which is populated based on the contents of the [`galaxy_config: galaxy:`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/75871833eb0d02f38025e292193a9817df092671/env/main/group_vars/upgrade23.2_galaxy.yml#L69-L138) map in your variables file.

**group_vars/galaxy.yml**  (or similar)
```yaml
galaxy_config:
  galaxy:
    admin_users: "{{ galaxy_admin }}" # this is defined in the vault to protect the emails
    allow_path_paste: true
    allow_user_creation: false
    allow_user_impersonation: true
    brand: "Norway"
    ...
```
Other configuration files can be found in the "[env/common/files/galaxy/config](https://github.com/usegalaxy-no/infrastructure-playbook/tree/master/env/common/files/galaxy/config)" playbook directory (copied into `/srv/galaxy/config/` on the server by [this task](https://github.com/usegalaxy-no/infrastructure-playbook/blob/b9bc43825a09c025868445d4b397b2ba878cc07a/env/common/group_vars/galaxy.yml#L120-L134)), and templated configuration files (which contain references to other Ansible variables) can be found in the "[env/common/templates/galaxy/config](https://github.com/usegalaxy-no/infrastructure-playbook/tree/master/env/common/templates/galaxy/config)" playbook directory (copied into the server by [this task](https://github.com/usegalaxy-no/infrastructure-playbook/blob/b9bc43825a09c025868445d4b397b2ba878cc07a/env/common/group_vars/galaxy.yml#L141-L155)). Check the release notes to see if these require changes as well, or if any new configuration files should be added.

### Changes to custom NeLS files
[Some files](https://github.com/usegalaxy-no/galaxyadmin/wiki/Which-core-Galaxy-files-are-replaced-with-customized-substitutions-from-our-playbooks) on UseGalaxy.no have been replaced with custom modified versions to get the NeLS style and branding. These include the style file "blue.scss" ([Original Galaxy file](https://github.com/galaxyproject/galaxy/blob/dev/client/src/style/scss/theme/blue.scss) versus [NeLS custom file](https://github.com/usegalaxy-no/infrastructure-playbook/blob/upgrade_to_23.2/env/common/templates/galaxy/client/blue.scss)), the "LoginForm.vue" login page ([Original Galaxy file](https://github.com/galaxyproject/galaxy/blob/release_23.2/client/src/components/Login/LoginForm.vue) versus [NeLS custom file](https://github.com/usegalaxy-no/infrastructure-playbook/blob/upgrade_to_23.2/env/common/templates/galaxy/auth/LoginForm.vue)) the "favicon.svg" image shown in the top-left corner of the screen ([Original Galaxy file](https://github.com/galaxyproject/galaxy/blob/release_23.2/static/favicon.svg) versus [NeLS custom file](https://github.com/usegalaxy-no/infrastructure-playbook/blob/upgrade_to_23.2/env/common/templates/galaxy/static/favicon.svg)) and the authentication-related file "psa_authnz.py" ([Original Galaxy file](https://github.com/galaxyproject/galaxy/blob/release_23.2/lib/galaxy/authnz/psa_authnz.py) versus [NeLS custom file](https://github.com/usegalaxy-no/infrastructure-playbook/blob/upgrade_to_23.2/env/common/templates/galaxy/auth/psa_authnz.py)). You must check if changes have been made to any of these files and merge the updates into our versions when necessary.

In addition, the [`env/common/files/galaxy/nels_storage/nels.py`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/upgrade_to_23.2/env/common/files/galaxy/nels_storage/nels.py) file implements the NeLS Storage plugin. This is a subclass of the [PyFilesystem2FilesSource](https://github.com/galaxyproject/galaxy/blob/release_23.2/lib/galaxy/files/sources/_pyfilesystem2.py) class, and if any changes have been made to the method signatures of the superclass, you may have to update the NeLS Storage plugin accordingly.

### Changing the Python version
Sometimes, you may need to upgrade Python to a newer version because the current Python version is no longer supported by Galaxy. The last available Python on CentOS7 that could be installed via the OS package manager was version 3.6.8, but Galaxy requires a more recent version that that. Currently we are running Galaxy with Python 3.8.19, which was compiled from source and installed under `/usr/local/bin|lib|include` with the help of the "[install_python3_8_19.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/upgrade_to_23.2/env/main/install_python3_8_19.yml)" playbook based on a slightly modified version of the "[ansible-python37-centos7](https://github.com/usegalaxy-no/infrastructure-playbook/tree/upgrade_to_23.2/env/common/roles/ansible-python37-centos7)" role. Hopefully, when we migrate to a new OS, we will be able to use a system Python again. In any case, Galaxy should be run with a Python from a _virtual environment_. So, as long as you can create a virtual environment based on the required Python version, you should be fine. There are many ways to do this. You can create the virtual environment manually, but it is probably easier to just let the Ansible role create it for you. The location for the virtual environment is set with the role variable [`galaxy_venv_dir`](https://github.com/galaxyproject/ansible-galaxy#:~:text=on%20the%20filesystem.-,galaxy_venv_dir). Since we are using the "[root-dir](https://github.com/usegalaxy-no/infrastructure-playbook/blob/75871833eb0d02f38025e292193a9817df092671/env/main/group_vars/upgrade23.2_galaxy.yml#L44)" layout, this [defaults](https://github.com/galaxyproject/ansible-galaxy/blob/cc413b6e06d7695a90e51db5342f57931ddfa6b3/vars/layout-root-dir.yml#L5) to "{galaxy_root}/venv" which is `/srv/galaxy/venv`.
The [`galaxy_virtualenv_python`](https://github.com/galaxyproject/ansible-galaxy#:~:text=galaxy_virtualenv_python) role variable specifies which Python to base the virtual environment on. This currently [points to](https://github.com/usegalaxy-no/infrastructure-playbook/blob/75871833eb0d02f38025e292193a9817df092671/env/main/group_vars/upgrade23.2_galaxy.yml#L4) the Python 3.8 installation that was compiled from source. Note that the [`galaxy_python_version`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/75871833eb0d02f38025e292193a9817df092671/env/main/group_vars/upgrade23.2_galaxy.yml#L3) variable is not used by the Galaxy role, but it is necessary in order to copy our [custom NeLS OIDC backend library file](https://github.com/usegalaxy-no/infrastructure-playbook/blob/upgrade_to_23.2/env/common/templates/galaxy/auth/nels.py.j2) into the [correct location](https://github.com/usegalaxy-no/infrastructure-playbook/blob/75871833eb0d02f38025e292193a9817df092671/env/common/tasks/nels_branding.yml#L173) in the virtual environment, so make sure this number is correct. The command to create the virtual enviroment can be set with the [`galaxy_virtualenv_command`](https://github.com/galaxyproject/ansible-galaxy#:~:text=will%20be%20placed.-,galaxy_virtualenv_command) role variable, but in our current playbook we set it with the [`pip_virtualenv_command`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/75871833eb0d02f38025e292193a9817df092671/env/main/group_vars/upgrade23.2_galaxy.yml#L8) role variable to the command `/usr/bin/python3 -m virtualenv`. This is probably not the optimal way to create the virtual environment, but it was based on the limitations of CentOS7 and the packages available there.

When you upgrade the Python version, you must also upgrade the _default Singularity container_ as well. The process for doing that is described [here](https://github.com/usegalaxy-no/galaxyadmin/wiki/How-to-edit-the-default-container). The default container sources Galaxy's virtual environment from the host, but the environment may contain symlinks to files outside this environment. In that case, these files must exist in the same location in the container as well. 


### Other considerations
* When you upgrade, Galaxy may install new packages into the virtual environment, and sometimes these can conflict with existing packages. To avoid this, you can delete the whole virtual environment directory (`/srv/galaxy/venv`) before running the playbook to let the Ansible role recreate it from scratch. (It will take a bit longer time.)
* You should also consider deleting old compiled Python files with `sudo find /srv/galaxy/server/lib -name '*.pyc' -delete`, especially if you have upgraded the Python version as well.
 

# Upgrade in test
We currently have an official test stack on [test.usegalaxy.no](https://test.usegalaxy.no), which is a complete deployment of all the services (albeit on somewhat smaller VMs), and also a development installation on [nfs.usegalaxy.no](https://nfs.usegalaxy.no). The latter uses the "slurmctld.usegalaxy.no" node as both database node and single compute node, and it lacks some of the services that the full deployment offers. For instance, it does not include Squid proxies or a CVMFS Stratum 0 server. When upgrading, it is recommended to experiment and prepare the upgrade playbook first on the development stack to iron out all problems, then run the playbook against the test stack to check that it runs smoothly, before finally deploying the upgrade in production.

To run the playbook against the test stack, change into the `env/test` directory and execute the "ansible-playbook" command:

```bash
cd env/test
ansible-playbook galaxy_upgrade_playbook.yml
```
This will target the nodes listed in the `env/test/hosts` file. If you want to target the development stack instead (nfs.usegalaxy.no+slurmctld.usegalaxy.no), you can add the `-i <hostfile>` option to specify an alternative file defining the hosts to target.

```bash
cd env/test
ansible-playbook -i hosts_nfs galaxy_upgrade_playbook.yml
```

After upgrading the Galaxy server, restart Galaxy manually with `sudo systemctl start galaxy.target`. The Galaxy services should be running under the  "system.slice" CGroup (check with `sudo systemctl status`) and be owned by the "galaxy" OS user and not the "root" user (check first column after running `sudo ps -eo user,cmd | grep "/srv/galaxy/venv"`).

When the Galaxy server is up and running, you can go through the [Upgrade checklist](https://github.com/usegalaxy-no/galaxyadmin/blob/main/documents/upgrade_checklist.md) to make sure that everything works. Remember to also add new tests for functionality that was introduced in the new release. If you run into trouble, consult the [troubleshooting guide](https://github.com/usegalaxy-no/galaxyadmin/wiki/How-to-upgrade-Galaxy-to-a-new-release#troubleshooting) at the bottom of this page.

# Upgrade in production
Before upgrading in production, the users should be given notice at least a week in advanced via a [Server Alert](https://github.com/usegalaxy-no/galaxyadmin/wiki/How-to-add-a-Server-Alert-on-the-welcome-page) on the welcome page or via the new [notification system](https://docs.galaxyproject.org/en/latest/releases/23.1_announce_user.html#galaxy-notification-framework) that was introduced in Galaxy v23.1. Then, a few days before the announced upgrade time, turn off job submissions by enabling the "Job Lock" on top of the [Jobs page](https://usegalaxy.no/admin/jobs) in the Admin interface. This will prevent new jobs from being scheduled on the clusters and instead hold back the jobs in the queue until the Job Lock is disabled again. On the day of the upgrade, shut down the Galaxy services and make [snapshots](https://github.com/usegalaxy-no/lvm-snapshotting) of all the volumes on the hypervisor so that you can roll back any changes you have made in case things go south. (Sondre knows how to do this.) 

Run the playbook inside the "`env/main`" directory. This will run it against the production stack defined in the file `env/main/hosts`.
```bash
   cd env/main
   ansible-playbook galaxy_upgrade_playbook.yml
```
After upgrading the Galaxy server, restart Galaxy manually with `sudo systemctl start galaxy.target`. The Galaxy services should be running under the  "system.slice" CGroup (check with `sudo systemctl status`) and be owned by the "galaxy" OS user and not the "root" user (check first column after running `sudo ps -eo user,cmd | grep "/srv/galaxy/venv"`).

When the Galaxy server is up and running, you can go through the [Upgrade checklist](https://github.com/usegalaxy-no/galaxyadmin/blob/main/documents/upgrade_checklist.md) to make sure that everything works. If you run into trouble, consult the [troubleshooting guide](https://github.com/usegalaxy-no/galaxyadmin/wiki/How-to-upgrade-Galaxy-to-a-new-release#troubleshooting) at the bottom of this page.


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
  