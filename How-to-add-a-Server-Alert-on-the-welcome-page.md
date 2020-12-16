Log in as "sysadmin" to the usegalaxy server with SSH [[Howto?]](How-to-ssh) and open the following file in a text editor (as _sudo_)
`/srv/galaxy/server/static/server_alerts.json`

This file defines the current Server Alerts as a list of JSON objects. You can modify one of the existing alerts of just add new ones to the list.
```json
[
  {
    "title" : "Server Maintenance Alert",
    "text"  : "UseGalaxy.no will be upgraded to version 20.09 on <b>Friday, 11 December at 9:30</b>.<br>The process may take up to an hour, and some downtime is to be expected during this period. Jobs that have been started before this t
ime should not be affected.",
    "color" : "red",
    "show"  : false
  }
  ,
  {
    "title" : "Galaxy version upgrade",
    "text"  : "UseGalaxy.no has now been upgraded to version 20.09.<br>New features include the ability to upload data directly from the tool form and support for multimedia files. Visit <a href='https://docs.galaxyproject.org/en/master/
releases/20.09_announce_user.html' target='_blank'>this page</a> for more information.",
    "color" : "green",
    "show"  : true
  }
]
```

**Date Format**

Dates can be in one of the following two formats. Note that the "T" in the middle of the second line is a literal "T", whereas all the other letters are placeholders for integer numbers
* YYYY-MM-DD
* YYYY-MM-DD`T`HH:mm