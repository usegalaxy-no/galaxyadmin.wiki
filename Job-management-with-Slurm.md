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
```bash
sysadmin@usegalaxy ~ $ sinfo --long --Node
Fri Dec 10 15:02:10 2021
NODELIST            NODES             PARTITION       STATE CPUS    S:C:T MEMORY TMP_DISK WEIGHT AVAIL_FE REASON
ecc1.usegalaxy.no       1 usegalaxy_production*        idle 32     32:1:1 257785        0      1   (null) none
ecc2.usegalaxy.no       1 usegalaxy_production*        idle 32     32:1:1 257785        0      1   (null) none
ecc3.usegalaxy.no       1 usegalaxy_production*       down* 32     32:1:1 257785        0      1   (null) Not responding
nrec2.usegalaxy.no      1 usegalaxy_production*        idle 32     32:1:1 128769        0      1   (null) none
slurm.usegalaxy.no      1 usegalaxy_production*       mixed 20     20:1:1 201342        0      1   (null) none
```

**Some common node states** ([exhaustive list](https://slurm.schedmd.com/sinfo.html#SECTION_NODE-STATE-CODES))

  * **idle** : No jobs are currently running on the node
  * **alloc** : All the CPUs on the node are allocated to jobs and it cannot run more until some have completed
  * **mix** : The node is currently running jobs but it still has capacity to run more
  * **drain** : The node will not accept new jobs but will complete the jobs currently running
  * **down** : The node is unavailable for use and no jobs can run on it

An asterisk `*` after the state means that the node is not responding.

### scontrol
The `scontrol [command]` command ...

```bash
sysadmin@usegalaxy ~ $ scontrol [command]
```

### squeue
The `squeue` command shows information about jobs located in the Slurm scheduling queue, including currently running jobs and jobs still waiting to be run.

```bash
sysadmin@usegalaxy ~ $ squeue

  JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
 130806 usegalaxy g139875_   galaxy  R       6:32      1 slurm.usegalaxy.no
```
([list of job state codes](https://slurm.schedmd.com/squeue.html#SECTION_JOB-STATE-CODES))

### scancel
Running jobs can be cancelled with the `scancel <jobID>` command, which must be run as `sudo`.

```bash
sysadmin@usegalaxy ~ $ squeue
   JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
  130807 usegalaxy g139876_   galaxy  R   23:49:11      1 slurm.usegalaxy.no

sysadmin@usegalaxy ~ $ scancel 130807
scancel: error: Kill job error on job id 130807: Access/permission denied

sysadmin@usegalaxy ~ $ sudo scancel 130807

sysadmin@usegalaxy ~ $ squeue
   JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
```

### sacct
The `sacct` command ...

```bash
sysadmin@usegalaxy ~ $ sacct
```

## Slurm configuration


