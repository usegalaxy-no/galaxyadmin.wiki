Login to the usegalaxy server as "sysadmin" with SSH [[Howto?]](xxx) and run one of the following commands

### Restarting Galaxy (if it is running already)
```bash
sudu systemctl restart galaxy
```

### Starting Galaxy (if it is _not running_ already)
```bash
sudu systemctl start galaxy
```

### Stopping Galaxy
```bash
sudu systemctl stop galaxy
```

### Checking the status of Galaxy
```bash
sudu systemctl status galaxy
```


