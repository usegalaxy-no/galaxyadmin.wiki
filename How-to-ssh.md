# How to ssh into usegalaxy.no servers

## Preparations/background
* Only key based ssh login is allowed.
* Your public key needs to be entered into the playbook so it will be installed as a valid key for the 'galaxyadmin' user on the different relevant hosts (both in the test stack and the prod stack)
  * For now Kim and Torfinn will need to update the playbooks for this, contact them directly to have your key added.

## How to connect example
* First do `ssh galaxyadmin@test.usegalaxy.no` (or alternatively use the -i option to specify the exact private key you should connect with. Can also be configured in your .ssh/config file so you don't have to specify it each time).
* then `sudo -su galaxy` to become the galaxy user the services are running as (the galaxyadmin user is just used to connect, not to maintain/operate the services themselves).

## The servers
### Production stack 
* `usegalaxy.no`  (Galaxy server and NginX web proxy)
* `data.usegalaxy.no`  (Postgres database and local CVMFS)
* `slurm.usegalaxy.no`  (Compute node)

### Test stack
* `test.usegalaxy.no`  (Galaxy server and NginX web proxy)
* `data.test.usegalaxy.no`  (Postgres database and local CVMFS)
* `slurm.test.usegalaxy.no`  (Compute node)

## The users
It is possible to login as one of the following OS users (if your SSH key has been added for that user [[Howto?](How-to-grant-SSH-access-to-the-servers)])
* `galaxyadmin` 
* `sysadmin` 