# Ceph
**Scope:** Clean, production-grade enablement of **Ceph ** on an existing **All-in-One** OpenStack deployed via **Kolla-Ansible**.
## Preparation

```bash
cd /etc/kolla/ansible/inventory/
source ~/kolla-venv/bin/activate
source /etc/kolla/admin-openrc.sh
```

### Setup disk

Check the volume list
```bash
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT
```
The output should be:
```bash
output:

NAME   SIZE TYPE MOUNTPOINT
sda       150G disk
├─sda1    49G part /
├─sda2     1G part [SWAP]
├─sda3   100G part
sdb   100G disk
```
It is recommended to use a new disk for this lab (sdb). If no, We will use a new partition (ex:sda3). If it doesn't exist, create a new partition following the instructions below.

**Create new partition**
```bash
sudo fdisk /dev/sda
Press n → create new partition

Select primary type

Select number of partitions: 5

Set size: +20G (or whatever)

Press w to save.

Then check:
lsblk
```
**Verify disk is empty**
```bash
sudo lsblk -f
DISK=<YOUR_DISK> # ex: DISK=/dev/sdb
```
If the disk does not have a filesystem → can be used for Cinder/Swift.
If the disk already has a filesystem but you want to delete it → need wipefs.

Erase old traces (if any):
```bash
sudo wipefs -a "$DISK"
```
Delete Volume Group (VG)

First remove VG:

```bash
sudo vgremove ceph-vg
```

If there are Logical Volumes inside, delete them first:

```bash
sudo lvremove /dev/ceph-vg/<lv_name>
```

Then, delete Physical Volume (PV)
``` bash
sudo pvremove "$DISK"
```

### Setup Dependencies for Cephadm
```bash
sudo apt update

sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh

sudo apt install -y \
    podman \
    cephadm \
    ceph-common \
    python3-ceph-argparse \
    lvm2 \
    chrony
```
Check the cephadm and podman version

```bash
cephadm version
sudo dpkg -s cephadm | grep Version
apt policy cephadm
chronyc tracking
sudo cephadm check-host
```


## Deploy Ceph Single-Node with Cephadm

### Bootstrap Ceph Cluster

```bash
# Bootstrap new cluster 
sudo cephadm bootstrap \
    --mon-ip  <IP_ADDRESS> \
    --single-host-defaults \ 
    --skip-mon-network \
    --skip-monitoring \
    --allow-fqdn-hostname \
    --cluster-network  <SUBNET_MARK> \
    --output-dir /etc/ceph \
    --output-keyring /etc/ceph/ceph.client.admin.keyring \
    --output-config /etc/ceph/ceph.conf

```
Note:
- single-host-defaults: Optimize for single-node
- skip-mon-network: not specify network

### Verify

```bash
# Check ceph status
sudo ceph -s

# Check containers Ceph
sudo podman ps --format "table {{.Names}}\t{{.Status}}"

# Check services
sudo ceph orch ls

sudo ceph mgr services
```

### Add OSD

```bash
# list available device
sudo ceph orch device ls

sudo pvcreate "$DISK"
sudo vgcreate ceph-vg "$DISK"
sudo lvcreate -l 100%FREE -n osd-lv ceph-vg

sudo ceph orch daemon add osd aio:/dev/ceph-vg/osd-lv

#Check OSD tree
sudo ceph osd tree

```

### Configure Ceph Single-Node
```bash

sudo ceph config set global mon_allow_pool_size_one true
sudo ceph config set global osd_pool_default_size 1 
sudo ceph config set global osd_pool_default_min_size 1

# Turn of single-point-of-failure warning
sudo ceph config set global mon_warn_on_pool_no_redundancy false

sudo ceph mgr fail
```

Verify

```bash
# Check ceph status
sudo ceph -s

# Check OSDs status
sudo ceph osd status

# Comfirm ceph's capacity 
sudo ceph df
```

## Deploy Ceph 
### Edit globals.yml file

``sudo nano /etc/kolla/globals.yml``

```yaml
external_ceph_cephx_enabled: "yes"
enable_ceph_rgw: "yes"
```
Save and re-deploy Openstack

### Initate RGW service
```bash
cat <<EOF > ~/rgw_spec.yaml
service_type: rgw
service_id: default
placement:
  hosts:
    - aio
spec:
  rgw_frontend_port: 7480
EOF

# Deploy RGW via cephadm
sudo ceph orch apply -i ~/rgw_spec.yaml

#Verify
sudo ceph orch ls | grep rgw
ss -lntup | grep 7480
```
### Keystone integration

```bash
sudo ceph config set client.rgw rgw_keystone_api_version 3
sudo ceph config set client.rgw rgw_keystone_url http://<VIP>:5000
sudo ceph config set client.rgw rgw_keystone_admin_user admin
sudo ceph config set client.rgw rgw_keystone_admin_password <ADMIN_PASSWORD>
sudo ceph config set client.rgw rgw_keystone_admin_project admin
sudo ceph config set client.rgw rgw_keystone_admin_domain default
sudo ceph config set client.rgw rgw_keystone_accepted_roles "admin, member"
sudo ceph config set client.rgw rgw_keystone_accepted_admin_roles admin
sudo ceph config set client.rgw rgw_s3_auth_use_keystone true
sudo ceph config set client.rgw rgw_swift_account_in_url true
sudo ceph config set client.rgw rgw_swift_versioning_enabled true

sudo ceph orch restart rgw.default
```

```bash
source /etc/kolla/admin-openrc.sh

# Create Swift service
openstack service create --name swift --description "Ceph RGW Object Storage" object-store

# Create Endpoints
openstack endpoint create --region RegionOne object-store public http://<RGW_IP>:7480/swift/v1/AUTH_%\(project_id\)s
openstack endpoint create --region RegionOne object-store internal http://<RGW_IP>:7480/swift/v1/AUTH_%\(project_id\)s
openstack endpoint create --region RegionOne object-store admin http://<RGW_IP>:7480/swift/v1/AUTH_%\(project_id\)s
```
## Create Container  and upload a file 

```
# Create container
openstack container create test-container

# Create a .txt file and upload to the containter
echo "Hello Ceph RGW on Port 7480" > test.txt
openstack object create test-container test.txt

# Verify list object
openstack object list test-container
openstack object show test-container test.txt
```