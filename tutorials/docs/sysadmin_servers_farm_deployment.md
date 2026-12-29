# Servers farm deployment

This tutorial tries to teach how to install manually a basic **servers farm**, also called a **cluster**.

This tutorial will focus on simplicity, lightness and good practices.
All software used are very common and when facing an error, a quick look on the
web will most of the time solves the issue.

If you face any issues with this tutorial, do not hesitate to open an issue on the BlueBanquise github.

<!-- <div class="comment-tile">
    <div class="comment-tile-image">
        <img src="../images/global/avatar.png" alt="Image Description" width="96" height="96">
    </div>
    <div class="comment-tile-text">
        <p>This tutorial is based on EL 10 OS (RHEL 10, RockyLinux 10, AlmaLinux 10, etc).
Most of this page is portable on other distributions.
In annexes, I will detail how to deploy via PXE the other common distributions.</p>
    </div>
</div> -->

This tutorial is based on EL 10 OS (RHEL 10, RockyLinux 10, AlmaLinux 10, etc) and on Ubuntu 26.04.
Most of this page is portable on other distributions. An HPC cluster can run on any kind of Linux distribution. Just make sure that the hardware you have is compatible (mostly GPU and interconnect if present, check vendor provides drivers).
In annexes, I will detail how to deploy via PXE the other common distributions.

## Hardware requirements

The following hardware is needed to perform this training:

**Minimal configuration to do the training:**
Laptop/workstation with 8Go RAM and 40Go disk. VT-x instructions MUST be activated in the BIOS. VMs will be used.
Note that with this configuration, you will need to tweak ram allocated to each VM after each PXE, but this is feasible.

**Recommended configuration to do the training:**
Laptop/workstation with 16go or more, and 100Go disk. VT-x instructions MUST be activated in the BIOS. VMs will be used.

**Best configuration to do the training:**
A real cluster, with real physical servers. \o/

## Useful commands

General commands:

* Load a kernel module : `modprobe mymodule -v`
* Unload a kernel module : `modprobe -r mymodule`
* List loaded kernel modules : `lsmod`
* Check listening processes and port used : `netstat -autp` (package `net-tools`, not installed by default)
* Get hardware information (use --help for more details) : `inxi` or `dmidecode`
* Check network configuration : `ip add`
* Open a screen : `screen -S sphen`
* List screens : `screen -ls`
* Join a screen : `screen -x sphen`
* Detach a screen : use `Ctrl+a+d` on keyboard
* Change keyboard language in current terminal : `loadkeys fr` (azerty), `loadkeys us` (qwerty)
* Remount / when in read only (often in recovery mode) : `mount -o remount,rw /`
* Apply a patch on a file : `patch myfile.txt < mypatch.txt`
* Do a patch from original and modified file : `diff -Naur original.txt modified.txt`
* Get EFI boot order from os: `efibootmgr`
* Change EFI boot order from os: `efibootmgr -o XXXX,YYYY,ZZZZ,...`

IPMI commands for remote control (old hardware):

* Boot choice, very useful for very slow to boot systems (`bios` can be replaced with `pxe` or `cdrom` or `disk`) : `ipmitool -I lanplus -H bmc5 -U user -P password chassis bootdev bios`
* Make boot persistent : `ipmitool -I lanplus -H bmc5 -U user -P password chassis bootdev disk options=persistent`. Note: remember that UEFI systems can dynamically change boot order.
* Force next boot over PXE in UEFI mode (some BMCs default to legacy mode otherwise) : `ipmitool -I lanplus -H bmc5 -U user -P password chassis bootdev pxe options=efiboot`
* Control power (`reset` can be replaced with `soft` or `cycle` or `off` or `on` or `status`) : `ipmitool -I lanplus -H bmc5 -U user -P password chassis power reset`
* Activate remote console (use `Enter`, then `&` then `.` to exit) : `ipmitool -H bmc5 -U user -P password -I lanplus -e \& sol activate`
* Close a console session left open by someone else (or by a crashed terminal) : `ipmitool -I lanplus -H bmc5 -U user -P password sol deactivate`
* Read the hardware events log of the server (very useful after a crash) : `ipmitool -I lanplus -H bmc5 -U user -P password sel elist`

More: `man ipmitool`.

Note: when using sol activate, if keyboard does not work, try using the same command into a screen, this may solve the issue (strangely...).

Note: to avoid having the password in your shell history, use `-E` instead of `-P password`: ipmitool will then read the password from the `IPMI_PASSWORD` environment variable.

RedFish commands for remote control (new hardware):

RedFish is a REST API (http + JSON) served by the BMC. It is the modern replacement of IPMI, and many recent BMCs ship with IPMI over LAN disabled by default for security reasons.
All you need is `curl`, and `jq` to read JSON answers (install it with `dnf install jq` or `apt install jq`).

```
BMC="my-server-bmc"
USER="ADMIN"
PASS="ADMIN"

# Get the server power state
curl -sk -u $USER:$PASS https://$BMC/redfish/v1/Systems/1 | jq -r .PowerState

# ON
curl -sk -u $USER:$PASS -X POST -H 'Content-Type: application/json' -d '{"ResetType": "On"}' https://$BMC/redfish/v1/Systems/1/Actions/ComputerSystem.Reset

# OFF
curl -sk -u $USER:$PASS -X POST -H 'Content-Type: application/json' -d '{"ResetType": "ForceOff"}' https://$BMC/redfish/v1/Systems/1/Actions/ComputerSystem.Reset

# Other methods available:
curl -sk -u $USER:$PASS https://$BMC/redfish/v1/Systems/1 | jq '.Actions'

    "Actions": {
        "#ComputerSystem.Reset": {
            "target": "/redfish/v1/Systems/1/Actions/ComputerSystem.Reset",
            "ResetType@Redfish.AllowableValues": [
                "On",
                "ForceOff",
                "GracefulShutdown",
                "GracefulRestart",
                "ForceRestart",
                "Nmi",
                "ForceOn"
            ]
        }
    }
```

