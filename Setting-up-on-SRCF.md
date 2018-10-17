# How to start gunicorn on SRCF

Must be logged in to webserver.srcf.net as a user who's part of the `exeats` group.

`cd ~/exeats/repo/src`

`source ~/exeats/env/bin/activate`

`gunicorn --bind 0.0.0.0:55080 exeatsproject.wsgi --daemon --reload --timeout 60`

to stop:

`pkill gunicorn`

