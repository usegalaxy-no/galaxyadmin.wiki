Most of the jobs on UseGalaxy.no will be managed by Slurm and run inside a Singularity container with the dependencies required by the tool. Our compute backend consist of 2 permanent compute nodes plus extra nodes that are dynamically added and removed by ECC on demand (at least two ECC nodes should always be active). 
 
  * slurm.usegalaxy.no ➤ Our main compute node running on a VM on our physical hardware (20 cores, 200GB memory)
  * nrec2.usegalaxy.no ➤ A permanent compute node from NREC (32 cores, 128GB memory)
  * ecc<i>N</i>.usegalaxy.no ➤ Extra dynamic nodes managed by ECC (32 cores, 257GB memory)

In addition, some special tools will run outside of Slurm on the _local_ node, which is the VM that also runs Galaxy itself (usegalaxy.no). The reason for this is that they depend on some unstated requirements which we have so far not been able to include in the default container but are available in the virtual environment that Galaxy runs in.

## Useful Slurm commands

### sinfo
The `sinfo` command will display information about nodes and partitions, including the _state_ of each node.

```bash
sysadmin@usegalaxy ~ $ sinfo

PARTITION             AVAIL  TIMELIMIT  NODES  STATE NODELIST
usegalaxy_production*    up   infinite      1  down* ecc3.usegalaxy.no
usegalaxy_production*    up   infinite      1    mix slurm.usegalaxy.no
usegalaxy_production*    up   infinite      3   idle ecc1.usegalaxy.no,ecc2.usegalaxy.no,nrec2.usegalaxy.no
```
**Some common node states** ([exhaustive list](https://slurm.schedmd.com/sinfo.html#SECTION_NODE-STATE-CODES))

  * **idle** : No jobs are currently running on the node
  * **alloc** : All the CPUs on the node are currently allocated to running jobs and it cannot run more until some jobs have completed
  * **mix** : The node is currently running jobs, but it has capacity to run more
  * **drain** : The node will not accept new jobs but will complete the jobs currently running
  * **down** : The node is unavailable for use and no jobs can run on it

An asterisk `*` after the state means that the node is not responding.

## Slurm configuration