(inspired from https://gist.github.com/flaviotorres/6e09c16d46ca2a79b131650c6b8c4e7f)

Redfish console can be obtained via ssh. See https://networking-docs.nvidia.com/bluefieldbmc/2601/serial-over-lan for more details.

**RedFish pro tips:**

* **Never assume the system is `Systems/1`.** Its name depends on the vendor (`1`, `Self`, `System.Embedded.1` on Dell, etc.). Always list it first, and some BMCs even expose multiple systems:

    ```
    curl -sk -u $USER:$PASS https://$BMC/redfish/v1/Systems | jq -r '.Members[]."@odata.id"'
    ```

* **The API is browsable.** Everything starts at `/redfish/v1/`, and each answer contains `@odata.id` links to follow. When looking for something, just walk the tree with curl and jq: `Systems` is the server itself, `Managers` is the BMC, `Chassis` is the hardware (fans, power supplies, temperatures).
* **Boot over PXE only once.** This is the RedFish equivalent of `ipmitool chassis bootdev pxe`, and probably the command you will use the most when deploying a cluster. Set the boot override, then reset the server:

    ```
    curl -sk -u $USER:$PASS -X PATCH -H 'Content-Type: application/json' \
      -d '{"Boot": {"BootSourceOverrideTarget": "Pxe", "BootSourceOverrideEnabled": "Once"}}' \
      https://$BMC/redfish/v1/Systems/1
    ```

    Use `Hdd` to force boot on disk, `BiosSetup` to enter the BIOS, and `Continuous` instead of `Once` to make it persistent. Add `"BootSourceOverrideMode": "UEFI"` if the server tries to boot in legacy mode. Check the `Boot` section of the system to see the values your BMC accepts (`BootSourceOverrideTarget@Redfish.AllowableValues`).
* **ETags.** Some BMCs reject `PATCH` requests (error `412 Precondition Failed` or `428 Precondition Required`) if they do not contain the current version of the resource. Get it, and send it back in an `If-Match` header:

    ```
    ETAG=$(curl -sk -u $USER:$PASS https://$BMC/redfish/v1/Systems/1 | jq -r '."@odata.etag"')
    curl -sk -u $USER:$PASS -X PATCH -H 'Content-Type: application/json' -H "If-Match: $ETAG" \
      -d '{"Boot": {"BootSourceOverrideTarget": "Pxe", "BootSourceOverrideEnabled": "Once"}}' \
      https://$BMC/redfish/v1/Systems/1
    ```

* **Check the state before acting.** Some BMCs answer an error (`400 Bad Request`) when asking to power on a server already on, or to power off a server already off. Read `PowerState` first in your scripts. Also note that `Reset` is not a valid `ResetType`: use `ForceRestart` (hard reset) or `GracefulRestart` (clean OS reboot).
* **Boot an ISO without USB stick.** Most BMCs can mount an ISO served over http as a virtual CD-ROM. This is perfect to boot the iPXE iso image (see iPXE part below) on a node that refuses to boot over PXE. Find the virtual media device under `Managers/<id>/VirtualMedia` (or `Systems/<id>/VirtualMedia` on some BMCs), then:

    ```
    curl -sk -u $USER:$PASS -X POST -H 'Content-Type: application/json' \
      -d '{"Image": "http://10.10.0.1/ipxe.iso", "Inserted": true}' \
      https://$BMC/redfish/v1/Managers/1/VirtualMedia/CD1/Actions/VirtualMedia.InsertMedia
    ```

* **Logs and health.** `jq .Status` on a system, chassis or manager gives its health. Hardware events log is under `LogServices` (of `Systems/<id>` or `Managers/<id>` depending on vendor), and firmware versions are under `/redfish/v1/UpdateService/FirmwareInventory`. Very useful to check all nodes have the same BIOS/BMC firmware version.
* **Reset the BMC, not the server.** When a BMC becomes slow or stops answering correctly, restart it. The server keeps running:

    ```
    curl -sk -u $USER:$PASS -X POST -H 'Content-Type: application/json' -d '{"ResetType": "GracefulRestart"}' https://$BMC/redfish/v1/Managers/1/Actions/Manager.Reset
    ```

* **Be gentle with BMCs.** They are very small computers. Avoid launching hundreds of requests at the same time (limit `clush` fanout with `-f`), add a timeout to your requests (`curl -m 30`), and close RedFish sessions you open (BMCs only allow a small number of them).
* **Protect passwords.** Avoid passwords on the command line (they end up in your shell history and in `ps` output): use `curl -u $USER` alone to be prompted, or a `~/.netrc` file (`chmod 600`) with `curl --netrc`.
* **Tools.** Once you understand the API with curl, tools can save you time: `redfishtool` from DMTF (`pip install redfishtool`), the `redfish` Python library, or the `bluebanquise_power` role of BlueBanquise, that already handles systems discovery, ETags and power states.

Clush usage (if clustershell has been installed on system):

* To do a command on all nodes : `clush -bw node1,node[4-5] "hostname"`
* To copy a file on all nodes : `clush -w node1,node[4-5] --copy /root/slurm.conf --dest=/etc/slurm/slurm.conf`
* To replace a string in a file of all nodes : `clush -bw compute1[34-67] 'sed -i "s/10.0.0.1/nfsserver/g" /etc/fstab'`

## Vocabulary

### Basic concepts

Few words on vocabulary used:

* To avoid confusion around "server" word, which can be used for software or hardware, we will keep this convention in this tutorial:
   * a **node** or a **host** refers to a physical or virtual machine with an operating system on it.
   * a **server** refer to a software daemon listening on the network (most of the time via a services mechanism like systemd).
* A **NIC** is a network interface controller (the thing you plug the Ethernet cable in ツ).
   * Note that on some systems, a NIC can be shared between server mother board and server BMC. See that as a bridge, which involve some specific things. Tip: when debugging PXE, try to avoid this kind of configuration, and use a BMC dedicated link if available. When using a shared NIC, link often goes down during PXE process, which means losing remote console during the important part of the PXE process.
* The **system administrator**, or sysadmin, will be you, the person in charge of managing the cluster. It is often referred as the "root" or the "sudo" user.
* Pets and Cattles
  * A pet node is a key node, that you MUST keep healthy and that is considered difficult to reinstall.
  * A cattle node, is a "trashable" node, that you consider non vital to production and that is considered easy to reinstall.

![Pets and cattle](images/servers_farm_deployment/sysadmin.jpg)

(Original black and white image from Roger Rössing, otothek_df_roe-neg_0006125_016_Sch%C3%A4fer_vor_seiner_Schafherde_auf_einer_Wiese_im_Harz.jpg)

A cluster can be seen like a sheep flock. The admin sys (shepherd), the management node (shepherd dog), and the worker nodes (sheep). This leads to two types of nodes, like cloud computing: pets (shepherd dog) and cattle (sheep). While the safety of your pets must be absolute for good production, losing cattle is common and considered normal. In HPC (High Performance Computing) for example, most of the time, management node, file system (io) nodes, etc, are considered as pets. On the other hand, compute nodes and login nodes are considered cattle. Same philosophy apply for file systems: some must be safe, others can be faster but “losable”, and users have to understand it and take precautions (backup data).

### Basic words

A cluster is an aggregate of physical compute nodes dedicated to perform tasks, hosts resources, or execute intensive calculations.
On some clusters, like HPC clusters, users will be able to login through ssh on dedicated nodes (called login nodes),
upload their code and data, then compile their code, and launch jobs (calculations) on the cluster.

To maintain the cluster synchronized and to provide features, multiple **services** are running on management node.

Most of the time, a cluster is composed of:

* An **administration node** or **management node** (pet), whose purpose is to host all core resources of the cluster.
* **IO nodes** (pet), whose purpose is to provide storage for users. Basic storage is based on NFS, and advanced storage (optional) on parallel file systems (POSIX or object based).
* **Login nodes** (cattle), whose purpose is to be the place where users or admin can interact with the cluster. On an HPC cluster, this is where users login via ssh and interact with the job scheduler, and manage their code and data.
* **Compute nodes** or **worker nodes** (cattle), whose purpose is to provide CPU/GPU resources.

A node is the name given to a server inside a cluster. Nodes are most of the time equipped with a **BMC**
for Baseboard Management Controller, which is kind of a small server connected on the server motherboard and allow manipulating the server remotely (power on, power off, boot order, status, console, etc.). Legacy BMCs are using IPMI protocol to communicate with, while new generation BMC are using http REST API (RedFish API). Unfortunately, many BMC are also using proprietary APIs. Note that standard BMCs also embed a small webserver, to be able to interact with via a web browser.

Sometime, servers are **racked** into a **chassis** that can embed a **CMC** for Chassis Management Controller. Servers and chassis can be
**racked** into a rack that can embed an **RMC** for Rack Management Controller.

On the **operating system** (OS), a **service** is a software daemon managed by **systemd**. For example, the DHCP server service is in charge of attributing nodes IP addresses on the network depending of their MAC address (each network interface has its own MAC). Another example, the job scheduler, is also used as a service. Etc.

Management node, called here `odin`, is the node hosting most of vital services of the cluster.

On some expensive clusters, **Interconnect** network, often based on the **InfiniBand** technology (IB), is used in parallel of the Ethernet network (Eth). Interconnect is mainly used for calculations (transfer data between process of running codes) and is used to export the fast file systems, exported by the IO nodes. InfiniBand has much lower latency and much higher bandwidth than legacy Ethernet network.

### Understanding services

As said above, management node host multiple basic services needed to run the cluster:

* The **repository** server: based on http protocol, it provides packages (rpm) to all nodes of the cluster. Service is `httpd` (Apache/Apache2 on some OS).
* The **tftp** server: based on tftp protocol, it provides PXE very basic files to initialize boot sequence on the remote servers. Service is `tftp` (tftp-server) on RHEL, and `tftpd-hpa` on Ubuntu. Note that recent servers do not need a tftp server and can directly boot over http (we keep tftp here for compatibility).
* The **dhcp** server: provides ip for all nodes and BMC on the network. Ip are attributed using MAC addresses of network interfaces. Service is `kea-dhcp4` (ISC Kea) on RHEL, and `kea-dhcp4-server` on Ubuntu. Kea replaces the old ISC DHCP server (`dhcpd`), which is not maintained anymore and was removed from RHEL 10.
* The **dns** server: provides link between ip and hostname, and the opposite. Service is `named` (bind9).
* The **time** server: provides a single and synchronized clock for all equipment of the cluster. More important than it seems. Service is `chronyd` on RHEL, `chrony` on Ubuntu (Chrony).
* The **pxe stack**: represent the aggregate of the repository server, the tftp server, the dhcp server, the dns server and the time server. Used to deploy OS on nodes on the cluster using the network.
* The **nfs** server: export simple storage spaces and allows nodes to mount these exported spaces locally (/home, /opt, etc. ). Service is `nfs-server`.
* The **LDAP** server: provides centralized users authentication for all nodes. This is optional for some clusters. Service is `slapd` (OpenLDAP), or you can also use `glauth` for simpler usage.
* The **job scheduler** server (if specializing cluster to HPC): manage computational resources, and spread jobs from users on the cluster. Service is `slurmctld` (Slurm).
* The **monitoring/reporting** server: monitor the cluster to provide metrics, and raise alerts in case of issues. Service is `prometheus` (Prometheus) for metrics, and you will also need a tool for errors/issues detections. While Prometheus could be used, it is not made for that. `icinga2` seems to be one of the best tool currently.

<!-- <div class="comment-tile">
    <div class="comment-tile-image">
        <img src="../images/global/avatar.png" alt="Image Description" width="96" height="96">
    </div>
    <div class="comment-tile-text">
        <p>Small tip: never neglect monitoring, especially during cluster deployment. An healty cluster makes an happy admin, able to play strategy games while the cluster is purring...</p>
    </div>
</div> -->

Small tip: never neglect monitoring, especially during cluster deployment. A healthy cluster makes a happy admin, able to play strategy games while the cluster is purring...

## Cluster description

### Architecture

The cluster structure for this training will be as follows:

![Cluster architecture](images/servers_farm_deployment/cluster_schema.svg)

On the hardware side:

* One master node called `odin`.
* One storage node called `thor`, based on NFS, will be deployed, for /home and /software.
* One external/internal node called `heimdall` for users to login or/and to act as a gateway.
* Multiple compute nodes, called `valkyries` will then be deployed on the fly via PXE.

This architecture is similar to HPC clusters, but is very generic. A web farm would replace the login node by a gateway or a load balancer, a Blender rendering farm would just skip the login node, etc.

### Network

Network information:

The whole cluster will use a single subnet `10.10.0.0/16`.
IP used will be (nic name to be set depending of your hardware, use `ip a` command to obtain your nic names, which can be ethX, enoX, enX, enpX, enp0sX, etc.):

* odin: 10.10.0.1 (nic: enp0s3)
* thor : 10.10.1.1 (nic: enp0s3)
* heimdall: 10.10.2.1 (nic: enp0s3), 192.168.1.77 (nic: enp0s8) for users access
* valkyrieX: 10.10.3.X (nic: enp0s3)

Domain name will be `cluster.local`.

Note: if you plan to test this tutorial in Virtualbox, 10.10.X.X range may
already been taken by Virtualbox NAT. In this case, use another subnet like 10.77.X.X.

### Final notes before we start

All nodes will be installed with a minimal install AlmaLinux 10 or Ubuntu 26.04. Needed other packages 
will be created on the fly from sources.

* RHEL 10 (and so AlmaLinux 10, RockyLinux 10) only runs on CPUs supporting the **x86-64-v3** instructions set (roughly, CPUs with AVX2, so Intel Haswell / AMD Excavator or more recent). If you use VMs, make sure the VM CPU exposes these instructions: with KVM/libvirt, use the `host-passthrough` CPU mode, as default generic CPU models may lack them. If the installer or the system crashes very early at boot, this is the first thing to check. If your hardware is too old, AlmaLinux provides an `x86_64_v2` version of AlmaLinux 10.

* To simplify this tutorial, firewall will be deactivated. You can reactivate it later.
* We will keep SELinux enforced on RHEL 10 systems. When facing permission denied, try setting SELinux into permissive mode to check if that's the reason, or check selinux logs. I know SELinux can be difficult to deal with, but keeping it enforced also forces you to avoid unexpected dangerous things.
* If you get `Pane is dead` error during pxe install, most of the time increase RAM to minimum 3 Go or more and it should be ok (over the network, the RHEL installer downloads its 800 Mo image into memory). Ubuntu deployment needs at least 6 Go ram to succeed (8 Go recommended), but you can lower VM ram after deployment to 1 Go or even less for non management nodes.
* You can edit files using `vim` which is a powerful tool, but if you feel more comfortable with, use `nano` (`nano myfile.txt`, then edit file, then use `Ctrl+O` to save, and `Ctrl+X` to exit). There is a very nice tutorial online for Vim, investing in it is worth it on the long term.
* Keep cool, and take fresh air when it's not working as expected.

## Management node installation

This part describes how to manually install `odin` management node basic services, needed to deploy and install the other servers.

Install first system with AlmaLinux 10 DVD image or Ubuntu 26.04 live server (using an USB stick), and choose minimal install as package selection (Or server with GUI if you prefer. However, more packages installed means less security and less performance). Remember to ask for OpenSSH server installation on Ubuntu installer.

Partition schema should be the following, without LVM but standard partitions:

*	/boot 2Go ext4
*	swap 4Go
*	/ remaining space ext4

Note: you can learn how to use LVMs later.

Be extremely careful with time zone choice. This parameter is more important than it seems as time zone will be set in the kickstart file later, and MUST be the same than the one chosen here when installing `odin`. If you don’t know which one to use, choose Europe/Brussels, the same one chosen in the examples of this document.
After install and reboot, disable firewall:

**If RHEL system:**

```
systemctl disable firewalld
systemctl stop firewalld
```

**If Ubuntu system**, nothing to do, UFW is installed but not active by default.

Now change hostname to `odin` (need to login again to see changes):

```
hostnamectl set-hostname odin.cluster.local
```

To start most services, we need the main NIC to be up and ready with an ip.
We will use **NetworkManager** to handle network. `nmcli` is the command to interact with NetworkManager.

<!-- <div class="comment-tile">
    <div class="comment-tile-image">
        <img src="../images/global/avatar.png" alt="Image Description" width="96" height="96">
    </div>
    <div class="comment-tile-text">
        <p>Note about NetworkManager: some say its bad, some say its good. It depends of admin tastes. Use it if you feel confortable with it, or use systemd-networkd if you prefer. Best idea to me is to use what is default on the system: NetworkManager on RHEL like distributions and Suse, systemd-networkd on Ubuntu and Debian.</p>
    </div>
</div> -->

Note about NetworkManager: some say its bad, some say its good. It depends of admin tastes. Use it if you feel comfortable with it, or use systemd-networkd if you prefer. Remember that some advanced hardware like Infiniband would prefer NetworkManager for some specific features.

**If RHEL system**, NetworkManager is already installed.

**If Ubuntu system**, install NetworkManager, configure netplan, and disable systemd-networkd and reboot:

```
apt update && apt install network-manager
mkdir -p /root/netplan_backup && mv -v /etc/netplan/*.yaml /root/netplan_backup/ # This is a backup
cat << EOF > /etc/netplan/01-netcfg.yaml
# This file describes the network interfaces available on your system
# For more information, see netplan(5).
# Set and change netplan renderer to NetworkManager GUI tool 
network:
  version: 2
  renderer: NetworkManager
EOF
chmod 600 /etc/netplan/01-netcfg.yaml
netplan apply
systemctl disable systemd-networkd
reboot
```

Note: until this switch, every boot of Ubuntu waits about 2 minutes on a NIC that gets no DHCP answer (`systemd-networkd-wait-online`, visible on the console). This is not a failure.

On Ubuntu, after the reboot, NetworkManager gives generic names to the connections (`Wired connection 1`, `Wired connection 2`, etc.). Rename them after their NIC, as the rest of this tutorial uses NIC names (and firewalld only handles renamed, saved connections). Check which connection belongs to which NIC in the DEVICE column of `nmcli con show`, for example here:

```
nmcli connection modify "Wired connection 1" connection.id enp0s3
nmcli connection modify "Wired connection 2" connection.id enp0s8
```

Assuming main NIC name is `enp0s3`, to set `10.10.0.1/16` IP and subnet on it, use the following commands:

```
nmcli con mod enp0s3 ipv4.addresses 10.10.0.1/16
nmcli con mod enp0s3 ipv4.method manual
nmcli con mod enp0s3 connection.autoconnect yes
nmcli con up enp0s3
```

Note: if `nmcli con show` does not list any connection for `enp0s3` (this can happen on Ubuntu after switching to NetworkManager), create it instead of modifying it:

```
nmcli con add type ethernet ifname enp0s3 con-name enp0s3 ipv4.method manual ipv4.addresses 10.10.0.1/16
nmcli con up enp0s3
```

You can at any time get all NIC parameters using:

```
nmcli con show enp0s3
```

Then ensure interface is up with correct ip using:

```
ip a
```

You should see your NICs with `enp0s3` having ip `10.10.0.1` with `/16` prefix.

Time to setup basic repositories.

Note: to setup more settings with nmcli, in case of needs:

If NetworkManager gave a generic name to your interface (like Wired Connection 1, or equivalent), to rename the interface, assuming here our interface name is "Wired connection 2" but should be enp0s3 because we want to keep hardware related naming convention:

```
nmcli connection modify "Wired connection 2" connection.id "enp0s3"
```

If you want to set a gateway:

```
nmcli con mod enp0s8 ipv4.gateway 192.168.20.1
```

If you want to set DNS:

```
nmcli con mod enp0s8 ipv4.dns "8.8.8.8 8.8.4.4"
```

### Configure management as a gateway

We need to configure the management node as a gateway for other nodes, so that clients can use it to reach the web.
To do so, we are going to use firewalld, and setup masquerading.

**If RHEL system**:

```
dnf install firewalld
```

**If Ubuntu system**:

```
apt update
apt install firewalld
```

Also on Ubuntu, make sure ufw is disabled:

```
ufw disable
```

Then for both OS, enable and start the firewall.

```
systemctl enable firewalld
systemctl start firewalld
```

Now enable ipv4 forwarding on management node:

```
echo "net.ipv4.ip_forward=1" > /etc/sysctl.d/95-IPv4-forwarding.conf
sysctl -p /etc/sysctl.d/95-IPv4-forwarding.conf
```

Then make sure ssh is allowed in external zone, to keep connectivity:

```
firewall-cmd --add-service=ssh --zone=external --permanent
```

We are now going to link our network interfaces to zones of the firewall. We will use 2 zones, an external one, which is considered unsafe but connected to the web somehow, and a trusted zone, which is our internal cluster.

```
firewall-cmd --change-interface=enp0s8 --zone=external --permanent
firewall-cmd --change-interface=enp0s3 --zone=trusted --permanent
```

Now enable masquerade on external zone.

```
firewall-cmd --zone=external --add-masquerade --permanent
```

Finally, restart firewalld to ensure all configuration is persistent:

```
systemctl restart firewalld
```

From now, our management node acts as a gateway for all other clients on the cluster network. On Ubuntu, NetworkManager applies the new zone of a connection only when it is activated again: run `nmcli con up enp0s8`, then check with `firewall-cmd --get-active-zones` that `enp0s8` is in the external zone.

### Setup basic repositories

For RHEL system, we are going to setup a core OS repository, and a custom repository, while for Ubuntu we will prepare the needed material for PXE and a custom repository too.

#### RHEL

Backup and clean first default AlmaLinux repositories:

```
cp -a /etc/yum.repos.d/ /root/
rm -f /etc/yum.repos.d/*
```

The local repository allows the main server and other servers to install automatically rpm with correct dependencies without having to access web repository. All needed rpm are available in the AlmaLinux DVD.

Download the AlmaLinux 10 DVD iso from https://almalinux.org/get-almalinux/ (file `AlmaLinux-10-latest-x86_64-dvd.iso`, or the dvd iso of the latest minor release, like `AlmaLinux-10.2-x86_64-dvd.iso`).

Next step depends if you are using a Virtual Machine or a real server.

3 ways to do:

1. If you are using a real server, upload the AlmaLinux DVD in /root folder and mount it in /mnt (or mount it directly from CDROM):

```
mount /root/AlmaLinux-10-latest-x86_64-dvd.iso /mnt
```

Copy full iso (will be needed later for PXE), and use the database already on the DVD:

```
mkdir -p /var/www/html/repositories/AlmaLinux/10/x86_64/os/
cp -a /mnt/. /var/www/html/repositories/AlmaLinux/10/x86_64/os/
restorecon -r /var/www/html/
```

2. Or you can also simply mount the iso directly in the good folder:

```
mkdir -p /var/www/html/repositories/AlmaLinux/10/x86_64/os/
mount /root/AlmaLinux-10-latest-x86_64-dvd.iso /var/www/html/repositories/AlmaLinux/10/x86_64/os/
restorecon -r /var/www/html/
```

3. If you are using a Virtual Machine, simply create the folder and mount the ISO that you should have added into the virtual CDROM drive:

```
mkdir -p /var/www/html/repositories/AlmaLinux/10/x86_64/os/
mount /dev/cdrom /var/www/html/repositories/AlmaLinux/10/x86_64/os/
restorecon -r /var/www/html/
```

Note: with ways 2 and 3, the mount does not survive a reboot of `odin`. Add it to `/etc/fstab` to make it permanent (way 3 here, for way 2 use the iso file path and `loop,ro` options):

```
echo "/dev/cdrom /var/www/html/repositories/AlmaLinux/10/x86_64/os/ iso9660 ro 0 0" >> /etc/fstab
systemctl daemon-reload
```

Now, indicate the server the repository position (here local disk). To do so, edit the file `/etc/yum.repos.d/os.repo` and add:

```
[BaseOS]
name=BaseOS
baseurl=file:///var/www/html/repositories/AlmaLinux/10/x86_64/os/BaseOS
gpgcheck=0
enabled=1

[AppStream]
name=AppStream
baseurl=file:///var/www/html/repositories/AlmaLinux/10/x86_64/os/AppStream
gpgcheck=0
enabled=1
```

Note: BaseOS provides basic rpms and tools, while AppStream provides different versions of very specific softwares (you can ask for a specific version of Apache http server for example).

OS repositories are split between BaseOS and AppStream. Using this file, we will reach both.

Finally, install and start the `httpd` service, to allow other servers using this repository through `http`.

```
dnf install httpd -y
systemctl enable httpd
systemctl start httpd
```

The repository server is up, and listening. We can now use it to reach repositories, as any other servers on the cluster network will.

Edit `/etc/yum.repos.d/os.repo` and update to:

```
[BaseOS]
name=BaseOS
baseurl=http://10.10.0.1/repositories/AlmaLinux/10/x86_64/os/BaseOS
gpgcheck=0
enabled=1

[AppStream]
name=AppStream
baseurl=http://10.10.0.1/repositories/AlmaLinux/10/x86_64/os/AppStream
gpgcheck=0
enabled=1
```

Ensure it works, by installing for example `wget`:

```
dnf clean all
dnf repolist
dnf install wget
```

##### Ubuntu

Create a repository folder, where we will upload our live server iso, for future PXE deployment. The iso will be needed in 2 format: plain iso, and extracted into a folder.

```
mkdir -p /var/www/html/repositories/Ubuntu/26.04/x86_64/iso/
cd /var/www/html/repositories/Ubuntu/26.04/x86_64/
wget https://releases.ubuntu.com/26.04.1/ubuntu-26.04.1-live-server-amd64.iso
mv ubuntu-26.04.1-live-server-amd64.iso ubuntu-26.04-live-server-amd64.iso
mount -o loop,ro ubuntu-26.04-live-server-amd64.iso /mnt
cp -a /mnt/. /var/www/html/repositories/Ubuntu/26.04/x86_64/iso/
umount /mnt
```

Note: check https://releases.ubuntu.com/26.04/ to get the latest point release iso (26.04.1, 26.04.2, etc.). We rename it so the rest of this tutorial does not depend on the point release.

#### Custom repository (both RHEL and Ubuntu)

##### RHEL 

We will need a place to add extra packages, as not all is contained in the AlmaLinux 10 DVD (for example packages you will build yourself, like Slurm in the HPC tutorial).
Create extra repository folder:

```
mkdir -p /var/www/html/repositories/AlmaLinux/10/x86_64/extra/
restorecon -r /var/www/html/
```

We now need to create a new repository here using the dedicated command. This will be for now an empty repository.
We must install this command first:

```
dnf install -y createrepo
createrepo /var/www/html/repositories/AlmaLinux/10/x86_64/extra/
restorecon -r /var/www/html/
```

Then create dedicated repository file `/etc/yum.repos.d/extra.repo` with the following content:

```
[Extra]
name=Extra
baseurl=http://10.10.0.1/repositories/AlmaLinux/10/x86_64/extra
gpgcheck=0
enabled=1
```

Make sure http server is installed and launched:

```
dnf install httpd -y
systemctl enable httpd
systemctl start httpd
```

##### Ubuntu

We will need a place to add extra packages, as not all is available in Ubuntu repositories (for example packages you will build yourself).

Create dedicated folder:

```
mkdir -p /var/www/html/repositories/Ubuntu/26.04/x86_64/extra/
```

Now install needed packages:

```
apt-get install -y dpkg-dev reprepro
```

Now create an empty repository, we will add packages later.

```
cd /var/www/html/repositories/Ubuntu/26.04/x86_64/extra/
mkdir conf -p; \
    echo "Origin: BlueBanquise" > conf/distributions; \
    echo "Label: bluebanquise" >> conf/distributions; \
    echo "Codename: resolute" >> conf/distributions; \
    echo "Suite: stable" >> conf/distributions; \
    echo "Architectures: amd64" >> conf/distributions; \
    echo "Components: main" >> conf/distributions;
reprepro -b /var/www/html/repositories/Ubuntu/26.04/x86_64/extra/ export
```

Later, to add deb packages into this repository, use (`resolute` is the codename of Ubuntu 26.04):

```
reprepro -b /var/www/html/repositories/Ubuntu/26.04/x86_64/extra/ includedeb resolute /path/to/my_packages/*.deb
```

Make sure http server is installed and launched:

```
apt install apache2 -y
systemctl enable apache2
systemctl start apache2
```

And add the repository to the system sources:

```
cat << EOF > /etc/apt/sources.list.d/extra.sources
Types: deb
URIs: http://10.10.0.1/repositories/Ubuntu/26.04/x86_64/extra/
Suites: resolute
Components: main
Trusted: yes
EOF
apt update
```

### DHCP server

The DHCP server is used to assign ip addresses and hostnames to other nodes. It is the first server seen by a new node booting in PXE for installation. In this configuration, it is assumed MAC addresses of nodes are known.

We will use **ISC Kea**, the successor of the old ISC DHCP server (`dhcpd`). ISC DHCP is not maintained anymore since 2022, and is not even available on RHEL 10.

Install the dhcp server package:

**If RHEL system**

```
dnf install kea
```

**If Ubuntu system**

```
apt install kea-dhcp4-server
```

Do not start it now, configure it first.
The configuration file is `/etc/kea/kea-dhcp4.conf`. Kea configuration is written in JSON (with comments allowed).
Backup the default file, which is a very long example file, and replace its content with the following one, replacing MAC addresses here by the ones of the current cluster, and `enp0s3` by the name of the NIC of `odin` connected to the cluster network. It is possible to tune global values.
Unknown nodes/BMC will be given a temporary ip on the 10.10.254.x range if dhcp server do not know their MAC address.

```
cp /etc/kea/kea-dhcp4.conf /root/kea-dhcp4.conf.backup
```

```json
{
  "Dhcp4": {

    # Only listen on the cluster network interface
    "interfaces-config": {
      "interfaces": [ "enp0s3" ]
    },

    # Where leases are stored
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },

    # Leases duration, in seconds
    "valid-lifetime": 600,
    "max-valid-lifetime": 7200,

    # Identify clients by their MAC address only (see notes below)
    "match-client-id": false,

    # Give the right iPXE rom to each booting host, depending on its firmware
    "client-classes": [
      {
        "name": "legacy_bios",
        "test": "option[93].hex == 0x0000",
        "boot-file-name": "undionly.kpxe",
        "option-data": [ { "name": "boot-file-name", "data": "undionly.kpxe" } ]
      },
      {
        "name": "uefi_x86_64",
        "test": "option[93].hex == 0x0007 or option[93].hex == 0x0009",
        "boot-file-name": "snponly.efi",
        "option-data": [ { "name": "boot-file-name", "data": "snponly.efi" } ]
      }
    ],

    "subnet4": [
      {
        "id": 1,
        "subnet": "10.10.0.0/16",

        # Range where unknown hosts will be
        "pools": [ { "pool": "10.10.254.1 - 10.10.254.254" } ],

        # PXE server ip
        "next-server": "10.10.0.1",

        "option-data": [
          { "name": "domain-name", "data": "cluster.local" },
          { "name": "domain-search", "data": "cluster.local" },
          { "name": "domain-name-servers", "data": "10.10.0.1" },
          { "name": "ntp-servers", "data": "10.10.0.1" },
          { "name": "routers", "data": "10.10.0.1" }
        ],

        # List of nodes
        "reservations": [
          { "hostname": "thor",       "hw-address": "08:00:27:18:68:bc", "ip-address": "10.10.1.1" },
          { "hostname": "heimdall",   "hw-address": "08:00:27:18:58:bc", "ip-address": "10.10.2.1" },
          { "hostname": "valkyrie01", "hw-address": "08:00:27:18:67:bc", "ip-address": "10.10.3.1" },
          { "hostname": "valkyrie02", "hw-address": "08:00:27:18:69:bc", "ip-address": "10.10.3.2" }
        ]
      }
    ],

    # Logs go to the journal
    "loggers": [
      {
        "name": "kea-dhcp4",
        "output_options": [ { "output": "stdout" } ],
        "severity": "INFO"
      }
    ]
  }
}
```

Some explanations:

* **interfaces-config**: we only listen on the cluster network interface. This is important here, as `odin` is also connected to an external network (`enp0s8`), and we do not want to answer DHCP requests coming from there.
* **client-classes**: booting hosts send their firmware type (option 93). Legacy BIOS hosts receive the `undionly.kpxe` iPXE rom, while UEFI x86_64 hosts receive the `snponly.efi` iPXE rom. We will build these roms later in the PXE part.
* **next-server**: ip of the server providing these roms over tftp.
* **option-data**: information given to all hosts: domain name, DNS server, time server, and gateway (`routers`). Since `odin` acts as a gateway, nodes will be able to reach the web through it.
* **reservations**: our list of known nodes, each identified by the MAC address of its NIC.
* **match-client-id**: by default, Kea identifies hosts by their DHCP client identifier when they send one. But during a PXE deployment, the same NIC sends different client identifiers: one from iPXE, another one from the OS installer (recent distributions like RHEL 10 or Ubuntu 26.04 generate a new style one). Kea would then consider them as 2 different hosts, and the installer would fail to get its ip (`ALLOC_ENGINE_V4_DISCOVER_ADDRESS_CONFLICT` in Kea logs). Setting `match-client-id` to `false` makes Kea identify hosts by MAC address only.

Note: also add your server's BMC if any.

Note: each MAC address can only be used once in the reservations. If you copy/paste a reservation and forget to change the MAC, Kea will refuse to start.

Before starting the service, always check the configuration file syntax:

```
kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

If no error is displayed, configuration is valid. Kea also checks that the listened interface exists, so make sure `enp0s3` matches your NIC name.

Note: on Ubuntu, run this check as the `_kea` user: `sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf`. The `/etc/kea` folder belongs to `_kea`, and the AppArmor profile of Kea does not let root enter it (the check then fails with `Unable to open file`).

Finally, start and enable the dhcp service:

<!-- <div class="comment-tile">
    <div class="comment-tile-image">
        <img src="../images/global/avatar.png" alt="Image Description" width="96" height="96">
    </div>
    <div class="comment-tile-text">
        <p>&#x26A0; WARNING &#x26A0;: only enable the DHCP service if you are on an isolated network, as in opposite to the other services, it may disturb the network if another DHCP is on this network.</p>
    </div>
</div> -->

&#x26A0; WARNING &#x26A0;: only enable the DHCP service if you are on an isolated network, as in opposite to the other services, it may disturb the network if another DHCP is on this network.

**If RHEL system**

```
systemctl enable kea-dhcp4
systemctl start kea-dhcp4
```

**If Ubuntu system**

```
systemctl enable kea-dhcp4-server
systemctl restart kea-dhcp4-server
```

Note: on Ubuntu, the service is started automatically at package installation, with the default configuration. This is why we restart it here.

Note: if needed, you can search for nodes in `10.10.254.1-10.10.254.254` range using the following `nmap` command (install it using `dnf install nmap` or `apt install nmap`):

```
nmap -sn 10.10.254.1-254
```

This is useful to check after a cluster installation that no equipment connected on the network was forgotten in the process, since registered nodes in the DHCP should not be in this range.

You can also check all ip currently given by the DHCP server into the leases file:

```
cat /var/lib/kea/kea-leases4.csv
```

You can watch dhcp server logs using:

**If RHEL system**

```
journalctl -a -u kea-dhcp4 -f
```

**If Ubuntu system**

```
journalctl -a -u kea-dhcp4-server -f
```

This is very useful to monitor dhcp server logs during other nodes PXE and deployment. If you need more details, set `"severity": "DEBUG"` and add `"debuglevel": 99` in the `loggers` section of the configuration, then restart the service. Do not keep this setting in production, as it is very verbose.

### DNS server

DNS server provides on the network ip/hostname relation to all hosts:

* ip for corresponding hostname
* hostname for corresponding ip

The configuration is similar but enough different between RHEL and Ubuntu to have dedicated sections for each.

#### RHEL

Install dns server package:

```
dnf install bind
```

Configuration includes 3 files: main configuration file, forward file, and reverse file. (You can separate files into more if you wish, not needed here).

Main configuration file is `/etc/named.conf` for RedHat, and should be as follow (we are creating a recursive DNS for our cluster, refer to Bind9 documentation for more details):

```
options {
	listen-on port 53 { 127.0.0.1; 10.10.0.1;};
	listen-on-v6 port 53 { ::1; };
	directory 	"/var/named";
	dump-file 	"/var/named/data/cache_dump.db";
	statistics-file "/var/named/data/named_stats.txt";
	memstatistics-file "/var/named/data/named_mem_stats.txt";
	allow-query     { localhost; 10.10.0.0/16;};

  recursion yes;

  forwarders {
    8.8.8.8;
    8.8.4.4;
  };

	/* We disable DNSSEC validation to keep things simple in a training environment */
	dnssec-validation no;

	/* System wide crypto policy (RHEL specific) */
	include "/etc/crypto-policies/back-ends/bind.config";

	managed-keys-directory "/var/named/dynamic";

	pid-file "/run/named/named.pid";
	session-keyfile "/run/named/session.key";
};

logging {
        channel default_debug {
                file "data/named.run";
                severity dynamic;
        };
};

zone "." IN {
	type hint;
	file "named.ca";
};

zone"cluster.local" IN {
type master;
file "forward";
allow-update { none; };
};
zone"10.10.in-addr.arpa" IN {
type master;
file "reverse";
allow-update { none; };
};

include "/etc/named.rfc1912.zones";
include "/etc/named.root.key";
```

Note that the `10.10.in-addr.arpa` is related to first part of our range of ip. If cluster was using for example `172.16.x.x` ip range, then it would have been `16.172.in-addr.arpa`.

Note: older versions of this tutorial used `dnssec-enable`, `dnssec-lookaside` and `bindkeys-file` options. They were removed from recent versions of Bind, and `named` will refuse to start if they are present.

What contains our names and ip are the two last zone parts. They refer to two files: `forward` and `reverse`. These files are located in `/var/named/`.

First one is `/var/named/forward` with the following content:

```
$TTL 86400
@   IN  SOA     odin.cluster.local. root.cluster.local. (
        2011071001  ;Serial
        3600        ;Refresh
        1800        ;Retry
        604800      ;Expire
        86400       ;Minimum TTL
)
@       IN  NS          odin.cluster.local.
@       IN  A           10.10.0.1

odin               IN  A   10.10.0.1
thor               IN  A   10.10.1.1
heimdall           IN  A   10.10.2.1

valkyrie01         IN  A   10.10.3.1
valkyrie02         IN  A   10.10.3.2
```

Second one is `/var/named/reverse`:

```
$TTL 86400
@   IN  SOA     odin.cluster.local. root.cluster.local. (
        2011071001  ;Serial
        3600        ;Refresh
        1800        ;Retry
        604800      ;Expire
        86400       ;Minimum TTL
)
@       IN  NS          odin.cluster.local.

1.0        IN  PTR         odin.cluster.local.
1.1        IN  PTR         thor.cluster.local.
1.2        IN  PTR         heimdall.cluster.local.

1.3        IN  PTR         valkyrie01.cluster.local.
2.3        IN  PTR         valkyrie02.cluster.local.
```

Set rights on files:

```
chgrp named -R /var/named
chown -v root:named /etc/named.conf
restorecon -rv /var/named
restorecon -v /etc/named.conf
```

Check configuration and zones files syntax:

```
named-checkconf /etc/named.conf
named-checkzone cluster.local /var/named/forward
named-checkzone 10.10.in-addr.arpa /var/named/reverse
```

And start service:

```
systemctl enable named
systemctl start named
```

#### Ubuntu


Install dns server package:

```
apt install bind9
```

Configuration includes multiple files: main configuration files, forward file, and reverse file. (You can separate files into more if you wish, not needed here).

Create first needed folder if they do not exist:

```
mkdir -p /var/cache/bind/data
mkdir -p /var/cache/bind/dynamic
chown -R bind:bind /var/cache/bind
```

Main configuration file is `/etc/bind/named.conf` for Ubuntu, and should be as follow (we are creating a recursive DNS for our cluster, refer to Bind9 documentation for more details).

```
## This is the primary configuration file for the BIND DNS server named.

include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
include "/etc/bind/named.conf.root-hints";
```

Now create/edit file /etc/bind/named.conf.options to have it this way:

```
options {
  listen-on port 53 {
    127.0.0.1;
    10.10.0.1;
  };

  listen-on-v6 port 53 { ::1; };
  directory     "/var/cache/bind";
  dump-file     "/var/cache/bind/data/cache_dump.db";
  statistics-file "/var/cache/bind/data/named_stats.txt";
  memstatistics-file "/var/cache/bind/data/named_mem_stats.txt";

  allow-query {
    localhost;
    10.10.0.0/16;
  };

  recursion yes;

  forwarders {
    8.8.8.8;
    8.8.4.4;
  };

  dnssec-validation no;

  managed-keys-directory "/var/cache/bind/dynamic";

  pid-file "/run/named/named.pid";
  session-keyfile "/run/named/session.key";

};

logging {
  channel default_debug {
    file "/var/cache/bind/data/named.log";
    severity dynamic;
  };

};
```

Now create file /etc/bind/named.conf.local with the following content:

```
## Forward zones

zone "cluster.local" IN {
  type master;
  file "/etc/bind/forward.zone";
  allow-update { none; };
};

## Reverse zones

zone "10.10.in-addr.arpa" IN {
   type master;
   file "/etc/bind/10.10.rr.zone";
   allow-update { none; };
};
```

Note that the `10.10.in-addr.arpa` is related to first part of our range of ip. If cluster was using for example `172.16.x.x` ip range, then it would have been `16.172.in-addr.arpa`.

What contains our names and ip are the two last zone parts. They refer to two files: `forward.zone` (forward) and `/etc/bind/10.10.rr.zone` (reverse). These files are located in `/etc/bind/` too.

First one is `/etc/bind/forward.zone` with the following content:

```
$TTL 86400
@   IN  SOA     odin.cluster.local. root.cluster.local. (
        2011071001  ;Serial
        3600        ;Refresh
        1800        ;Retry
        604800      ;Expire
        86400       ;Minimum TTL
)
@       IN  NS          odin.cluster.local.
@       IN  A           10.10.0.1

odin               IN  A   10.10.0.1
thor               IN  A   10.10.1.1
heimdall           IN  A   10.10.2.1

valkyrie01         IN  A   10.10.3.1
valkyrie02         IN  A   10.10.3.2
```

Second one is `/etc/bind/10.10.rr.zone`:

```
$TTL 86400
@   IN  SOA     odin.cluster.local. root.cluster.local. (
        2011071001  ;Serial
        3600        ;Refresh
        1800        ;Retry
        604800      ;Expire
        86400       ;Minimum TTL
)
@       IN  NS          odin.cluster.local.

1.0        IN  PTR         odin.cluster.local.
1.1        IN  PTR         thor.cluster.local.
1.2        IN  PTR         heimdall.cluster.local.

1.3        IN  PTR         valkyrie01.cluster.local.
2.3        IN  PTR         valkyrie02.cluster.local.
```

Check configuration and zones files syntax:

```
named-checkconf /etc/bind/named.conf
named-checkzone cluster.local /etc/bind/forward.zone
named-checkzone 10.10.in-addr.arpa /etc/bind/10.10.rr.zone
```

Finally, start service:

```
systemctl enable named
systemctl restart named
```

Note: on recent Ubuntu, the service is called `named`, and `bind9` is only an alias. `systemctl enable bind9` will fail with an error about an alias name.

#### Clients

The server is up and running. We need to setup client part, even on our `odin`
management node.

The old way was to edit the `/etc/resolv.conf`. However, when using NetworkManager or systemd-netword, this is bad idea and we should update DNS directly in these tools.

```
nmcli con mod enp0s8 ipv4.dns "10.10.0.1"
nmcli con mod enp0s8 ipv4.dns-search "cluster.local"
nmcli con up enp0s8
```

You can check NIC configuration using:

```
nmcli con show enp0s8
```

And check name resolution using `dig odin.cluster.local` or `host odin` (package `bind-utils` on RHEL, `dnsutils` on Ubuntu).

DNS is now ready. You can try to ping `odin` and see if it works.
Stop DNS service and try again to see it does not resolve ip anymore.

### Hosts file

An alternative or in complement to DNS, most system administrators setup an hosts file.

The hosts file allows to resolve locally which ip belongs to which hostname if written inside. For small clusters, it can fully replace the DNS.
On large cluster, most system administrators write inside at least key or critical hostnames and ip and uses a DNS.

Let's create our hosts file. Edit `/etc/hosts` file and have it match the following:

```
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

10.10.0.1   odin
10.10.1.1   thor
10.10.2.1   heimdall
10.10.3.1   valkyrie01
10.10.3.2   valkyrie02
```

You can now try to stop DNS server and check that now, even with the DNS stopped, we can resolve and ping `odin`.

Then start the DNS server again (`systemctl start named`): the other nodes will need it.

### Time server

The time server provides date and time to ensure all nodes/servers are synchronized. This is VERY important, as many authentication tools (munge, ldap, etc.) will not work if cluster is not clock synchronized. If something fail to authenticate, one of the first debug move is to check clock are synchronized.

Install needed packages:

**If RHEL system**

```
dnf install chrony
```

**If Ubuntu system**

```
apt install chrony tzdata
```

Configuration file is `/etc/chrony.conf` for RHEL or `/etc/chrony/chrony.conf` for Ubuntu, for both client or/and server configuration, as chrony can act as both client and server at the same time (see time synchronisation as a chain).

We will configure it to allow the local network to query time from this server.
Also, because this is a poor clock source, we use a stratum 12 (the bigger the stratum number, the badder time source is). This is purely virtual here, but idea is: if a client can reach multiple time servers, then it will sync with the lowest stratum one available.

The file content should be as below:

```
# Define local clock as a bad clock
local stratum 12

# Allow queries from the main network
allow 10.10.0.0/16

# Record the rate at which the system clock gains/losses time.
driftfile /var/lib/chrony/drift

# Allow the system clock to be stepped in the first three updates
# if its offset is larger than 1 second.
makestep 1.0 3

# Enable kernel synchronization of the real-time clock (RTC).
rtcsync

# Specify directory for log files.
logdir /var/log/chrony
```

Then start and enable service:

**If RHEL system**

```
systemctl restart chronyd
systemctl enable chronyd
```

**If Ubuntu system**

```
systemctl restart chrony
systemctl enable chrony
```

You can check time sources and clients using `chronyc sources` and `chronyc clients`.

### PXE stack

PXE, for Preboot Execution Environment, is a mechanism that allows remote hosts to boot from the network and deploy operating system using configuration and packages from the management node.

It is now time to setup the PXE stack, which is composed of the dhcp server, the http server, the tftp server, the dns server, and the time server.

The http server will distribute the minimal kernel and initramfs for remote Linux booting, the kickstart autoinstall file for remote hosts to know how they should be installed, and the repositories for packages distribution. Some very basic files will be provided using tftp as this is the most compatible PXE protocol.

We will use the tftp servers provided by the distributions: `tftp-server` on RHEL, and `tftpd-hpa` on Ubuntu. Both are based on the same historical tftp-hpa code, are robust, and are available directly from distribution repositories.

Note: older versions of this tutorial were building the `atftp` server from sources. This is not needed anymore, and BlueBanquise also moved to distributions tftp servers.

<!-- <div class="comment-tile">
    <div class="comment-tile-image">
        <img src="../images/global/avatar.png" alt="Image Description" width="96" height="96">
    </div>
    <div class="comment-tile-text">
        <p>PXE is the most tricky part, as you will face all possible issues: hardware issues, bad cabling, firewalls, Vlans issues, stupid BIOS or BMCs, etc. Always try with a very simple network (flat, no vlans, no firewalls), and ensure you can deploy OS before complexify and secure the cluster and the network.</p>
    </div>
</div> -->

PXE is the most tricky part, as you will face all possible issues: hardware issues, bad cabling, firewalls, Vlans issues, stupid BIOS or BMCs, etc. Always try with a very simple network (flat, no vlans, no firewalls), and ensure you can deploy OS before complexify and secure the cluster and the network.

#### TFTP server

**If RHEL system**

Install the tftp server:

```
dnf install tftp-server
```

The tftp server is started on demand by systemd, when a request arrives on port 69 (this is called socket activation, using `tftp.socket`). Default parameters are fine, but we want the server to be verbose, to be able to follow nodes requests in the logs. To do so, create a systemd drop-in file that overrides the server command line:

```
mkdir -p /etc/systemd/system/tftp.service.d/
cat << EOF > /etc/systemd/system/tftp.service.d/override.conf
[Service]
ExecStart=
ExecStart=/usr/sbin/in.tftpd --secure --verbose /var/lib/tftpboot
EOF
systemctl daemon-reload
```

Note: the first empty `ExecStart=` line is mandatory, it clears the original command before setting the new one.

Then enable and start the socket:

```
systemctl enable tftp.socket
systemctl start tftp.socket
```

**If Ubuntu system**

Install the tftp server:

```
apt install tftpd-hpa
```

Its configuration file is `/etc/default/tftpd-hpa`. Edit it to have the following content (we change the default `/srv/tftp` folder to `/var/lib/tftpboot`, to have the same path on all distributions, and add verbosity):

```
TFTP_USERNAME="tftp"
TFTP_DIRECTORY="/var/lib/tftpboot"
TFTP_ADDRESS=":69"
TFTP_OPTIONS="--secure --verbose"
```

Then create the folder, and restart the service:

```
mkdir -p /var/lib/tftpboot
systemctl enable tftpd-hpa
systemctl restart tftpd-hpa
```

**Both systems**

The `--secure` option makes the tftp server consider `/var/lib/tftpboot` as its root folder: a node asking for file `snponly.efi` will receive `/var/lib/tftpboot/snponly.efi`.

Tip: to test the tftp server, install a tftp client (`dnf install tftp` or `apt install tftp-hpa`), and try to download a file from the server (once we have built the iPXE roms below):

```
cd /tmp
tftp 10.10.0.1 -c get snponly.efi
ls -lh snponly.efi
```

#### iPXE custom rom

We then need ipxe files. We could use native syslinux or shim.efi files, but this is just not flexible enough for new generation clusters.
We will build our own ipxe roms, and include our own init script.

<!-- <div class="comment-tile">
    <div class="comment-tile-image">
        <img src="../images/global/avatar.png" alt="Image Description" width="96" height="96">
    </div>
    <div class="comment-tile-text">
        <p>Small tip: ipxe allows you to build raw roms (the ones we will use in this tutorial), but also iso or usb image that contains the rom. This is VERY (VERY!!!!) useful when you need to boot a stupidely made node with a weird BIOS or some network cards that does not boot over PXE.</p>
    </div>
</div> -->

Small tip: ipxe allows you to build raw roms (the ones we will use in this tutorial), but also iso or usb image that contains the rom. This is VERY (VERY!!!!) useful when you need to boot a stupidly made node with a weird BIOS or some network cards that does not boot over PXE.

Let's install few packages first.

**If RHEL system**

```
dnf group install "Development Tools" -y
dnf install git xz-devel -y
```

**If Ubuntu system**

```
apt install build-essential git liblzma-dev -y
```

Now, let's grab latest ipxe version from git.
Clone the ipxe repository into `/root/ipxe`:

```
mkdir /root/ipxe
cd /root/ipxe
git clone https://github.com/ipxe/ipxe.git .
```

Let's create our ipxe script, that will display a nice ascii art, so we can see it loading, and that will target the file we want.
To create something simple, let's target the file `http://${next-server}/boot.ipxe` at boot.

Create file `/root/ipxe/src/our_script.ipxe` with the following content:

```
#!ipxe

echo
echo . . . . . . . *. . . . .*. . . *. . . . .*
echo . . . . . ***. . . . . **********. . . . . ***
echo . . . .*****. . . . . .**********. . . . . .*****
echo . . .*******. . . . . .**********. . . . . .*******
echo . .**********. . . . .************. . . . .**********
echo . ****************************************************
echo .******************************************************
echo ********************************************************
echo ********************************************************
echo ********************************************************
echo .******************************************************
echo . ********. . . ************************. . . ********
echo . .*******. . . .*. . .*********. . . *. . . .*******
echo . . .******. . . . . . .*******. . . . . . . ******
echo . . . .*****. . . . . . .*****. . . . . . . *****
echo . . . . . ***. . . . . . .***. . . . . . . ***
echo . . . . . . **. . . . . . .*. . . . . . . **
echo

sleep 4

ifconf --configurator dhcp || shell

echo
echo +---------------- System information ----------------+
echo |
echo | hostname:     ${hostname}
echo | platform:     ${platform}
echo | mac:          ${net0/mac}
echo | ip:           ${net0.dhcp/ip:ipv4}
echo | netmask:      ${net0.dhcp/netmask:ipv4}
echo | dhcp-server:  ${net0.dhcp/dhcp-server:ipv4}
echo | gateway:      ${net0.dhcp/gateway:ipv4}
echo | dns-server:   ${net0.dhcp/dns:ipv4}
echo | domain:       ${net0.dhcp/domain:string}
echo | next-server:  ${net0.dhcp/next-server:ipv4}
echo | user-class:   ${user-class:string}
echo |
echo +----------------------------------------------------+
echo

sleep 4

chain http://${next-server}/boot.ipxe || shell
```

Simply put, this script will display a nice ascii art, then sleep 4s, then
request dhcp server for all information (ip, hostname, next-server, etc.),
then display some of the information obtained, then sleep 4s, then chain load to
file `http://${next-server}/boot.ipxe` with `${next-server}` obtained from the DHCP server.
The `|| shell` means: if chaining fail, launch a shell so that sys admin can debug.

Then enter the src directory, enable few useful features of iPXE, and build the needed files:

```
cd src
sed -i 's/.*DOWNLOAD_PROTO_HTTPS.*/#define DOWNLOAD_PROTO_HTTPS/' config/general.h
sed -i 's/.*PING_CMD.*/#define PING_CMD/' config/general.h
sed -i 's/.*CONSOLE_CMD.*/#define CONSOLE_CMD/' config/general.h
sed -i 's/.*CONSOLE_FRAMEBUFFER.*/#define CONSOLE_FRAMEBUFFER/' config/console.h
sed -i 's/.*IMAGE_ZLIB.*/#define IMAGE_ZLIB/' config/general.h
sed -i 's/.*IMAGE_GZIP.*/#define IMAGE_GZIP/' config/general.h
sed -i 's/.*DIGEST_CMD.*/#define DIGEST_CMD/' config/general.h
sed -i 's/.*REBOOT_CMD.*/#define REBOOT_CMD/' config/general.h
sed -i 's/.*POWEROFF_CMD.*/#define POWEROFF_CMD/' config/general.h
make -j 4 bin-x86_64-efi/ipxe.efi EMBED=our_script.ipxe DEBUG=intel,dhcp,vesafb
make -j 4 bin-x86_64-efi/snponly.efi EMBED=our_script.ipxe DEBUG=intel,dhcp,vesafb
make -j 4 bin/undionly.kpxe EMBED=our_script.ipxe DEBUG=intel,dhcp,vesafb
```

Important note: we built here 3 roms. 2 for EFI systems, 1 for legacy systems.
The default EFI one is ipxe.efi. But experience has proven that the snponly.efi rom is nearly all the time compatible with hardware, so we will use that one here.

Note: these roms are not signed. If Secure Boot is enabled on a node (often the default on recent servers, and on some VMs), its firmware will refuse to load them (`Access Denied -- rejected probably by Secure Boot` on the console). For this tutorial, disable Secure Boot in the BIOS of the nodes.

And finally copy these files into the `/var/lib/tftpboot/` folder so that tftp server
can provide them to the nodes booting.

```
mkdir -p /var/lib/tftpboot/
cp bin-x86_64-efi/ipxe.efi /var/lib/tftpboot/
cp bin-x86_64-efi/snponly.efi /var/lib/tftpboot/
cp bin/undionly.kpxe /var/lib/tftpboot/
```

On RHEL, also ensure files have the correct SELinux context:

```
restorecon -rv /var/lib/tftpboot/
```

Remember the tip about iPXE iso images? Let's build one now, it may save your day later. This iso contains our script, and can be used to boot a node over the network even if its network card cannot PXE boot: burn it on an USB stick, or mount it as a virtual CD-ROM using the BMC (see RedFish tips in the Useful commands part).

Building an iso requires a few more packages: `dnf install mtools xorriso syslinux` or `apt install mtools xorriso isolinux` (if a package is missing from your RHEL repositories, look into the EPEL repository).

```
make -j 4 bin-x86_64-efi/ipxe.iso EMBED=our_script.ipxe
cp bin-x86_64-efi/ipxe.iso /var/www/html/ipxe.iso
```

#### iPXE chain

Now we will create file `/var/www/html/boot.ipxe` that will be targeted by each node booting.
There are multiple strategy here. We could simply add basic boot information in this file and consider it done.
But we would quickly face an issue: how to handle different parameters per nodes? Maybe one kind of node need a specific console or kernel parameter that the others do not need.

To solve that, we will simply create a folder `/var/www/html/nodes/` and create one file per node inside.
Then we will ask in the `boot.ipxe` file that each node booting load its own file, related to its hostname provided by the DHCP.

Tip: we will then be able to use file links to create one file per group of nodes if needed.

Create folder:

```
mkdir /var/www/html/nodes/
mkdir /var/www/html/nodes_groups/
```

And create `/var/www/html/boot.ipxe` file with the following content:

```
#!ipxe
echo Chaining to node dedicated file
chain http://${next-server}/nodes/${hostname}.ipxe || shell
```

Last step for the iPXE chain is to create a file for our group of node, and link
our node to this group (for example, a compute node group could need different parameters than a group of storages nodes, etc). We will use as example here a "storage" group. Note that the content of the file depends on the OS, so it is different between RHEL and Ubuntu.

##### RHEL

Create file `/var/www/html/nodes_groups/group_storage.ipxe` with the following content:

```
#!ipxe

echo Booting OS
echo Group profile: storage

echo +----------------------------------------------------+
echo |
echo | Loading kernel

kernel http://${next-server}/repositories/AlmaLinux/10/x86_64/os/images/pxeboot/vmlinuz initrd=initrd.img inst.stage2=http://${next-server}/repositories/AlmaLinux/10/x86_64/os/ inst.repo=http://${next-server}/repositories/AlmaLinux/10/x86_64/os/BaseOS/ inst.addrepo=AppStream,http://${next-server}/repositories/AlmaLinux/10/x86_64/os/AppStream/ inst.ks=http://${next-server}/nodes_groups/group_storage.kickstart.cfg

echo | Loading initial ramdisk ...

initrd http://${next-server}/repositories/AlmaLinux/10/x86_64/os/images/pxeboot/initrd.img

echo | ALL DONE! We are ready.
echo | Downloaded images report:

imgstat

echo | Booting in 4s ...
echo |
echo +----------------------------------------------------+

sleep 4

boot
```

Tip: on some hardware, the network link takes time to come up (for example with switches running spanning tree), and the installer fails to get an ip. If this happens, add the following parameters to the kernel line, to make the installer wait and retry: `rd.net.timeout.carrier=30 rd.net.timeout.ifup=60 rd.net.dhcp.retry=4`.

##### Ubuntu

Create file `/var/www/html/nodes_groups/group_storage.ipxe` with the following content:

```
#!ipxe

echo Booting OS
echo Group profile: storage

echo +----------------------------------------------------+
echo |
echo | Loading kernel

kernel http://${next-server}/repositories/Ubuntu/26.04/x86_64/iso/casper/vmlinuz initrd=initrd root=/dev/ram0 ramdisk_size=2000000 ip=dhcp url=http://${next-server}/repositories/Ubuntu/26.04/x86_64/ubuntu-26.04-live-server-amd64.iso autoinstall ds=nocloud-net;s=http://${next-server}/nodes_groups/group_storage.cloud-init/ cloud-config-url=http://${next-server}/nodes_groups/group_storage.cloud-init/user-data

echo | Loading initial ramdisk ...

initrd http://${next-server}/repositories/Ubuntu/26.04/x86_64/iso/casper/initrd

echo | ALL DONE! We are ready.
echo | Downloaded images report:

imgstat

echo | Booting in 4s ...
echo |
echo +----------------------------------------------------+

sleep 4

boot
```




Now that our group file is created, link the node `thor` to this group:

```
cd /var/www/html/nodes/
ln -s ../nodes_groups/group_storage.ipxe thor.ipxe
```

Note: it is important that link are relative: you have to cd into nodes directory,
and create the link from here with a relative path.

Do the same for the other nodes of the cluster (for now, they all use this storage group):

```
cd /var/www/html/nodes/
ln -s ../nodes_groups/group_storage.ipxe heimdall.ipxe
ln -s ../nodes_groups/group_storage.ipxe valkyrie01.ipxe
ln -s ../nodes_groups/group_storage.ipxe valkyrie02.ipxe
```

To summarize, chain will be the following: `DHCP (Kea) -> TFTP -> {undionly.kpxe|snponly.efi} -> HTTP -> boot.ipxe -> thor.ipxe (group_storage.ipxe)` .

We now need to provide the auto-installation files. Structure is different between RHEL and Ubuntu.

#### Auto installation files

##### RHEL -> Kickstart

We now need to provide a kickstart file.

The kickstart file will provide auto-installation features: what should be installed, how, etc.
We will create one kickstart file per group of nodes.

To create the kickstart file, we need an ssh public key from our `odin` management
node. Create it, without passphrase:

```
ssh-keygen -N "" -t Ed25519
```

And get the content of the public key file `/root/.ssh/id_ed25519.pub`, we will use it just below to generate the
kickstart file. For example, content of mine is:

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIIqpyyh44Hz3gvhISaIE9yJ/ao8fBLNo7qwPJcYjQdIl root@odin.cluster.local
```

Now we need an sha512 password hash. Generate one using the following command (it will ask for the password). On a minimal RHEL install, the `openssl` command is not installed: install it first with `dnf install openssl`.

```
openssl passwd -6
```

Note: older tutorials use a python `crypt` module command for this. This module was removed from recent Python versions (3.13 and above), so this command does not work anymore on recent distributions.

And keep it somewhere (for example, `$6$7zvrwimYcypA8JWc$5GWYVF7zrI5eorsPN8IUT1n/Gmjpkic7h2cCbFVxbkqJeG0/kmJsYw6EN9oX3NQ34duwW7qAmOI13Y/0v5oHn.` is for `root` as password, which is not secure but ok for training purpose), we will use it just below to generate the kickstart file.

Then, create the kickstart file `/var/www/html/nodes_groups/group_storage.kickstart.cfg`
dedicated to storage group, with the following minimal content:

```
##### General settings

# Do not use GUI
text

# Run the Setup Agent on first boot
firstboot --enable

# System keyboard layout
keyboard --vckeymap=us --xlayouts=us

# System language
lang en_US.UTF-8

# System timezone
timezone Europe/Brussels --utc

# Reboot after installation
reboot

##### Authentication settings

# Root password (sha512)
rootpw --iscrypted $6$7zvrwimYcypA8JWc$5GWYVF7zrI5eorsPN8IUT1n/Gmjpkic7h2cCbFVxbkqJeG0/kmJsYw6EN9oX3NQ34duwW7qAmOI13Y/0v5oHn.


##### Network

# Network settings
network --bootproto=dhcp --ipv6=auto --activate
network --hostname=localhost.localdomain

##### Security

# SELinux
selinux --enforcing

# Firewalld
firewall --disabled

##### Partitioning

# Bootloader configuration
bootloader --append="" --location=mbr

# Partitioning
clearpart --all --initlabel
autopart --type=plain --fstype=ext4 --nohome

##### Packages

%packages
@core
%end

# Main post, ssh keys
%post --interpreter /bin/bash --log /root/main_post-install.log

# Add ssh keys from ssh_keys list
mkdir /root/.ssh
cat << xxEOFxx >> /root/.ssh/authorized_keys
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIIqpyyh44Hz3gvhISaIE9yJ/ao8fBLNo7qwPJcYjQdIl root@odin.cluster.local
xxEOFxx
# Ensure SELinux configuration is ok
restorecon -R -v /root/.ssh

%end
```

Notes:

* The ssh public key here will allow us to ssh on the remote hosts without having to provide a password.
* We install only the absolute minimal operating system. It is strongly recommended to do the minimal amount of tasks during a kickstart as it is way simpler to debug things installing once system is running.
* Important note: the time zone parameter is very important. Choose here the same than the one choose when installing the OS of `odin`. If you don’t know the one used, it can be found using: `timedatectl`
* On RHEL 10, root ssh login with a password is disabled by default. This is not an issue here, as we use an ssh key.
* Ensure also your keyboard type is correct.
* For compatibility purpose, this kickstart example does not specify which hard drive disk to use, but only locate first one and use it. Tune it later according to your needs.

Now, ensure all services are started:

```
systemctl start httpd
systemctl enable httpd
systemctl start tftp.socket
systemctl enable tftp.socket
systemctl start kea-dhcp4
systemctl enable kea-dhcp4
```

We can proceed with the boot of `thor` node, and then the other nodes.

##### Ubuntu -> Cloud Init

We now need to provide a user-data file, based on cloud-init.

This file will provide auto-installation features: what should be installed, how, etc.
We will create one user-data file per group of nodes.

To create the user-data file, we need an ssh public key from our `odin` management
node. Create it, without passphrase:

```
ssh-keygen -N "" -t Ed25519
```

And get the content of the public key file `/root/.ssh/id_ed25519.pub`, we will use it just below to generate the
kickstart file. For example, content of mine is:

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIIqpyyh44Hz3gvhISaIE9yJ/ao8fBLNo7qwPJcYjQdIl root@odin.cluster.local
```

Now we need an sha512 password hash. Generate one using the following command (it will ask for the password):

```
openssl passwd -6
```

Note: older tutorials use a python `crypt` module command for this. This module was removed from recent Python versions (3.13 and above), so this command does not work anymore on recent distributions.

And keep it somewhere (for example, `$6$7zvrwimYcypA8JWc$5GWYVF7zrI5eorsPN8IUT1n/Gmjpkic7h2cCbFVxbkqJeG0/kmJsYw6EN9oX3NQ34duwW7qAmOI13Y/0v5oHn.` is for `root` as password, which is not secure but ok for training purpose), we will use it just below to generate the user-data file.

Now create a dedicated folder for our group:

```
mkdir -p /var/www/html/nodes_groups/group_storage.cloud-init/
```

We already prepared the iso and the iso content before, in the repositories part.

Now create autoinstall file at `/var/www/html/nodes_groups/group_storage.cloud-init/user-data`

```yaml
#cloud-config
autoinstall:
  version: 1
  apt:
    geoip: false
    preserve_sources_list: true
  keyboard: {layout: us, toggle: null, variant: ''}
  locale: en_US.UTF-8
  timezone: Europe/Brussels
  user-data:
    users:
      - name: bluebanquise
        homedir: /home/bluebanquise
        ssh_authorized_keys:
          - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIIqpyyh44Hz3gvhISaIE9yJ/ao8fBLNo7qwPJcYjQdIl root@odin.cluster.local
        sudo: 'ALL=(ALL:ALL) NOPASSWD:ALL'
        groups: sudo
        shell: /bin/bash
        passwd: $6$7zvrwimYcypA8JWc$5GWYVF7zrI5eorsPN8IUT1n/Gmjpkic7h2cCbFVxbkqJeG0/kmJsYw6EN9oX3NQ34duwW7qAmOI13Y/0v5oHn.
    disable_root: true
  ssh:
    install-server: true
    allow-pw: true
  shutdown: reboot
```

Note: the Ubuntu installer creates a `bluebanquise` user with sudo rights, and keeps root account locked. Once nodes are deployed, connect to them using `ssh bluebanquise@thor`, then use `sudo`.

Now create needed empty file at `/var/www/html/nodes_groups/group_storage.cloud-init/meta-data` (don't ask me why, but its mandatory):

```
touch /var/www/html/nodes_groups/group_storage.cloud-init/meta-data
```

Few notes:

* The Ubuntu installer needs a lot of ram to operate, since it downloads and extract iso into memory. Ensure at least 6 Gb ram (8 Gb recommended).
* If anything happen wrong, installer automatically fallback to interactive installation mode. You will have to change shell and investigate into installer logs to find issue. This is not always easy as installer logs huge.
* If serial console is wrong, installer will fallback on interactive installation mode.
* If installer hang without errors, let it some time. Some steps try some connection and wait for timeout before continuing.
* Once deployed, a node with a NIC that gets no DHCP answer (like `heimdall`'s user NIC) waits about 2 minutes at every boot (`systemd-networkd-wait-online`). This is not a failure: the node comes up after this delay.

Other notes:
* The ssh public key here will allow us to ssh on the remote hosts without having to provide a password.
* We install only the absolute minimal operating system. It is strongly recommended to do the minimal amount of tasks during the auto-installation as it is way simpler to debug things installing once system is running.
* Ensure also your keyboard type is correct.
* For compatibility purpose, this example does not specify which hard drive disk to use, installer will auto-choose what to use. Tune it later according to your needs.

Now, ensure all services are started:

```
systemctl start apache2
systemctl enable apache2
systemctl start tftpd-hpa
systemctl enable tftpd-hpa
systemctl start kea-dhcp4-server
systemctl enable kea-dhcp4-server
```

We can proceed with the boot of `thor` node, and then the other nodes.

## Other nodes installation

### Boot over PXE

Open 2 shell on `odin`. In the first one, launch watch logs of dhcp and tftp server using:

**If Ubuntu system**

```
journalctl -u kea-dhcp4-server -u tftpd-hpa -f
```

**If RHEL system**

```
journalctl -u kea-dhcp4 -u tftp -f
```

In the second one, watch http server logs using:

**If Ubuntu system**

```
tail -f /var/log/apache2/*
```

**If RHEL system**

```
tail -f /var/log/httpd/*
```

Now, boot the `thor` node over PXE, and watch it deploy. Also watch the logs to
understand all steps.

Once the operating system is installed, and the node has rebooted, have it boot
over disk, and ensure operating system is booted before proceeding.

Repeat this operation to deploy each nodes of your cluster.

<!-- <div class="comment-tile">
    <div class="comment-tile-image">
        <img src="../images/global/avatar.png" alt="Image Description" width="96" height="96">
    </div>
    <div class="comment-tile-text">
        <p>Note: if you let nodes boot over PXE after reboot, they will again deploy, and enter in an infinite deployment loop.
There are strategies to solve that automatically, but this is out of the scope of this training. For now, simply change boot order after os deployment.</p>
    </div>
</div> -->

Note: if you let nodes boot over PXE after reboot, they will again deploy, and enter in an infinite deployment loop.
There are strategies to solve that automatically, but this is out of the scope of this training. For now, simply change boot order after os deployment.

Tip: on real servers, use the BMC to force a single PXE boot before resetting the node (`ipmitool ... chassis bootdev pxe` or the RedFish `BootSourceOverrideEnabled: Once` trick seen in the Useful commands part). This way, the node boots once over the network to deploy, then boots on its disk again.

### Configure client side

Now that other nodes are deployed and reachable over ssh, it is time to configure client side on them.

We will use clustershell (clush) a lot, as it allows to manipulate a lot of hosts over ssh at the same time. You can install clustershell either via packages (EPEL for RHEL, natively for Ubuntu) either via pip. On RHEL, `odin` reaches the web, so add the EPEL repository and install it:

```
dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm
dnf install -y clustershell
```

On Ubuntu: `apt install clustershell`.

#### Set hostname

Set hostname on each nodes using the following command (tuned for each nodes of course):

```
hostnamectl set-hostname thor.cluster.local
```

#### Configure repositories

You need the nodes be able to grab packages from `odin`.

##### RHEL

On each client node, backup current repositories, and clean them:

```
cp -a /etc/yum.repos.d/ /root/yum.repos.d.backup
rm -f /etc/yum.repos.d/*.repo
```

Now create file `/etc/yum.repos.d/os.repo` with the following content:

```
[BaseOS]
name=BaseOS
baseurl=http://10.10.0.1/repositories/AlmaLinux/10/x86_64/os/BaseOS
gpgcheck=0
enabled=1

[AppStream]
name=AppStream
baseurl=http://10.10.0.1/repositories/AlmaLinux/10/x86_64/os/AppStream
gpgcheck=0
enabled=1
```

And create file `/etc/yum.repos.d/extra.repo` with the following content:

```
[Extra]
name=Extra
baseurl=http://10.10.0.1/repositories/AlmaLinux/10/x86_64/extra
gpgcheck=0
enabled=1
```

Now clean cache, and ensure you can reach the repositories and download packages (try to install wget for example):

```
dnf clean all
dnf update
dnf install wget -y
```

A simpler way can be also to copy `odin` repositories files directly on clients, and do all in parallel using clush.
Let's redo it, this time faster:

```
clush -bw thor,heimdall,valkyrie[01-02] 'cp -a /etc/yum.repos.d/ /root/yum.repos.d.backup'
clush -bw thor,heimdall,valkyrie[01-02] 'rm -f /etc/yum.repos.d/*.repo'
clush -w thor,heimdall,valkyrie[01-02] --copy /etc/yum.repos.d/os.repo /etc/yum.repos.d/extra.repo --dest /etc/yum.repos.d/
clush -bw thor,heimdall,valkyrie[01-02] 'dnf clean all'
clush -bw thor,heimdall,valkyrie[01-02] 'dnf update -y'
clush -bw thor,heimdall,valkyrie[01-02] 'dnf install wget -y'
```

##### Ubuntu

On each client, simply upload the extra.sources file we created on our Odin server, and done!
Just remember to apt update to have it taken into account.

Remember that on Ubuntu nodes, we connect as the `bluebanquise` user, and need `sudo` to write into `/etc`. So we copy the file into `/tmp` first.

For a single host:

```
scp /etc/apt/sources.list.d/extra.sources bluebanquise@thor:/tmp/extra.sources
ssh bluebanquise@thor 'sudo mv /tmp/extra.sources /etc/apt/sources.list.d/extra.sources && sudo apt update'
```

Or in parallel using clustershell:

```
clush -l bluebanquise -w thor,heimdall,valkyrie[01-02] --copy /etc/apt/sources.list.d/extra.sources --dest /tmp/extra.sources
clush -l bluebanquise -bw thor,heimdall,valkyrie[01-02] 'sudo mv /tmp/extra.sources /etc/apt/sources.list.d/extra.sources && sudo apt update'
```

#### DNS client

IF not already automatically done from DHCP, on each client node, set `odin` as default DNS server by using previously seen nmcli commands (take this opportunity to set static ips on hosts).

#### Hosts file

On each client, edit `/etc/hosts` file and have it match the following:

```
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

10.10.0.1   odin
10.10.1.1   thor
10.10.2.1   heimdall
10.10.3.1   valkyrie01
10.10.3.2   valkyrie02
```

You can also simply upload the file from `odin` on clients, using clush.

#### Time client

On each client, ensure time server is `odin` so that our cluster is time synchronised.

Install needed packages:

**If Ubuntu system**

```
apt install chrony
```

**If RHEL system**

```
dnf install chrony
```

Configuration file is `/etc/chrony.conf` for RHEL or `/etc/chrony/chrony.conf` for Ubuntu. The file content should be as below:

```
# Source server to bind to
server 10.10.0.1 iburst

# Record the rate at which the system clock gains/losses time.
driftfile /var/lib/chrony/drift

# Allow the system clock to be stepped in the first three updates
# if its offset is larger than 1 second.
makestep 1.0 3

# Enable kernel synchronization of the real-time clock (RTC).
rtcsync

# Specify directory for log files.
logdir /var/log/chrony
```

Ensure client can communicate with the server.

Stop service (on Ubuntu, service is called `chrony` instead of `chronyd`):

```
systemctl stop chronyd
```

And force a clock sync:

```
chronyd -q 'server 10.10.0.1 iburst'
```

If you get the following (or something close) then your clock can sync from server:

```
chronyd version 4.6 starting (+CMDMON +NTP +REFCLOCK +RTC +PRIVDROP +SCFILTER +SIGND +ASYNCDNS +NTS +SECHASH +IPV6 +DEBUG)
Initial frequency 12.820 ppm
System clock wrong by 0.000050 seconds (step)
chronyd exiting
```

However, if you get something similar to this:

```
chronyd version 4.6 starting (+CMDMON +NTP +REFCLOCK +RTC +PRIVDROP +SCFILTER +SIGND +ASYNCDNS +NTS +SECHASH +IPV6 +DEBUG)
Initial frequency 12.820 ppm
No suitable source for synchronisation
chronyd exiting
```

It means something went wrong (firewall ?).

Then start and enable service (again, `chrony` instead of `chronyd` on Ubuntu):

```
systemctl start chronyd
systemctl enable chronyd
```

And check that `odin` is used as time source (line starting with `^*`):

```
chronyc sources
```

Again, you can use clush to do all these tasks in parallel on all client nodes.

Our nodes are now configured with the very basic needs. Time to focus on storage.

## Storage

Storage is hosted on `thor`. We will share `/home` and `/software` from this server.
Then we will mount these directories on the login node `heimdall` and computes nodes `valkyrie01,valkyrie02`.

### NFS server

Ssh on `thor`.

Now ensure first these 2 directories exist:

```
mkdir -p /home
mkdir -p /software
```

Now, install needed packages:

**If Ubuntu system**

```
apt install nfs-kernel-server -y
```

**If RHEL system**

```
dnf install nfs-utils -y
```

Now, ask the nfs server daemon to export those directories over the network.

Since `/home` is expected to be used by users to store there data, it must be read/write access.
On the other hand, `/software` is designed to provide software (compiler, libraries, etc.) across
the cluster, and so it should be read only access.

Edit `/etc/exports` file, and add the 2 exported folders with good parameters:

```
/home 10.10.0.0/16(rw,no_root_squash,sync)
/software 10.10.0.0/16(ro,no_root_squash,sync)
```

Simply put, we ask here nfs-server to export both directories, restricted only to the
10.10.0.0/16 subnet. Note that one is `rw` (read/write), the other is `ro` (read only).

Start now the nfs-server (restart, as on Ubuntu it was already started at package installation, without our exports):

```
systemctl restart nfs-server
systemctl enable nfs-server
```

Now, ensure the exports are working, using the following command targeting the server ip:

```
showmount -e thor
```

You should see the exports available on this server.

### NFS clients

Ssh on `heimdall`.

Install needed packages to mount nfs foreign export:

**If Ubuntu system**

```
apt install nfs-common -y
```

**If RHEL system**

```
dnf install nfs-utils -y
```

Now edit `/etc/fstab` file, and add the 2 entries needed for our folders exported by `thor`:

```
thor:/home /home nfs rw,nfsvers=4,bg,_netdev 0 0
thor:/software /software nfs ro,nfsvers=4,bg,_netdev 0 0
```

Note: bg parameter ensure that the mounts are done in background mode. This avoid
blocking the system at boot if these folder are not reachable (for example if `thor` server is down at this very moment).
The `_netdev` parameter tells the system to wait for network to be up before trying to mount.

Note: older versions of this tutorial were also using `intr`, `rsize` and `wsize` parameters. `intr` has no effect since a long time on Linux, and recent NFS clients negotiate the best `rsize` and `wsize` values with the server automatically.

Now ask for mount of them:

```
mkdir -p /software
mkdir -p /home
systemctl daemon-reload
mount /home
mount /software
```

Note: `systemctl daemon-reload` is needed after editing `/etc/fstab`, as systemd generates mount units from this file.

And ensure they are mounted using `df` command.

Redo these client steps on all other clients, so computes nodes `valkyrie01,valkyrie02`,
so that the exported folders are available on each nodes where users interact.

## Users

To have users on the cluster, you need to have the users registered on each node, with same uid and same group gid.

There are multiple ways to synchronize users on a cluster of nodes. Popular tools are based on Ldap or Ad.
However, this is out of the scope of this tutorial, and so we will manage users manually on our small cluster.

To generate a user with a fix uid and fix gid, use the following commands on `heimdall` login node:

```
groupadd -g 2001 myuser
useradd -u 2001 -g 2001 -s /bin/bash -d /home/myuser -m myuser
```

Note: we use `useradd` and not `adduser`, as `adduser` is a different (interactive) tool on Ubuntu, with a different syntax. `-m` creates the home folder.

Then on all other nodes, including `thor` and `odin`, create user only (no need to recreate the `/home` as it is spread over NFS)

On each other nodes, do the following:

```
groupadd -g 2001 myuser
useradd -u 2001 -g 2001 -s /bin/bash -d /home/myuser -M myuser
```

Note: `-M` asks to not create the home folder, as it already exists on the NFS share.

Note: for each new user, increment the user number (2002 -> 2003 -> 2004 -> etc.).
Also, use number above 2000 to avoid issues or conflict with possible system ids.

It is important to understand that using manual methods to add users may seems simple, but has a major drawback: the cluster can quickly become out of synchronization regarding users.
To prevent that, you can create scripts, rely on automation tools like Ansible, or use a centralized users database (OpenLDAP, etc.).

## Infiniband (optional)

This part is RHEL only, I never was able to get Infiniband hardware on Ubuntu, so I cannot test it.

If you need InfiniBand support on nodes, install the RDMA core packages and diagnostic tools:

```
dnf install rdma-core libibverbs-utils infiniband-diags
```

There is no service to start: when an InfiniBand device is detected, the needed kernel modules are loaded automatically.

You can check that InfiniBand devices are seen, and the state of their links (a link must be `Active`):

```
ibv_devices
ibstat
```

Note: an InfiniBand network needs a **subnet manager** to work. Most managed InfiniBand switches embed one. If your switch does not (or if you connect two nodes directly), install and start it on one node only:

```
dnf install opensm
systemctl enable opensm
systemctl start opensm
```

You should now see the ib0 interface in the NIC list from `ip a`, that you can configure with nmcli like any other NIC (IP over InfiniBand).

## Nvidia GPU (optional)

This part is RHEL only, I never was able to get Nvidia GPU hardware on Ubuntu, so I cannot test it.

To setup an GPU, you need to:

* Ensure kernel do not crash at start (happen often if kernel is too old for hardware)
* Ensure **nouveau** driver do not prevent Nvidia driver to load
* Ensure Nvidia driver load

You can then install CUDA build and runtime environment on a shared space, or on each nodes, as you wish.

Let's do that step by step.

### Ensure kernel do not crash

To prevent kernel from crashing at boot (Kernel Panic) due to too recent GPU hardware, edit the ipxe file that contains the kernel line
(for example file `/var/www/html/nodes_groups/group_compute_gpu.ipxe` and append `nomodeset` to the kernel line. For example on RHEL (same for Ubuntu, just update the corresponding file):

```
#!ipxe

echo Booting OS
echo Group profile: compute_gpu

echo +----------------------------------------------------+
echo |
echo | Loading kernel

kernel http://${next-server}/repositories/AlmaLinux/10/x86_64/os/images/pxeboot/vmlinuz initrd=initrd.img inst.stage2=http://${next-server}/repositories/AlmaLinux/10/x86_64/os/ inst.repo=http://${next-server}/repositories/AlmaLinux/10/x86_64/os/BaseOS/ inst.addrepo=AppStream,http://${next-server}/repositories/AlmaLinux/10/x86_64/os/AppStream/ inst.ks=http://${next-server}/nodes_groups/group_compute_gpu.kickstart.cfg nomodeset

echo | Loading initial ramdisk ...

initrd http://${next-server}/repositories/AlmaLinux/10/x86_64/os/images/pxeboot/initrd.img

echo | ALL DONE! We are ready.
echo | Downloaded images report:

imgstat

echo | Booting in 4s ...
echo |
echo +----------------------------------------------------+

sleep 4

boot
```

Also, edit kickstart file, for example here file `/var/www/html/nodes_groups/group_compute_gpu.kickstart.cfg`, and ensure the same is added to the bootloader parameter.
So for example, in the kickstart file, ensure you have this line:

```
bootloader --append="nomodeset" --location=mbr
```

Node should not crash anymore.

### Disable nouveau driver

Again, redo the same process than before, but add another kernel parameter: `modprobe.blacklist=nouveau nouveau.modeset=0 rd.driver.blacklist=nouveau`

So edit ipxe `/var/www/html/nodes_groups/group_compute_gpu.ipxe` file again:

```
#!ipxe

echo Booting OS
echo Group profile: compute_gpu

echo +----------------------------------------------------+
echo |
echo | Loading kernel

kernel http://${next-server}/repositories/AlmaLinux/10/x86_64/os/images/pxeboot/vmlinuz initrd=initrd.img inst.stage2=http://${next-server}/repositories/AlmaLinux/10/x86_64/os/ inst.repo=http://${next-server}/repositories/AlmaLinux/10/x86_64/os/BaseOS/ inst.addrepo=AppStream,http://${next-server}/repositories/AlmaLinux/10/x86_64/os/AppStream/ inst.ks=http://${next-server}/nodes_groups/group_compute_gpu.kickstart.cfg nomodeset modprobe.blacklist=nouveau nouveau.modeset=0 rd.driver.blacklist=nouveau

echo | Loading initial ramdisk ...

initrd http://${next-server}/repositories/AlmaLinux/10/x86_64/os/images/pxeboot/initrd.img

echo | ALL DONE! We are ready.
echo | Downloaded images report:

imgstat

echo | Booting in 4s ...
echo |
echo +----------------------------------------------------+

sleep 4

boot
```

And edit `/var/www/html/nodes_groups/group_compute_gpu.kickstart.cfg` file again:

```
bootloader --append="nomodeset modprobe.blacklist=nouveau nouveau.modeset=0 rd.driver.blacklist=nouveau" --location=mbr
```

Now, node will boot without `nouveau` driver loaded.

### Install Nvidia driver

The simplest way is to use the Nvidia repository, which provides the driver as packages.

Note: the node needs access to the web for this part (through `odin`, that we configured as a gateway).

Install the EPEL repository first (needed for dkms):

```
dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm
```

Now install Nvidia repository:

```
dnf config-manager --add-repo https://developer.download.nvidia.com/compute/cuda/repos/rhel10/$(uname -m)/cuda-rhel10.repo
dnf clean expire-cache
```

Install needed kernel headers (the `kernel-devel-matched` package installs the kernel-devel version matching the running kernel):

```
dnf install -y kernel-devel-matched kernel-headers
```

And install driver. This tutorial targets recent data center GPUs (Turing generation and newer), which use the open kernel modules:

```
dnf install -y nvidia-open
```

Note: on RHEL 10, the driver is installed directly from packages. The `dnf module install nvidia-driver:...` commands found in older documentations are for RHEL 8 and 9.

Reboot the node, and check the driver is loaded and the GPUs are seen using `nvidia-smi`.

## Other distributions

Here are how to deploy the other commons distributions. Note that all what we have seen so fare apply the same, packages names are just different, and some configuration path might also change, but tools are the same on all distributions.

I will go straight to the point here, adapt to your needs once it worked this way.

Just a quick pro and cons on all PXE solutions:

* RHEL:
  * Pros:
    * Good documentation
    * Kickstart format is efficient, especially for those who like scripting
  * Cons:
    * Anaconda installer often crashes without explanations
    * Some disks (especially old raids) are often not available for installer (even if seen by kernel)
* Ubuntu:
  * Pros:
    * YAML format is efficient for configuration file
  * Cons:
    * Installer often falls back to interactive installation if anything is wrong, and does not advertise why (need to spend time searching in logs)
    * Weird behavior with some serial consols
    * No detailed documentation
* Debian:
  * Pros:
    * Light installer
  * Cons:
    * Lack of documentation
    * Some missing key features in preseed autoinstall (like support for multiple NICs, you need to manually define which one to use)
* OpenSuse Leap:
  * Pros:
    * Nice and modern installer (Agama, since Leap 16)
    * Simple JSON profile, that can be validated before use
  * Cons:
    * Agama is a young installer, documentation and features still evolve between versions
    * JSON is less pleasant to write by hand than YAML (no comments)

### Debian 13

Note: Ubuntu 26.04 is covered in the main part of this tutorial.

Debian uses preseed file to configure auto-installation. Preseed is difficult to use due to a strange lack of **detailed** documentation.
Also, you will need to have access to external repositories to perform the deployment (I wasn't able to deploy Debian with local repositories as I cannot find the preseed tag to allow unauthenticated repos at second stage), which involves that all your nodes have access to a gateway to reach the web. Installation is done using a netboot and not an ISO.

To deploy Debian over the network:

1. Prepare folders:

```
mkdir -p /var/www/html/pxe/debian/13/
mkdir -p /var/www/html/pxe/debian/13/iso_content/
```

2. Download Debian 13 bootstrap, put it in `/var/www/html/pxe/debian/13/` folder and extract part of it in `/var/www/html/pxe/debian/13/iso_content/`.

```
cd /var/www/html/pxe/debian/13/
wget https://deb.debian.org/debian/dists/trixie/main/installer-amd64/current/images/netboot/netboot.tar.gz
tar xvzf netboot.tar.gz
cp debian-installer/amd64/initrd.gz /var/www/html/pxe/debian/13/iso_content/
cp debian-installer/amd64/linux /var/www/html/pxe/debian/13/iso_content/

```

3. Create autoinstall file at /var/www/html/pxe/debian/13/preseed.cfg

```
### zone
d-i debian-installer/locale string en_US.UTF-8
d-i keyboard-configuration/xkb-keymap select us
d-i debian-installer/language string en
d-i debian-installer/country string US
d-i localechooser/supported-locales multiselect en_US.UTF-8

### network
## Note: a dhcp gateway MUST be set for the network, even a dummy one
d-i netcfg/choose_interface select auto
d-i netcfg/use_dhcp string true
d-i netcfg/link_wait_timeout string 10
d-i netcfg/dhcp_timeout string 60
d-i netcfg/dhcp_failed note
d-i netcfg/wireless_wep string
d-i netcfg/get_hostname unassigned-hostname
d-i netcfg/get_domain unassigned-domain
d-i netcfg/get_hostname seen true
d-i netcfg/get_domain seen true

### Repositories
d-i mirror/country string manual
d-i mirror/http/hostname string deb.debian.org
d-i mirror/http/directory string /debian
d-i mirror/http/proxy string

### Time
d-i clock-setup/utc-auto boolean true
d-i clock-setup/utc boolean true
d-i time/zone string Europe/Brussels #US/Pacific
d-i clock-setup/ntp boolean true

### Partitioning
d-i partman-lvm/device_remove_lvm boolean true
d-i partman-md/device_remove_md boolean true
d-i partman-lvm/confirm boolean true
d-i partman-partitioning/confirm_write_new_label boolean true
d-i partman/choose_partition select finish
d-i partman/confirm boolean true
d-i partman/confirm_nooverwrite boolean true

d-i partman-auto/disk string /dev/vda
d-i partman-auto/method string regular
d-i partman-auto/choose_recipe select atomic
d-i partman-auto/init_automatically_partition select Guided - use entire disk

### Users
d-i passwd/root-login boolean false
d-i passwd/user-fullname string Bluebanquise User
d-i passwd/username string bluebanquise
d-i passwd/user-password-crypted password !

### Packages
tasksel tasksel/first multiselect minimal
d-i pkgsel/include string openssh-server curl python3
d-i pkgsel/upgrade select none
d-i pkgsel/updatedb boolean false
d-i pkgsel/update-policy select none
d-i apt-setup/restricted boolean false
d-i apt-setup/universe boolean false
d-i apt-setup/backports boolean false
d-i apt-setup/proposed boolean false
popularity-contest popularity-contest/participate boolean false

### Grub
d-i grub-installer/only_debian boolean true
d-i grub-installer/bootdev  string default

### Reboot
d-i finish-install/reboot_in_progress note

### Add our user
d-i preseed/late_command string \
  in-target sh -c '/sbin/usermod -m -d /home/bluebanquise bluebanquise'; \
  in-target sh -c 'mkdir /home/bluebanquise/.ssh'; \
  in-target sh -c 'echo "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIIqpyyh44Hz3gvhISaIE9yJ/ao8fBLNo7qwPJcYjQdIl root@odin.cluster.local" >> /home/bluebanquise/.ssh/authorized_keys';\
  in-target sh -c 'chown -R bluebanquise:bluebanquise /home/bluebanquise/.ssh'; \
  in-target sh -c 'sed -i "s/^#PermitRootLogin.*\$/PermitRootLogin no/g" /etc/ssh/sshd_config'; \
  in-target sh -c 'echo "bluebanquise ALL=(ALL:ALL) NOPASSWD:ALL" >> /etc/sudoers.d/bluebanquise'
```

4. Create ipxe file to boot:

Important note: if your server have more than 1 NIC, then you need to hardcode it on the kernel command line. See comment in the file.

```
#!ipxe

echo Booting OS

echo +----------------------------------------------------+
echo |
echo | Loading kernel

kernel http://${next-server}/pxe/debian/13/iso_content/linux initrd=initrd.gz preseed/url=http://${next-server}/pxe/debian/13/preseed.cfg auto=true priority=critical

# If your server have more than 1 NIC, assuming here its enp0s1 (you might need to boot it once to know the NIC name and adjust here)
# kernel http://${next-server}/pxe/debian/13/iso_content/linux initrd=initrd.gz preseed/url=http://${next-server}/pxe/debian/13/preseed.cfg auto=true priority=critical netcfg/choose_interface=enp0s1

echo | Loading initial ramdisk ...

initrd http://${next-server}/pxe/debian/13/iso_content/initrd.gz

echo | ALL DONE! We are ready.
echo | Downloaded images report:

imgstat

echo | Booting in 4s ...
echo |
echo +----------------------------------------------------+

sleep 4

boot
```

Few notes:

* You absolutely need to have a gateway defined to make it automatic (this is the `routers` option of our Kea configuration).
* The netboot installer downloads its kernel modules from the Debian mirror, so the netboot files (`linux` and `initrd.gz`) must match the current kernel of the mirror. If the installer does not see your SATA/NvME disks or network cards, download again the latest netboot files. It is also possible to inject modules from the DVD iso manually, see https://github.com/bluebanquise/infrastructure/blob/29b503eab507b056f9658f36e01287192e8b66cb/Validation/steps/12_deploy_debian11.sh#L16
* I found not working automatic disk selection, you need to manually define it like in this preseed example above (here /dev/vda, which is the first disk of a KVM virtual machine; it is often /dev/sda or /dev/nvme0n1 on real servers).

### OpenSUSE Leap 16

Since Leap 16, OpenSuse uses a new installer called **Agama**, replacing the old YaST installer. Auto-installation is driven by a JSON profile (AutoYaST XML profiles are only partially supported, through a compatibility layer). The installer boots a small live system, and is quite fast.

1. Prepare folders:

```
mkdir -p /var/www/html/pxe/leap/16/
mkdir -p /var/www/html/pxe/leap/16/iso_content/
```

2. Download OpenSuse Leap 16 offline installer iso, put it in `/var/www/html/pxe/leap/16/` folder and mount or extract in `/var/www/html/pxe/leap/16/iso_content/`.

```
cd /var/www/html/pxe/leap/16/
wget https://download.opensuse.org/distribution/leap/16.0/offline/Leap-16.0-offline-installer-x86_64.install.iso
mount -o loop,ro Leap-16.0-offline-installer-x86_64.install.iso /var/www/html/pxe/leap/16/iso_content/
```

3. Create Agama profile at `/var/www/html/pxe/leap/16/agama.json`. Replace the password hash and the ssh key with yours (the hash can be generated with `openssl passwd -6`, as seen before):

```json
{
  "product": {
    "id": "openSUSE_Leap"
  },
  "localization": {
    "language": "en_US.UTF-8",
    "keyboard": "us",
    "timezone": "Europe/Brussels"
  },
  "software": {
    "packages": ["openssh-server", "sudo", "curl"]
  },
  "user": {
    "fullName": "bluebanquise",
    "userName": "bluebanquise",
    "hashedPassword": true,
    "password": "$6$7zvrwimYcypA8JWc$5GWYVF7zrI5eorsPN8IUT1n/Gmjpkic7h2cCbFVxbkqJeG0/kmJsYw6EN9oX3NQ34duwW7qAmOI13Y/0v5oHn."
  },
  "scripts": {
    "post": [
      {
        "name": "bluebanquise-system",
        "chroot": true,
        "content": "#!/bin/sh -x\nsystemctl enable sshd\nmkdir -p /home/bluebanquise/.ssh\necho 'ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIIqpyyh44Hz3gvhISaIE9yJ/ao8fBLNo7qwPJcYjQdIl root@odin.cluster.local' > /home/bluebanquise/.ssh/authorized_keys\nchmod 700 /home/bluebanquise/.ssh\nchmod 600 /home/bluebanquise/.ssh/authorized_keys\nchown -R bluebanquise: /home/bluebanquise/.ssh\necho 'bluebanquise ALL=(ALL:ALL) NOPASSWD:ALL' > /etc/sudoers.d/bluebanquise\necho 'Defaults:bluebanquise !targetpw' >> /etc/sudoers.d/bluebanquise\nchmod 440 /etc/sudoers.d/bluebanquise\n"
      }
    ]
  }
}
```

Some explanations:

* Without `storage` section, Agama uses its default partitioning on the first disk found.
* The `post` script runs at the end of the installation, inside the installed system (`chroot: true`). Here, it enables ssh server, adds our ssh key to the `bluebanquise` user, and gives it sudo rights without password. The `Defaults:bluebanquise !targetpw` line is needed as OpenSuse asks by default the target user password (root) when using sudo.
* JSON does not support comments, and a single missing comma breaks the whole file. Always check the file syntax before booting nodes, for example using `python3 -m json.tool /var/www/html/pxe/leap/16/agama.json`.

Note: recent versions of Agama also accept a `sshPublicKeys` list directly in the `user` and `root` sections. The post script method used here works with all versions.

4. Create ipxe file to boot:

```
#!ipxe

echo Booting OS

echo +----------------------------------------------------+
echo |
echo | Loading kernel

kernel http://${next-server}/pxe/leap/16/iso_content/boot/x86_64/loader/linux initrd=initrd root=live:http://${next-server}/pxe/leap/16/iso_content/LiveOS/squashfs.img inst.install_url=http://${next-server}/pxe/leap/16/iso_content/install inst.auto=http://${next-server}/pxe/leap/16/agama.json inst.finish=reboot ip=dhcp

echo | Loading initial ramdisk ...

initrd http://${next-server}/pxe/leap/16/iso_content/boot/x86_64/loader/initrd

echo | ALL DONE! We are ready.
echo | Downloaded images report:

imgstat

echo | Booting in 4s ...
echo |
echo +----------------------------------------------------+

sleep 4

boot
```

Few notes:

* `root=live:` points to the live system image of the installer, downloaded into memory at boot: ensure enough ram on the node (4 Gb recommended).
* `inst.install_url` points to the packages repository of the iso, and `inst.auto` to our profile.
* `inst.finish=reboot` reboots the node at the end of the installation (`poweroff` and `halt` are also possible).
* If the profile contains an error, the installation does not start automatically and Agama stays on its interface, displayed on the node console. Check the profile syntax, and the http server logs to ensure the profile was downloaded.
* Agama keeps the installation media as a repository in the installed system. You may want to remove it after installation, and add your local repositories instead (`zypper lr` to list repositories, `zypper rr <alias>` to remove one).

## Conclusion

CONGRATULATION!! The cluster is ready to be used!!

Next step now is to learn how to automate what we did here. Proposal in next tutorial is based on Ansible but you can user other tools like Salt Stak, Pupper, Chef, etc. >> [Ansible tutorial](sysadmin_ansible.md).

Or you can also specialize the cluster, with [HPC cluster tutorial](hpc_slurm.md) or [K8S cluster tutorial](kubernetes_deploy.md).

<!-- <div class="comment-tile">
    <div class="comment-tile-image">
        <img src="../images/global/avatar.png" alt="Image Description" width="96" height="96">
    </div>
    <div class="comment-tile-text">
        <p>Thank you for following this tutorial. If you find something is missing, or find an issue, please notify the me on github by opening an issue or a PR :)</p>
    </div>
</div> -->

Thank you for following this tutorial. If you find something is missing, or find an issue, please notify the me on github by opening an issue or a PR :)

