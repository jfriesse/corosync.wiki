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

To also allow access for different user, it is needed to change default umask used to create socket file. Edit `/etc/sysconfig/corosync-qnetd` and change `COROSYNC_QNETD_OPTIONS` to contain advanced option `local_socket_umask`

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

If coorsync-qnetd is not running as a `coroqnetd` more configuration changes is needed similarly as for `corosync-qdevice`.

# Corosync-qdevice
Corosync-qdevice access level is similarly as corosync-qnetd purely based on file access rights for `corosync-qdevice.sock` file (by default `/var/run/corosync-qdevice/corosync-qdevice.sock`), but because daemon is running as a root user, more configuration is needed.

Similarly as with `corosync-qnetd`, it is required to use `local_socket_umask` option, but also change of socket file gid via `local_socket_gid` option is needed.

In this example `haclient` group is used.

First edit/create `/etc/sysconfig/corosync-device` file

```
[root@vmfed-n06 sysconfig]# cat /etc/sysconfig/corosync-qdevice 
# Corosync Qdevice daemon init script configuration file

# COROSYNC_QDEVICE_OPTIONS specifies options passed to corosync-qdevice command
# (default is no options).
# See "man corosync-qdevice" for detailed descriptions of the options.
COROSYNC_QDEVICE_OPTIONS="-S local_socket_umask=007 -S local_socket_gid=haclient"
```

This makes socket file itself accessible by `haclient` group, but parent directory is still not accessible. To change it for systemd based distributions, edit `corosync-qdevice.service` and change `RuntimeDirectoryMode` to `0771` or drop-in functionality.

```
[root@vmfed-n06 ~]# echo -e "[Service]\nRuntimeDirectoryMode=0771\n" | systemctl edit --stdin corosync-qdevice.service
Successfully installed edited file '/etc/systemd/system/corosync-qdevice.service.d/override.conf'.
[root@vmfed-n06 ~]# cat '/etc/systemd/system/corosync-qdevice.service.d/override.conf'
[Service]
RuntimeDirectoryMode=0771
```

For non-systemd based distribution, it is required to change init script line where `/var/run/corosync-qdevice` directory is created - for example init script shipped in corosync-qdevice tarball (`init/corosync-qdevice`) required line to change is 131 (`chmod 0770 "/var/run/corosync-qdevice"`).

Restart `corosync-qdevice` service and it should be possible to use any non-root user account belonging to `haclient` group (it doesn't matter if group is primary or additional).

```
[testuser3@vmfed-n06 ~]$ id
uid=1003(testuser3) gid=189(haclient) groups=189(haclient) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
[testuser3@vmfed-n06 ~]$ corosync-qdevice-tool -s
Qdevice information
-------------------
Model:			Net
...
```

```[testuser4@vmfed-n06 ~]$ id
uid=1004(testuser4) gid=1004(testuser4) groups=1004(testuser4),189(haclient) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
[testuser4@vmfed-n06 ~]$ corosync-qdevice-tool -s
Qdevice information
-------------------
Model:			Net
Node ID:		1
...
```
