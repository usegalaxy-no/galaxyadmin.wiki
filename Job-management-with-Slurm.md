Most of the jobs on UseGalaxy.no will be 
 
  * slurm.usegalaxy.no ==> 
  * nrec2.usegalaxy.no ==>
  * ecc_1_.usegalaxy.no ==> 


## Some useful Slurm commands

### sinfo
View information about Slurm nodes and partitions
```bash
sysadmin@usegalaxy ~ $ sinfo
```
```bash
PARTITION             AVAIL  TIMELIMIT  NODES  STATE NODELIST
usegalaxy_production*    up   infinite      1  down* ecc3.usegalaxy.no
usegalaxy_production*    up   infinite      1    mix slurm.usegalaxy.no
usegalaxy_production*    up   infinite      3   idle ecc1.usegalaxy.no,ecc2.usegalaxy.no,nrec2.usegalaxy.no
```

## Slurm configuration