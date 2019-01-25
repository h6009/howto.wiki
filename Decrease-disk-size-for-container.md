1. Backup the container
```
vzdump --dumpdir /tmp/ --mode suspend 150
```
2. Remove the container from Proxmox web interface or command.

3. Resize become **8GB**
```
pct restore 150 /tmp/vzdump-lxc-150-2019_01_25-07_42_09.tar --rootfs local:8
```