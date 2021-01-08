SSH access is provided by the Ansible playbook [https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/system.yml](system.yml).

- Clone https://github.com/usegalaxy-no/infrastructure-playbook to your local computer.
- Make sure you have added the Ansible vault password to `env/test/vault_password`.
- Decrypt the file `env/common/files/ssh/galaxyadmin/authorized_keys.vault` and add the new public ssh key.
- Encrypt the file after modification. (Make really sure you encrypt it!)
- Run the system.yml playbook from env/test: `ansible-playbook system.yml --tags "users"` (replace test with main for production site)
- Commit your modified files back to the git repo.