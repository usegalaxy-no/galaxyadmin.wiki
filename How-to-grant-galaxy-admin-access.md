Galaxy admin access is configured using the Galaxy Ansible playbook [https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/galaxy.yml](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/galaxy.yml).

- Clone https://github.com/usegalaxy-no/infrastructure-playbook to your local computer.
- Make sure you have added the Ansible vault password to `env/test/vault_password`.
- Locate the variable `galaxy_admin` in the file `env/test/group_vars/global.yml`.
- Decrypt the value, and add the Galaxy ID to the value.
- Encrypt the value.
- Run the galaxy.yml playbook from env/test: `ansible-playbook galaxy.yml`.
- Commit your modified file(s) back to the git repo.

PS: Replace `test` with `main` for production site.