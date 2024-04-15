# usegalaxy.no

|service|description|Ports|
|-------|-----------|-----:|
|galaxy-gunicorn|The Galaxy web application. Handles incoming that are relayed by the NGINX web proxy| |
|galaxy-celery|Distributed task queue that performs small tasks for Galaxy that are not tool jobs| |
|galaxy-celery-beat|Celery's scheduler| |
|galaxy-tusd|TusD handles uploads from the users' local machines| |
|galaxy-handler@N|Galaxy job handlers. N is an integer between 0 and 1. These handlers do pre- and post-processing of jobs that are submitted to the Slurm cluster| |
|NGINX|A web server that proxies several services on the main node, including the Galaxy web handlers (Gunicorn), Flower |80, 443 |

