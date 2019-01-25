**Step 1**: Backup the container

```
vzdump --dumpdir /tmp/ --mode stop 150
```

You can backup as a command or web interface.

If you backup via web interface, the file will storage in: 

`/var/lib/vz/dump/vzdump-lxc-150...tar.gz`

**Step 2**: Remove the container from Proxmox web interface or command.

You can remove via command or web interface.

**Step 3**: Resize become **8GB**

```
pct restore 150 /tmp/vzdump-lxc-150-2019_01_25-07_42_09.tar --rootfs local:8
```

**Note:**

Becarefull when choose storage, example here is **local**, but could be on your server is **local-lvm** or something else. So you should look this first after begin remove the container.
