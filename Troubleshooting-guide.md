### Problem: Jobs are queued but not starting (stuck in "queued" or "new" states)
- Go to the [Jobs](https://usegalaxy.no/admin/jobs) admin page in Galaxy and check that the job dispatching is not _locked_ under Job Control.
- Check the Slurm queue with the `squeue` command. If a job is listed as being in the "pending" state, it means that there is not enough cores or memory currently available to run the job. So, it will just have to wait until other jobs have completed first and enough resources have been released.
- Check the status of the compute nodes with `sinfo`. If a node is in the _drained_ or _down_ states, it will not start any new jobs. You can undrain a node with the command: `sudo` `scontrol update nodename=XXX state=resume`, where XXX is the name of the node (e.g. "slurm.usegalaxy.no" or "ecc2.usegalaxy.no"). 
- There could be other problems with Slurm as well. Check out this [troubleshooting guide](https://slurm.schedmd.com/troubleshoot.html)
- Check that the directory "/srv/galaxy/server/dependencies" has file rights `drwxr-xr-x` (755). If this is not the case, you will have to change it with `chmod 755 /srv/galaxy/server/dependencies`. (We also have a cron-job which will set these files rights regularly if they are wrong)
- If a tool has never been run before and has a unique set of dependency requirements, Galaxy will have to build a Singularity container with the required packages before running the tool. This will take time and the job will be shown as queued until this step is finished. You can [check the logs](How-to-get-information-from-the-Galaxy-logs) to see if the container is being built. 
- Sometimes a job needs to pre-process a dataset before running (for instance to uncompress the file or convert it to another format). This can potentially take a long time and the job will not be shown as "running" until this step is finished. If this is the reason the job is still "queued", you just have to wait until it is done. (You should be able to see the hidden pre-processing job in the "Jobs" list on the Admin page.)
- If a tool has specified that it needs a lot of resources to run (e.g. [CPU cores or memory](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/files/galaxy/dynamic_rules/usegalaxy/tool_destinations.yaml)) the job will be stuck in the queue until those resources are available. If no compute node is able to meet the requirements, the job will never start. You can force Slurm to run a job anyway with the command: `scontrol update job=<JobID> numcpus=<CORES> minmemorynode=<MB>`. 
- Some jobs that are in a "new" state may be part of a workflow and are just waiting for previous steps to complete before they can start. 
- If "new" jobs are still not being started and are not added to the Slurm queue (particularly "upload" jobs), it means that Galaxy has failed to pick up these new jobs for some reason. Try restarting the Galaxy server with `sudo systemctl restart galaxy`. 

### Problem: Jobs are running endlessly and not completing
- Due to issues with our current CVMFS setup, jobs that use reference datasets may take a very long time to complete. Until these problems are fixed, we just have to be patient when running these jobs.
- You can try to _requeue_ a running job with the command `sudo scontrol requeue <job_id>`. This should put the job back in the _pending_ state and it will be rerun when resources become available (which may be on the same node or a different node).
- Check that all the Slurm services are running correctly with `systemctl status <service>`. This includes the Slurm Controller (slurmctld) and Slurm Database (slurmdbd) on the main node, and the Slurm Daemon (slurmd) services on every compute nodes. Restart a service with `sudo systemctl restart <service>`, if needed.
- If a job has been running suspiciously long on Slurm without completing, inspect the jobs via the Galaxy Admin page to check that the job in question is still in a "running" state in Galaxy. (If the job was started long ago, you may have to check the jobs via the [reports server](https://usegalaxy.no/reports/) instead, since the Admin page may not list all jobs even if the cutoff time is set to a high value). If the job is listed as being in an "OK", "Error" or "Deleted" state instead of "Running", you should cancel the Slurm job manually with `sudo scancel <jobID>`.
- If something terrible has happened to Slurm services during job execution, you may end up with _runaway jobs_. You can check this with the command `sudo sacctmgr show runaway` (which also gives you the option of fixing these jobs).

### Problem: Jobs are stuck in a COMPLETING state (CG) in the Slurm queue
- First make absolutely sure that the job/process is not running at all, and that it's not just taking a long time to complete. 
- If no other jobs are running on the same compute node, you should take down the node with `sudo scontrol update nodename=XXX state=down reason=hang_proc` and then bring it back up again with `sudo scontrol update nodename=XXX state=resume`. If there are other jobs still running on the same node, you should _drain_ the node first and wait for these jobs to complete before you take down the node. [[Ref: Slurm Troubleshooting guide](https://slurm.schedmd.com/troubleshoot.html#completing)]

### Problem: One of the compute nodes is not responding
If you run the `sinfo` command and a node has a star behind its state, e.g. `idle*`, it means that the node is not responding and will not be assigned jobs.
- Try `ping`ing the node to see if it responds, or log in to the node with SSH. If that does not work, there is something wrong with the node itself or the network. If the node can be accessed normally, there is something wrong with Slurm or the Slurm configuration.
- Log into the compute node and make sure the Slurm Daemon is running with `systemctl status slurmd`. If this service is not active, start it with `sudo systemctl start slurmd`. A restart of the service might also be beneficial sometimes. (Will that affect running jobs?)
- Restarting the Slurm Controller (or even the Slurm Database) service on the main node (`usegalaxy.no`) can sometimes help: `sudo systemctl restart slurmctl` (and `sudo systemctl restart slurmdbd`). This should not affect running jobs.
- Look into the logs to see if that can point you in the right direction. The logs can be found in `/var/log/slurm/`. Check both on the main node and the compute node.
- Make sure the IP-address for the compute node is correct in `etc/slurm/slurm.conf` 
- Make sure that both the main node, which is running the Slurm controller (`usegalaxy.no`), and the compute node have identical copies of the `etc/slurm/slurm.conf` file. If these differ it could cause problems. 
- Have a look at the [Slurm troubleshooting guide](https://slurm.schedmd.com/troubleshoot.html).

### Problem: A tool that has worked previously suddenly does not work anymore
- If the job goes directly from a queued state to an error state without "running" in between, or if no informative error message is given, there could be something wrong with the compute node the job was assigned to. Try to _drain_ that node to force all new jobs to run on other nodes instead: `sudo scontrol update nodename=XXX state=drain reason=issues`, where XXX is the name of the node (e.g. "slurm.usegalaxy.no" or "ecc2.usegalaxy.no").

### Problem: import/export of histories between UseGalaxy.no and NeLS Storage does not work
If you are using the old NGA-based operations: 
- Check that both the NGA Master and 2 NGA Runner processes are running with: `systemctl list-units --type service | grep nga`. If some of these are not running, restart them with `sudo systemctl restart nga-master`, `sudo systemctl restart nga-runner@1` and `sudo systemctl restart nga-runner@2`, respectively.

### Problem: The whole Galaxy page is blank (but it seems to have been loaded)
- There could be problems loading the static resources (javascript and CSS) that are needed to dynamically generate the page contents after it has been loaded. Check the network log in your browser to see if some files return HTTP errors
- One of the disc partitions on the server may be full (check with `df -h`)

### Problem: The Galaxy server returns a "504 Gateway time-out" error
- ... solution coming ...

### Problem: The Galaxy Reports server just shows a blank page when you click on a Job ID number to show more information about a job
- This will typically happen after upgrading Galaxy. A simple restart of the Reports server with `sudo systemctl restart galaxy-reports` should fix it.