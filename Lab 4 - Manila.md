# OpenStack Manila

**Scope:** Enable and understand Shared File Systems as a Service - Manila in Openstack.

1. [Requirements](#requirements)
2. [Overview](#overview)
   1. [Manila Backends Overview](#manila-backends-overview)
   2. [Deploy Manila with Share Servers](#deploy-manila-with-share-servers)
      1. [Edit config file](#edit-config-file)
      2. [Create Shared File System](#create-shared-file-system)
      3. [Mount share to instance](#mount-share-to-instance)
   3. [Deploy Manila without Share Servers](#deploy-manila-without-share-servers)
      1. [Device Discovery \& Health Check](#device-discovery--health-check)
      2. [Create LVM physical volume and volume group](#create-lvm-physical-volume-and-volume-group)
      3. [Edit config file](#edit-config-file-1)
      4. [Create Shared File System](#create-shared-file-system-1)
      5. [Mount share to instance](#mount-share-to-instance-1)


## Requirements
- **OS:** Ubuntu; OpenStack **Yoga** (Kolla images/tag aligned).  
- A working **Kolla-Ansible AIO** control plane already exists.  
- Working Openstack services: Nova, Neutron, Cinder, Glance, Keystone
- Prefer **NVMe/SATA SSD**; USB enclosures OK for class demos, not for heavy prod.  


## Overview

Manila is the Shared File Systems service in OpenStack, providing shared file storage as a service,
It allows multiple instances to access the same storage via standard protocols (e.g., NFS, CIFS).  

| Component | Role |
|------------|------|
| manila-api | Handles API requests |
| manila-scheduler | Chooses which backend to place a share on |
| manila-share | Manages the share backend driver (e.g., NFS) |
| manila-data | Handles data service (optional) |


### Manila Backends Overview
Manila supports two main backend modes: (A) Without Share Servers and (B) With Share Servers.

**(A) Without Share Servers**
- Used when an existing file server already provides NFS or CIFS shares.
- Manila does not create share servers; it simply manages access to pre-existing shares.
- Common in production environments with dedicated storage systems.

**(B) With Share Servers (Generic Backend)**
- Manila creates share server VMs that host the NFS shares.
- Each project can have its own share server, providing isolation.
- Ideal for testing or AIO (all-in-one) lab setups.

In this lab, we will configure Manila with Share Servers (Generic Backend) and without Share Servers using LVM.


### Deploy Manila with Share Servers
In Share Server mode, Manila uses Nova (for provisioning virtual machines) and Cinder (for attaching storage volumes) to create a dedicated share server VM for each share or group of shares. These share servers act as intermediaries, hosting the actual file system (e.g., NFS, CIFS) that clients mount to access the shared storage. The process typically involves:

- Manila requesting a VM from Nova.

- Cinder providing a backend volume attached to that VM.

- The share server VM exporting the filesystem to clients via the appropriate protocol.

#### Edit config file

```bash
sudo nano /etc/kolla/globals.yml
```

Enable manila service and generic backend

```yaml
enable_manila: "yes"
enable_manila_backend_generic: "yes"
```
Next, we will edit Manila configuration. In the config file, we should define some options:

**Share driver**
In the Manila configuration, the option *driver_handles_share_servers = True* indicates that the backend driver requires a share server VM to manage shares.

**Virtual Machine Images**
The VMs used as share servers are created by Nova. Typically, the image used for creating share servers is specified by the *service_image_name* configuration option. 

```bash

# Create a manila share server image to the Image service
wget https://tarballs.opendev.org/openstack/manila-image-elements/images/manila-service-image-master.qcow2

glance image-create --name "manila-service-image" \
  --file manila-service-image-master.qcow2 \
  --disk-format qcow2 --container-format bare \
  --visibility public --progress
```

**Flavor**
In Manila configuration file, we should define which flavor will be use to create share server via *service_instance_flavor_id* option. By default Manila uses instance flavor id 100 for its file systems. 
You can check the existing Nova flavor IDs using
```bash
openstack flavor list
```
Or create new flavor
```bash
# Create a favor
nova flavor-create manila-service-flavor 100 2048 0 1
```
Now we edit the manila configuration file.
```bash
sudo nano /etc/kolla/config/manila.conf
```

```ini
[generic]
share_backend_name = GENERIC
share_driver = manila.share.drivers.generic.GenericShareDriver
driver_handles_share_servers = True
service_instance_flavor_id = 100
```
 
Re-deploy manila

kolla-ansible -i /etc/kolla/ansible/inventory/all-in-one deploy --tags manila

```bash
docker ps | grep manila
```
You should see manila services is running.


#### Create Shared File System
Before creating a share, Manila requires the definition of network zones so that it can provision share servers.

```bash 
# Create a shared network
manila share-network-create --name <SHARE_NETWORK_NAME> \
  --neutron-net-id <PRIVATE_NETWORK_ID> \
  --neutron-subnet-id <PRIVATE_NETWORK_SUBNET_ID>
```

**Create a share type name**
```bash
manila type-create <SHARE_TYPE_NAME> True
```
**Create a share**

Create a NFS share using the share network

```bash
manila create NFS 10 --name <SHARE_NAME> --share-network <SHARE_NETWORK_NAME> --share-type <SHARE_TYPE_NAME>

# Verify
manila list
# ==> the status of share should be available
```

#### Mount share to instance

Before mounting a share to instances, you should configure user access to the share

```bash
manila access-allow <SHARE_NAME> ip <INSTANCE_PRIVATE_NETWORK_IP>
```
Get export location from share
```bash
manila show <SHARE_NAME>
# => you should see the output like: export_locations | path = 10.254.0.13:/srv/manila_generic/share-5ca806d0-8354-448e-a0d8-0cce96cb08d7
```
Now you need to SSH to your VM that you want to mount the share to. 
Before mounting, you need to allow nfs on security group

```bash
openstack security group rule create --proto tcp --dst-port 2049 default
openstack security group rule create --proto udp --dst-port 2049 default
```
Then create folder and mount NFS share

```bash
# Create
mkdir ~/test_folder

# Mount the NFS share in the instance using the export location of the share
mount -v 10.254.0.13:/srv/manila_generic/share-5ca806d0-8354-448e-a0d8-0cce96cb08d7 ~/test_folder

# Verify
df -h
# => you should see the nfs mounted in the forlder ~/test_folder
```

You can create a sample file and mount share to another instance to check whether this file is available.


###  Deploy Manila without Share Servers

In Without Share Server mode, Manila does not create any dedicated share server VMs. Instead, shares are exported directly from the backend storage system, and Manila interacts with the storage backend via its driver. The process typically involves:

- Manila directly communicating with the storage backend (e.g., NFS server, CIFS/Samba server, or CephFS).

- Provisioning the share on the storage backend without involving Nova or creating a VM.

- Exporting the filesystem to clients via the appropriate protocol, as managed by the backend driver.

In the next section, we will configure Manila to use an LVM-based storage backend.

#### Device Discovery & Health Check

```bash
# Overview without loop/ram devices
lsblk -e7 -o NAME,MODEL,TRAN,SIZE,LOG-SEC,PHY-SEC,TYPE,FSTYPE,MOUNTPOINTS

# Stable IDs
ls -l /dev/disk/by-id/ | grep -E 'nvme|ata|scsi|usb' || true
# --> FInd exacrly  the devise to set for Cider (example: usb-Kingston_DataTraveler_3.0_C03FD5F2F336E17169A300AD-0:0)

# (Optional) NVMe inventory
sudo nvme list 2>/dev/null || true
```

**Pick a spare device and set variables:**
```bash
DEV=/dev/disk/by-id/REPLACE_ME_BY_ID  # e.g., DEV=/dev/disk/by-id/usb-Kingston_DataTraveler_3.0_C03FD5F2F336E17169A300AD-0:0
DISK=$(readlink -f "$DEV")            # resolves to /dev/nvme1n1 or /dev/sdX
echo "$DISK"
# --> return must something like /dev/sdx for your intend Cider storage devices 
```

**Sanity & unmount partitions:**
```bash
lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS "$DISK"
for p in $(lsblk -nrpo NAME "$DISK"); do sudo swapoff "$p" 2>/dev/null || true; done

for p in $(lsblk -nrpo NAME "$DISK"); do
  for mnt in $(findmnt -nr -o TARGET -S "$p"); do sudo umount -f "$mnt" 2>/dev/null || true; done
done

sudo udevadm settle; sleep 1

```

**(Optional) Read-only media scan (USB bridges often hide SMART):**
```bash
sudo badblocks -sv "$DISK"   # non-destructive read scan; Ctrl+C to stop
# In another terminal:
sudo dmesg -w
```
#### Create LVM physical volume and volume group 

```bash
sudo pvcreate "$DISK"

# Create Volume group
sudo vgcreate manila-volumes "$DISK"

sudo lvcreate -L 90G -n manila_generic manila-volumes
sudo mkfs.ext4 /dev/manila-volumes/manila_generic
sudo mkdir -p /srv/manila_generic
sudo mount /dev/manila-volumes/manila_generic /srv/manila_generic
```
#### Edit config file

```bash
sudo nano /etc/kolla/globals.yml
```

Enable manila lvm backend

```yaml
enable_manila: "yes"
enable_manila_backend_lvm: "yes"
```
Next, we will edit Manila configuration. In the config file, we should define some options:

**Share driver**
In the Manila configuration, the option *driver_handles_share_servers = False* indicates that the backend driver not create a share server VM.

Now we edit the manila configuration file.
```bash
sudo nano /etc/kolla/config/manila.conf
```

```ini
[generic]
share_backend_name = LVM
share_driver = manila.share.drivers.lvm.LVMShareDriver
driver_handles_share_servers = False
lvm_share_volume_group = <VOLUME_GROUP_NAME> # manila-volumes
lvm_share_export_ips = <SERVER_IP>
```

Re-deploy manila

kolla-ansible -i /etc/kolla/ansible/inventory/all-in-one deploy --tags manila

#### Create Shared File System

Similar to the configuration for Manila with Share Servers, we will now also create a share type and then create a share.

**Create a share type name**
```bash
manila type-create <SHARE_TYPE_NAME> False
```
**Create a share**

Create a NFS share using the share network

```bash
manila create NFS 10 --name <SHARE_NAME> --share-type <SHARE_TYPE_NAME>

# Verify
manila list
# ==> the status of share should be available
```

#### Mount share to instance

Before mounting a share to instances, you should configure user access to the share

```bash
manila access-allow <SHARE_NAME> ip <INSTANCE_PRIVATE_NETWORK_IP>
```
Get export location from share
```bash
manila show <SHARE_NAME>
# => you should see the output like: export_locations | path = 10.254.0.13:/srv/manila_generic/share-5ca806d0-8354-448e-a0d8-0cce96cb08d7
```
Now you need to SSH to your VM that you want to mount the share to. 
Before mounting, you need to allow nfs on security group

```bash
openstack security group rule create --proto tcp --dst-port 2049 default
openstack security group rule create --proto udp --dst-port 2049 default
```
Then create folder and mount NFS share

```bash
# Create
mkdir ~/test_folder

# Mount the NFS share in the instance using the export location of the share
mount -v 10.254.0.13:/srv/manila_generic/share-5ca806d0-8354-448e-a0d8-0cce96cb08d7 ~/test_folder

# Verify
df -h
# => you should see the nfs mounted in the forlder ~/test_folder
```

You can create a sample file and mount share to another instance to check whether this file is available.