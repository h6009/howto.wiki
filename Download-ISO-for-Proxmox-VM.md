This tutorial make on Proxmox server

You will need **wget**, so make sure that the proxmox server installed the packages.

1. `apt install wget`

The default directory stored all the iso image is: 

`/var/lib/vz/template/iso`

So what you need todo: 

2. `cd /var/lib/vz/template/iso`

3. `wget http://releases.ubuntu.com/16.04/ubuntu-16.04.5-server-amd64.iso`

OK, now you can go to Proxmox server and create your VM with the iso image that you has just downloaded.