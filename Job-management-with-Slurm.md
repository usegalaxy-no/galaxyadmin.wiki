Most of the jobs on UseGalaxy.no will be managed by Slurm and run inside a Singularity container containing the dependencies required by the tool.   
 
  * slurm.usegalaxy.no ➤
  * nrec2.usegalaxy.no ==>
  * ecc_1_.usegalaxy.no ==> 


## Some useful Slurm commands

### sinfo
The `sinfo` command will display information about Slurm nodes and partitions, including the _state of each node_

```bash
sysadmin@usegalaxy ~ $ sinfo

PARTITION             AVAIL  TIMELIMIT  NODES  STATE NODELIST
usegalaxy_production*    up   infinite      1  down* ecc3.usegalaxy.no
usegalaxy_production*    up   infinite      1    mix slurm.usegalaxy.no
usegalaxy_production*    up   infinite      3   idle ecc1.usegalaxy.no,ecc2.usegalaxy.no,nrec2.usegalaxy.no
```
**Some common node states** ([exhaustive list](https://slurm.schedmd.com/sinfo.html#SECTION_NODE-STATE-CODES))

  * idle : No jobs are currently running on the node
  * mix : The node is currently running jobs, but it has capacity to run more
  * drain : The node will not accept new jobs but will complete the jobs currently running on the node
  * down : The node is down and will not run any jobs




## Slurm configuration