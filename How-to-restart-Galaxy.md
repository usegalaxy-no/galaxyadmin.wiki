Login to the usegalaxy server as "sysadmin" with SSH [[Howto?]](How-to-ssh) and run one of the following commands

### Restarting Galaxy
```bash
sudo systemctl restart galaxy
```

### Starting Galaxy
```bash
sudo systemctl start galaxy
```

### Stopping Galaxy
```bash
sudo systemctl stop galaxy
```

### Checking the status of Galaxy
```bash
sudo systemctl status galaxy
```

## Reports server
The reports server can be restarted with 
```bash
sudo systemctl restart galaxy-reports
```
