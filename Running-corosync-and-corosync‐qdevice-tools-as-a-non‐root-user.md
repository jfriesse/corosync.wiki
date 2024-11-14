# Corosync
Corosync daemon needs to be executed as a root user service, but client applications (including `corosync-cmapctl`, `corosync-quorumtool`) can be executed by arbitrary user when properly configured.

### Configuration
To allow access of specific user/group, one has to:
1. Edit `corosync.conf` and add `uidgid` section which can contain `uid` and/or `gid`. There can be multiple uidgid sections. So following `corosync.conf` allows access for `testuser` user, `testgroup` group and `testuser2` and `testuser2` group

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

2. Drop file into `/etc/corosync/uidgid.d` directory which has same syntax as `corosync.conf` but can contain only `uidgid` sections.
```
#  cat /etc/corosync/uidgid.d/testuder.conf 
uidgid {
    uid: testuser2
    gid: testuser2
}
```

allows access of `testuser2`.

3. Allow user access dynamically. This is used by `pacemaker` which automatically adds group `haclient`. To allow `testuser` user access run `corosync-cmapctl -s "uidgid.uid.$(id -u testuser)" u8 1`, for `testuser` group run `corosync-cmapctl -s "uidgid.gid.$(id -g testuser)" u8 1`

### Checking
`corosync-cmapctl` can be used to check what groups are added. Running `corosync-cmapctl | grep 'uidgid\.'` 