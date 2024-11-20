# Corosync
Corosync daemon needs to be executed as a root user service, but client applications (including `corosync-cmapctl`, `corosync-quorumtool`) can be executed by arbitrary user when properly configured.

### Configuration
To allow access of specific user/group, there exists multiple methods. Each of method can be used standalone or they can be combined.

#### Method 1 - Edit `corosync.conf`
This method requires to add `uidgid` section into `corosync.conf` file. `uidgid` section can contain `uid` and/or `gid`. There can be multiple uidgid sections. So following `corosync.conf` allows access for `testuser` user, `testgroup` group and `testuser2` and `testuser2` group

```
...

uidgid {
    uid: testuser
}

uidgid {
    gid: testuser
}

uidgid {
    uid: testuser2
    gid: testuser2
}
```

Reload of configuration is needed to make changes applied (either start/restart corosync daemon or simply issue `corosync-cfgtool -R` on one of the nodes)

#### Method 2 - Drop file into `/etc/corosync/uidgid.d` directory 
This method requires to drop `*.conf` named file into `/etc/corosync/uidgid.d` directory. Such file has same syntax as `corosync.conf` but can contain only `uidgid` sections.
```
#  cat /etc/corosync/uidgid.d/testuser.conf 
uidgid {
    uid: testuser2
    gid: testuser2
}
```

allows access of `testuser2`.

Reload of corosync configuration is needed.

#### Method 3 - Change cmap keys
This method allows changing of user/group access dynamically. It is used by `pacemaker` which automatically adds group `haclient`. To allow `testuser` user access run `corosync-cmapctl -s "uidgid.uid.$(id -u testuser)" u8 1`, for `testuser` group run `corosync-cmapctl -s "uidgid.gid.$(id -g testuser)" u8 1`

This change applies alive (so reload of configuration is not needed) and it is lost on Corosync restart.

### Checking what users/groups are allowed to access corosync
`corosync-cmapctl` can be used to check what users/groups are allowed to access corosync. Running `corosync-cmapctl | grep 'uidgid\.'` displays output similar to
```
uidgid.config.gid.1002 (u8) = 1
uidgid.config.uid.1002 (u8) = 1
uidgid.gid.1001 (u8) = 1
uidgid.gid.189 (u8) = 1
uidgid.uid.1001 (u8) = 1
```

This means there was uid and gid 1002 (testuser2) added in config file (that's why it has `config` prefix, for more information see `cmap_keys(7)`), uid/gid 1001 (testuser) added dynamically and there is pacemaker running which added gid 189.

### Groups
Group level access is slightly more complicated than user level access. Corosync daemon uses libqb and libqb passes only real uid and gid. So for group level access user has to either have allowed group as a primary one or use method (like `sg`, `newgrp`, `su`, ...) to change real gid.

So following will work:
1. `testuser3` with primary group `haclient` and pacemaker running.
```
[testuser3@vmfed-n06 ~]$ id
uid=1003(testuser3) gid=189(haclient) groups=189(haclient) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023

[testuser3@vmfed-n06 ~]$ corosync-cmapctl | grep 'uidgid\.'
uidgid.gid.189 (u8) = 1
```

2. `testuser4` with primary group `testuser4` and `haclient` as an additional group
```
[testuser4@vmfed-n06 ~]$ id
uid=1004(testuser4) gid=1004(testuser4) groups=1004(testuser4),189(haclient) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
[testuser4@vmfed-n06 ~]$ corosync-cmapctl | grep 'uidgid\.'
Failed to initialize the cmap API. Error CS_ERR_ACCESS
[testuser4@vmfed-n06 ~]$ sg haclient 'corosync-cmapctl' | grep 'uidgid\.'
uidgid.gid.189 (u8) = 1
```

<!--- 
# Corosync-qnetd
Corosync-qnetd access level is purely based on file access rights for `corosync-qnetd.sock` file (by default `/var/run/corosync-qnetd/corosync-qnetd.sock`). So there are no issues with real gid as for `corosync`.

At least Fedora/CentOS/RHEL is using `coroqnetd` uid and gid for running `corosync-qnetd` daemon. So to allow `testuser4` access `corosync-qnetd-tool` it's possible to add additional group `coroqnetd`
--->
