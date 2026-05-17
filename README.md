# Installation
```
install -m 755 mount.vitastorfs /sbin/mount.vitastorfs
```

# Usage
## From shell
```
mount -t vitastorfs isofs /mnt/pve/isofs -o pool=iso_data
```

## From fstab
```
isofs  /mnt/pve/isofs  vitastorfs  pool=iso_data,fs=isofs,_netdev  0 0
```
