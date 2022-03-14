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
  * **alloc** : All the CPUs on the node are allocated to jobs and it cannot accept more until some have completed
  * **mix** : The node is currently running jobs but it still has capacity to run more
  * **drain** : The node will not accept new jobs but will complete the jobs currently running
  * **down** : The node is unavailable for use and no jobs can run on it

An asterisk `*` after the state means that the node is not responding.

### scontrol
The `scontrol [command]` command is used to view or modify Slurm configuration, including job, job step, node, partition, reservation, and overall system configuration. This must be run as `sudo`.

If you need to take down a node, you can use the `scontrol update` command to set the _state_ of the node to _down_ or _drain_. The former will immediately take down the node and kill all currently running jobs, while the latter will allow running jobs to finnish but new jobs will not be assigned to this node.

```bash
sysadmin@usegalaxy ~ $ sudo scontrol update nodename=<node> state=drain reason='problems with this node'
```
If a node is currently in a _drain_ or _down_ state, you can bring it up again by setting the state to _resume_.

```bash
sysadmin@usegalaxy ~ $ sudo scontrol update nodename=<node> state=resume
```

If a job has been queued but is not starting because the required resources are not available (it is in _pending_ state), you can force the job to start with a new set of requirements with the following command:

```bash
sysadmin@usegalaxy ~ $ sudo scontrol update job=<jobID> numcpus=<cores> minmemorynode=<MB>
```
This can be especially useful on the test server, where each compute node only has 4 cores and 15 GB memory. The same "tool_destinations.yaml" configuration file is used on both test and production, and many of the tools are configured to require more resources than this and will thus fail to run on the test server. Specifying a lower number of CPUs and less memory will allow the job to be run on the test server anyway. 

If a job fails on a node, it can be "held" by Slurm rather than being queued on a different node ("launch failed requeued held"). In this case, you can use the _release_ command to start the job again. (Likewise, you can intentially _hold_ a pending job to prevent it from running with the `hold` command)

```bash
sysadmin@usegalaxy ~ $ sudo scontrol release <jobID>
```

The _requeue_ command will put a running, suspended or finished job back into _pending_ state, so it will execute again when resources become available.

```bash
sysadmin@usegalaxy ~ $ sudo scontrol requeue <jobID>
```

### squeue
The `squeue` command shows information about jobs located in the Slurm scheduling queue, including currently running jobs and jobs still waiting to be run.

```bash
sysadmin@usegalaxy ~ $ squeue

  JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
 130806 usegalaxy g139875_   galaxy  R       6:32      1 slurm.usegalaxy.no
```
The "R" in the fifth column (STATE) means the job is currently running. If the job is still waiting for resources to become available, the state will be "PD" (pending). For the meaning of other states, see this [list of job state codes](https://slurm.schedmd.com/squeue.html#SECTION_JOB-STATE-CODES).

### scancel
Running jobs can be cancelled with the `scancel <jobID>` command. This must be run as `sudo`.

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


