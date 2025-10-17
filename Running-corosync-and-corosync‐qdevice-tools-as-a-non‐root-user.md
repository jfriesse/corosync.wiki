# Corosync
Moved to [Running corosync tools as a non‐root user](https://github.com/corosync/corosync/wiki/Running-corosync-tools-as-a-non%E2%80%90root-user).

# Corosync-qnetd
Corosync-qnetd access level is purely based on file access rights for `corosync-qnetd.sock` file (by default `/var/run/corosync-qnetd/corosync-qnetd.sock`). So there are no issues with real gid as for `corosync`.

At least Fedora/CentOS/RHEL is using `coroqnetd` uid and gid for running `corosync-qnetd` daemon, so it is possible to use `coroqnetd` user for running `corosync-qnetd-tool`.

```
[root@vmfed-n06 ~]# sudo -u coroqnetd corosync-qnetd-tool -s
QNetd address:			*:5403
TLS:				Supported (client certificate required)
Connected clients:		0
Connected clusters:		0
```

To also allow different user, it is needed to change default umask used to create socket file. Edit `/etc/sysconfig/corosync-qnetd` and change `COROSYNC_QNETD_OPTIONS` to contain advanced option `local_socket_umask`

```
[root@vmfed-n06 sysconfig]# cat /etc/sysconfig/corosync-qnetd 
# Corosync Qdevice Network daemon init script configuration file

# COROSYNC_QNETD_OPTIONS specifies options passed to corosync-qnetd command
# (default is no options).
# See "man corosync-qnetd" for detailed descriptions of the options.
COROSYNC_QNETD_OPTIONS="-S local_socket_umask=007"

# COROSYNC_QNETD_RUNAS specifies user under which qnetd daemon should be running
# (not set or empty is default and means "user who executes init script")
# Make sure to set correct owner of directories /etc/corosync/qnetd and
# /var/run/corosync-qnetd
# This has no effect if systemd unit is used (you have to change unit file)
COROSYNC_QNETD_RUNAS=""
```

restart `corosync-qnetd` service and make user member of `coroqnetd` group (it is possible to use both primary and additional groups).

```
[testuser5@vmfed-n06 ~]$ id
uid=1005(testuser5) gid=988(coroqnetd) groups=988(coroqnetd) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
[testuser5@vmfed-n06 ~]$ corosync-qnetd-tool -s
QNetd address:			*:5403
TLS:				Supported (client certificate required)
Connected clients:		0
Connected clusters:		0
```

```
[testuser@vmfed-n06 ~]$ id
uid=1001(testuser) gid=1001(testuser) groups=1001(testuser),988(coroqnetd) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
[testuser@vmfed-n06 ~]$ corosync-qnetd-tool -s
QNetd address:			*:5403
TLS:				Supported (client certificate required)
Connected clients:		0
Connected clusters:		0
```

If coorsync-qnetd is not running as a `coroqnetd` it becomes a bit more complicated and method similar to `corosync-qdevice` has to be used.

# Corosync-qdevice
