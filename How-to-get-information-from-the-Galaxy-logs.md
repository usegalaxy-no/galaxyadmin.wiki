The "galaxy.log" file is not longer used for logging. Instead, Galaxy writes log entries directly to the **systemd journal**.

To see the log, login to the server with SSH and become the galaxy user [[Howto?]](How-to-ssh), then run the following command:

```bash
journalctl -u galaxy
```
If you are not the "galaxy" user, you may have to run the command with `sudo`.

You can navigate the log using space bar to show the next page, arrow keys to move up or down one line, and PageUp/PageDown to move a full page up or down. Press "Q" to exit the viewer.

You can also show the last page of the log directly with the command
```bash
journalctl -u galaxy -e
```
This will only show a limited number of lines, but you can ask for more with the `-n` option.
```bash
journalctl -u galaxy -e -n <number of lines to include>
```

"Follow mode" will display new lines dynamically as they are added to the log 
```bash
journalctl -u galaxy -f
```

## NGINX

The logs for the NGINX web proxy are written to the following files (older logs can be found in the same directory)

* /var/log/nginx/access.log
* /var/log/nginx/error.log
