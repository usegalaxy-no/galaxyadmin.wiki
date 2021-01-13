Galaxy admin access is normally configured with the setting "admin_users" in the "galaxy.yml" configuration file. In the Galaxy Ansible playbook, these settings are included in the file [env/common/group_vars/galaxy.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/group_vars/galaxy.yml), but the "admin_users" setting here refers to a variable which is defined in [env/common/group_vars/global.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/group_vars/global.yml) (which is symlinked from both [env/test/group_vars/global.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/test/group_vars/global.yml) and [env/main/group_vars/global.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/main/group_vars/global.yml).)

1. Clone the infrastructure playbook to your local computer.
```bash
git clone https://github.com/usegalaxy-no/infrastructure-playbook 
```
If you already have a clone of the repository, you can just `git pull` the latest changes.

2.  Make sure you have added the Ansible vault password to the file `env/test/vault_password`.
3.  Locate the variable `galaxy_admin` in the file `env/test/group_vars/global.yml` and find its decrypted value. This can for instance be done by executing the following command within the `env/test` directory:
```bash
ansible galaxyserver -m debug -a var='galaxy_admin' -e "@group_vars/global.yml"
```

4. The value of the `galaxy_admin` variable should be a comma-separated list of Galaxy user IDs (email addresses). Add the ID of the new admin user to this list and encrypt the variable again.


- Encrypt the value.
- Run the galaxy.yml playbook from env/test: `ansible-playbook galaxy.yml`.
- Commit your modified file(s) back to the git repo.

PS: Replace `test` with `main` for production site.