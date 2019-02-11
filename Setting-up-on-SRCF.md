# How to start gunicorn on SRCF

Must be logged in to webserver.srcf.net as a user who's part of the `exeats` group.

`sudo -u exeats -s`

`./societies/exeats/restart_server.sh`

This restart script is referenced in neighbouring `crontab` file which triggers it to restart after a server reboot.

## Old way

`source /societies/exeats/env/bin/activate`

`gunicorn --bind 0.0.0.0:55080 --chdir /societies/exeats/repo/src exeatsproject.wsgi --daemon --reload --timeout 60`

to stop:

`pkill gunicorn`

