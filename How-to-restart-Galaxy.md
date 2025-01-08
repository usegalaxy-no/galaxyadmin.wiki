Before Galaxy version 22.01, we had one Galaxy master process that started up all the web handler and job handler processes. Galaxy 22.01 introduced several new services (such as [Celery](https://docs.celeryq.dev/en/stable/index.html) and [TusD](https://github.com/tus/tusd?tab=readme-ov-file#tusd)) and also a new process manager called [Gravity](https://github.com/galaxyproject/gravity) to control them. Gravity in turn relied on [Supervisor](http://supervisord.org/) to start and stop the other processes. With version 23.0+, Gravity can either use Supervisor or [SystemD](https://systemd.io/) as the underlying process manager. On UseGalaxy.no we are using the latter, and the services are now controlled directly by SystemD (with configuration files in "/etc/systemd/system"). Gravity is no longer run as a continuous service but is only invoked to make changes to the configurations of the other services.

[Log in](How-to-ssh) to the usegalaxy.no server as "sysadmin" with SSH  and run one of the following commands


### Starting, stopping and restarting SystemD services
```bash
sudo systemctl start|stop|restart <service-name>
```
The services that are managed by Gravity are the following (they all have "galaxy-" prefix).   

* `galaxy-gunicorn`  - Web handlers
* `galaxy-celery`  - Celery is a distributed task queue performing small tasks that are not tool jobs
* `galaxy-celery-beat`  - Celery's scheduler
* `galaxy-tusd`   - TusD is used for file uploads
* `galaxy-handler@N`  - Job handlers for tool jobs. N is currently an integer between 0 and 1

Note that Galaxy also relies on [lots of other services](A-list-of-all-services-needed-by-Galaxy) that are not part of Galaxy itself and are not managed by Gravity. Most of these are managed by SystemD as well and can be controlled with the same commands as above.

### Starting, stopping and restarting all Galaxy services

The services listed above are grouped into a SystemD [target](https://www.freedesktop.org/software/systemd/man/latest/systemd.target.html), so it is possible to start/stop/restart all of them at once with the command:

```bash
sudo systemctl start|stop|restart galaxy.target
```

### Checking the status of a service

You can check the status of a SystemD service with this command:

```bash
sudo systemctl status <service-name>
```

### Changing service configurations

Configuration changes to the Galaxy services are mostly done in the file `/srv/galaxy/config/galaxy.yml`. Some changes only require you to restart the affected service afterwards. For instance, to increase the number of Gunicorn web handlers, simply increase the number of "workers" under `gravity:gunicorn:` in the configuration file and restart Gunicorn with `sudo systemctl restart galaxy-gunicorn`.

However, if you want to add/remove services or increase the number of dynamic job handler processes, you must re-generate the SystemD service files afterwards with Gravity by running the following command:

```bash
sudo /srv/galaxy/venv/bin/galaxyctl -c /srv/galaxy/config/galaxy.yml update
```

### Rebuilding the Galaxy client
The Galaxy client interface is mostly based on [Vue](https://vuejs.org/) and some legacy [Mako-templates](https://www.makotemplates.org/). If you need to [rebuild the client](https://github.com/galaxyproject/galaxy/blob/dev/client/README.md), for some reason (e.g. if you have made local changes to the client source files), you can do so by running the following commands when logged in as the "sysadmin" user.

```bash
cd /srv/galaxy/server
source /srv/galaxy/venv/bin/activate
sudo -E env PATH=$PATH make client-production
```
