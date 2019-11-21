<!-- 
NOTE TO EDITORS

Please do not blindly modify this page. Corrections are always welcome, but when adding new platforms or instructions please contact the Sonarr team first by posting on our forum or opening a Github issue to discuss the change first.

NOTE TO EDITORS
-->
* [Systemd](#systemd)
* [Upstart (/etc/init)](#upstart-ubuntu-based-distros-prior-to-1604)
* [LSB style init-script (/etc/init.d)](#lsb-style-init-script-debianubuntu)
* [init.d script (Debian)](#initd-script-debian)
* [RC.Local](#rclocal) 
* [FreeBSD/FreeNAS](#freebsdfreenas)

***

### Systemd

Most Linux distributions have moved to [systemd](https://www.freedesktop.org/wiki/Software/systemd/), which is much simpler and does not involve bash scripts. Instead, it uses relatively short configuration files with a variety of options.

**Create the service file**

Create and edit the `sonarr.service` file in `/etc/systemd/system/`, where non-package `.service` files are kept.

```bash
sudo nano /etc/systemd/system/sonarr.service`
```

**Add and edit this example `sonarr.service` unit**

_Be *sure* to modify the user, group, path to the `mono` binary and install directory._

```
[Unit]
Description=Sonarr Daemon
After=network.target

[Service]
# Change and/or create the required user and group.
User=sonarr
Group=sonarr

# The UMask parameter controls the permissions of folders and files created.
#UMask=002

# The -data=/path argument can be used to force the config/db folder
ExecStart=/usr/bin/mono --debug /opt/NzbDrone/NzbDrone.exe -nobrowser

Type=simple
TimeoutStopSec=20
KillMode=process
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

**Enable and start Sonarr**

```bash
sudo systemctl enable --now sonarr.service
```
**Check status of Sonarr**
    
```bash
sudo systemctl status sonarr.service
```
### Upstart (Ubuntu based distros prior to 16.04)
Using Upstart allows for more advanced features, such as start/stop and automatic restart if it crashes.

**Create the NzbDrone Upstart config file**
       
    sudo edit /etc/init/nzbdrone.conf

**Paste in the following code, changing the username (right click if using terminal)**
```bash
author "Simon Tallmyr - Nosscire"
description "Upstart Script to run Sonarr as a service on Ubuntu/Debian based systems, as well as others"

#Set username for the process. Should probably be what you use for logging in
setuid yourusername

env DIR=/opt/NzbDrone
#This is the install directory. If you installed using a deb package or the Sonarr Repository you do not need to change this

setgid nogroup
start on runlevel [2345]
stop on runlevel [016]

respawn

exec mono --debug $DIR/NzbDrone.exe

```

Press <kbd>Ctrl</kbd>+<kbd>X</kbd> then <kbd>y</kbd> to save (assuming you're using nano).

**Start Sonarr**

	sudo start nzbdrone


### LSB style init-script (Debian/Ubuntu)

1) `sudo edit /etc/init.d/nzbdrone`

2) Paste the following: (change the user/group to not be root. See the security note in the next section.)
```bash	

#!/bin/bash
     
### BEGIN INIT INFO
# Provides:          nzbdrone
# Required-Start:    $local_fs $network $remote_fs
# Required-Stop:     $local_fs $network $remote_fs
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: nzbdrone
# Description:       Sonarr
### END INIT INFO
     
    . /lib/lsb/init-functions
     
    #set -e
     
    NAME=nzbdrone
    DESC="Sonarr"
    MONO=$(which mono)
     
    DAEMON=/opt/NzbDrone/NzbDrone.exe
    DAEMONOPTS=""
     
    PIDDIR=/var/run/${NAME}
    PIDFILE=${PIDDIR}/${NAME}.pid
     
    RUNASUSER=sonarr
    RUNASGROUP=sonarr
    RUNAS=$RUNASUSER:$RUNASGROUP

    DATADIR=/home/$RUNASUSER/
     
    if ! [ -r ${DAEMON} ]; then echo "Can't read: ${DAEMON}" 2>&1; exit 1; fi
    if ! [ -x ${MONO} ]; then echo "Not executable: ${MONO}" 2>&1; exit 1; fi
    if ! [ -d ${DATADIR} ]; then echo "No such directory: ${DATADIR}" 2>&1; exit 1; fi
     
    if [ ! -d ${PIDDIR} ]; then
            mkdir -p ${PIDDIR}; chown ${RUNASUSER}:root ${PIDDIR}; chmod 0750 ${PIDDIR};
    fi
     
    do_start() {
            RETVAL=1
            if [ -e ${PIDFILE} ]; then
                    if ! kill -0 $(cat ${PIDFILE}) &> /dev/null; then
                            rm -f $PIDFILE
                    fi
            fi
     
            log_daemon_msg "Starting ${DESC}" "${NAME}"
            if pgrep -f "^${MONO} ${DAEMON}" > /dev/null 2>&1; then
                    log_progress_msg "(already running?)"
            else
                    start-stop-daemon -q -d ${DATADIR} -c $RUNAS --start --background --make-pidfile --pidfile $PIDFILE --exec $MONO -- $DAEMON $DAEMON_OPTS
                    RETVAL=$?
            fi
            log_end_msg $RETVAL
    }
    do_stop() {
            RETVAL=1
            log_daemon_msg "Stopping ${DESC}" "${NAME}"
            if ! pgrep -f "^${MONO} ${DAEMON}" > /dev/null 2>&1; then
                    log_progress_msg "(not running?)"
            else
                    start-stop-daemon -q --stop --pidfile $PIDFILE --retry 15
                    RETVAL=$?
            fi
            log_end_msg $RETVAL
     
    }
     
    case "$1" in
      start)
            do_start
       ;;
      stop)
            do_stop
       ;;
     
      status)
            status_of_proc -p $PIDFILE $DAEMON $NAME && exit 0 || exit $?
       ;;
     
      restart|force-reload)
            do_stop;
            do_start;
       ;;
      *)
            N=/etc/init.d/$NAME
            echo "Usage: $0 {start|stop|status|restart|force-reload}" >&2
            exit 1
       ;;
    esac
     
    exit 0
```
3) Press <kbd>Ctrl</kbd>+<kbd>X</kbd> then <kbd>y</kbd> to save.

4) `sudo insserv -v nzbdrone`

Note: May need to run `sudo ln -s /usr/lib/insserv/insserv /sbin/insserv` first if insserv is not found.

5) `sudo /etc/init.d/nzbdrone start`

Note: The script by default runs as root. I suggest adding an nzbdrone user (`useradd -m -d /var/lib/nzbdrone --gid nogroup nzbdrone`) and adjusting the script so that RUNASUSER=nzbdrone & RUNASGROUP=nogroup.

Please see [here](https://github.com/Sonarr/Sonarr/wiki/Autostart-on-Debian) for a security note.

### init.d script (Debian)

Please see [here](https://github.com/Sonarr/Sonarr/wiki/Autostart-on-Debian) for an alternate init.d script.

### RC.Local

**Please Note: This is not the most elegant solution but it works**

**This Method Provided by:** protocol77

Please see [RC.Local Alternative](https://github.com/Sonarr/Sonarr/wiki/RC.Local-Alternative-How-To's)

### FreeBSD/FreeNAS ###
https://raw.github.com/tofagerl/freedrone/master/nzbdrone