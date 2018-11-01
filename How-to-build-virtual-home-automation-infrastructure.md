<<<<<<< HEAD
# Overview
All my major home automation components are set up using virtual instances. This allows me to switch underlying hardware without touching the software. In case something breaks, I can restore everything on any kind of replacement hardware (e.g. computer, laptop, server). That is peace of mind for me and my familiy. 

In detail, those virtual instances are: 
- pfSense as my network controller
- OpenHab as the automation engine
- GitLab as the change and documentation plattform
- Debian as a virtual desktop for any kind of development


# How to build - virtual home automation infrastructure
To get started, you don't need any money or hardware, except a computer with around 8GB Ram. We will build all instances and the network virtually within a Virtual Machine.

We will install a virtual player on your desktop and run a virtual server in it. On this server, we  simulate the network infrastructure using a virtual pfSense instance(does things like DHCP for all devices, Firewall and OpenVPN etc.), we will also set up a virtual Desktop PC (as our development machine that we can connect to remotely using OpenVPN) and we will create a virtual OpenHab Instance (the brain of the house) and a virtual GitLab Server(to Sync all changes to). After all that is done, we can develop our virtual openHAB server using that virtual desktop and eventually backup that server to a NAS. From there, we can restore this openHAB server to a dedicated ESXI VMware Server to run that Server in our productive environment. 

This page goes through the process of building all software compontents that are needed to get started. It works best top to bottom and step by step. 
=======
# Step 1: Install everything
To get started, you don't need any money or hardware, except a computer with around 8GB Ram.
This page goes through the process of building all software compontents that are needed to get started. [Alternative approaches are available as well](). If done quickly, you can get this all set up in 1 hour.
>>>>>>> b32f64c09242e4c0a655ae2eafc837f3c81082fb


## Install VMware Workstation Player
We are going to install the VMWare ESXI Hypervisor inside a virtual Machine that represents your dedicated VMWare Host. Download and Install VMWare's [Workstation Player](https://my.vmware.com/en/web/vmware/free#desktop_end_user_computing/vmware_workstation_player/15_0) (non-commercial version is free!)

## Create VMWare vSphere Hypervisor Instance
 Download the [VMware vSphere Hypervisor's ISO file](https://my.vmware.com/en/web/vmware/evalcenter?p=free-esxi6) (yes, you need to get an account and with it you get a free license).
 Start the previously installed VMware Player, create a new virtual machine and choose the ISO file of the VMWare vSphere you just downloaded. It will auto-detect. All you have to choose is what kind of hardware you are going to "simulate". I suggest to use something similiar to the hardware you plan to use, so make it realistic in case of disc space, CPUs (not threads!), memory usage and network ports.
 In my case, I installed it with 1 CPU, 8GB of Ram, 100GB Disc space and 2 Network ports. ( The first Network port is host-only.  The second Network port ist bridged. )

 Power it up. Going throught the Installation is pretty forward.  Afterwards, you should be able to use a browser to connect with the hypervisor's webinterface afterwards, the IP is shown in the VMWare Player, username is root without password.

## Networking on the VMware Hypervisor
Let's start with the "Network" Menu.
- Tab: Virtual Switches
    - Create WAN - ensure that Uplink1 is linked to vmnic1.
    - Create LAN - no uplink
- Tab: Port Groups
    - Create WAN and assign to switch WAN
    - Create LAN and assign to switch LAN
    - Remove VM Network

## Create pfSense Instance
We need pfSense now, as this will defines who has what IP address and who can connect to who and things like that. So start with creating a virtual instance of PFsense using the ISO you can [download](https://www.pfsense.org/download/) for free. Upload that ISO file ([not the zipped version!](https://www.7-zip.org/)) to the VMWare Server using the hypervisor's webinterface->Storage->Datastore browser->upload. Aftwards, use the webinterface to create the VM instance using the webinterface->Virtual Machines->Create/Reigster VM. The ISO file can be found [here](https://www.netgate.com/docs/pfsense/releases/versions-of-pfsense-and-freebsd.html) ). My Instance is classified as FreeBSD Pre-11, has 1 CPU and 1GB Ram and 8GB HDD with 2 network adapters, the first is connected to WAN and one other connected to LAN. Hit Power up and go through that installation process.
Once pfSense started, let's 
- assign the (2)interfaces(wan and lan) with option "1". 
    - VLANs, no. 
    - WAN -> em0 (verify what Mac address is assigned to vSwitch WAN in the hypervisor web-interface->Network->VM Network)
    - LAN -> em1 (verify what Mac address is assigned to vSwitch WAN in the hypervisor web-interface->Network->LAN)
- set interface IPs
    - WAN, dhcp for IPv4 and none for IPv6. 
    - LAN, I use IP: 10.0.0.1/16, enable DHCP-server from range 10.0.10.1 to 10.0.10.254
- reboot
    - pfSense overview should show 
        - WAN with an IP address from your current home network, e.g. 192.168.178.200.
        - LAN with an IP address 10.0.0.1/16
- start the shell:
    - run command *pkg install pfSense-pkg-Open-VM-Tools* to install vmware tools.

## Create ubuntu Instance
Now, to simulate everything correctly, I recommend to start creating a virtual desktop that "represents" your computer within your virtual home network. (It will function as the dedicated development machine later) The real desktop machine you have VMWare Player running is currently not "in" your (virtual) home network, so you cannot access any (virtual) servers's web interface before the VPN Server is set up (which is very easy done using a web interface, but we cannot reach yet).

We do that by downloading an ISO of e.g. Ubuntu and upload that ISO file ([not the zipped version!](https://www.7-zip.org/)) to the VMWare Server using the hypervisor's webinterface->Storage->Datastore browser->upload.
Next, create your first VM Instance using the webinterface->virtual machines->create / register VM. Ensure you have that ISO file from the datastore selected as CD-Drive and that the Network LAN is selected. I recommend to use the compatibility 5.0 so you can run this VM on any backup computer and way more dedicated hardware. YOu can always upgrade later (and downgrade). My Ubuntu Desktop has 1 GB of Ram and 16GB HDD with 1 CPU. Hit "power on" and go through the ubuntu standard installation process. Afterwards, do a *sudo apt update" and "sudo apt upgrade"*.

Next, hold on for a second and realize that you are in a browser watching several live streams display outputs from different virtual machines within a virtual server within a virtual machine player installed on your local machine. What wonderful times to live in...

## Create GitLAB Instance
We use GitLab to manage all the changes to rules and items in a transparent way. It's like GitHub, just locally. GitLab provides a free, fully configured VMware compatible [.OVA file](https://bitnami.com/stack/gitlab/virtual-machine). Download that to your Ubuntu Desktop. Create a new Virtual Machine in the Hypervisor's Webinterface, choose "deploy from OVA-File" and select the downloaded .ova file.

As it is installing, you get your credentials displayed in the console window. Write them down, you can change it in the webinterface.

## Create OpenHAB Instance
Networking is done, so we can add components to it. Let's start with OpenHAB by creating a new Virtual Instance of Ubuntu Server(16.04) - we don't need a Desktop. Move the Iso to the Datastore as earlier and create a new instance with 2 core, 3048MB ram, 16GB HDD and one network adapter linked to LAN. The installation is very simple, I didn't define or changed anything, but there is a general [tutorial available](https://tutorials.ubuntu.com/tutorial/tutorial-install-ubuntu-server-1604#0). 

Once booted, I:
- update all packages with the command *sudo apt-get update && sudo apt-get upgrade -y* 
- install the SSH server using the command *sudo apt-get install openssh-server -y*. 

# Step 2: Connect everything
We can now connect to the pfSense webinterface from that ubuntu Desktop from within the hypervisor's webinterface->Virtual Machines->Ubuntu using http://10.0.0.1 . It will ask some standard setup questions, but we already did that using the console easlier, you can skip/next through them. 

## Install VPN Service
Let's start with creating a VPN Server, so we can use any computer to continue working out our virtual home environment and don't have to use this ubuntu machine using the hypervisor's webinterface - streaming. 

- Menu->System->Package Manager** and install the openvpn-client-export.

- Menu->VPN->openVPN->Wizard** and go with the wizard. First screen will create a "Certificate Authority(CA)" for you, the entity that handles your certificates. I call it "openHouseCA", rest is optional. Next step is to create the Server Certificate, I choose "openHouse_VPN_Server". Next screen is for the openVPN server itself, with a description like "openVPN via pfSense". Here, scroll down to "*Tunnel Network*" and fill in the IPs available for the connected clients (e.g. 10.1.0.0/16) and scroll to "*Local Networks*" and fill in the Network range(s) those clients should have access to (e.g. 10.0.0.0/16). The last step means checking both checkboxes that will set up pfSense's Firewall rules to allow such a connection. 

- Menu->System->User Manager and enter Name and Password and choose "create certificate" with a description like "openHouse_PhiL" - the user does not need any permissions whatsoever.

- Menu->VPN->openVPN->export and scroll down to where you can see a list of users and next to it, the install-files for their access into the network. I download the windows client, a self-extracting 7Zip-Exe and installed it. Running it will show a taskbar-icon that can "connect" you to your home network. Once connected, you should be able to reach all the webinterfaces for the previously installed instances. From now on, you don't need to work in the VMware Client-Stream-Window...

## Connect Hypervisor Management to LAN
In your real home, you can connect to your (dedicated) hypervisor using a webinterface from within your local network. Currently, you work using a private connection between the hypervisor and your vmware player's host. We add another Management Nic to the hypervisor that is connected to the LAN by:
- Hypervisor's Webinterface->Network->VMkernel NIC->Add VMkernel NIC for Port group LAN. Check the box "management".

## Manage IP-Addresses
If you assign static IP addresses directly on the Instances (openhab, gitlab etc), they will not be routed/reachable if you try it as a VPN client (took me 2 days to figure that one out). So we manage the IPs using pfSense:
- menu->status->dhcp leases: the little white plus box on the right gives you the option to use a static IP for that instance(mac-address). I assign all my server an IP range in the 0 and my computers/tables/phones etc in the 1s:
    - 10.0.0.1 is reserved and used for pfSense
    - 10.0.0.2 will be the Hypervisor
    - 10.0.0.3 will be OpenHAB
    - 10.0.0.4 will be GitLab
    - 10.0.1.1 will be Ubuntu

<<<<<<< HEAD
My logic for IP address is like that:

    - 10.0.0.0/24 for all Server     
    - 10.0.1.0/24 for all Clients
    - 10.0.10.0/24 for all DHCP clients
    - 10.0.20.0/24 for all IoT devices
    - 10.1.0.0/16 for al VPN clients

### Step 4: Prepare Guest-Network
Guests should not have access to anything in the LAN, but should be able to connect to the internet. We add a VLAN for that purpose ->menu->interfaces->assignment->VLAN using a number (e.g.10) and a Priority (0 = low Priority) on parent LAN. We then add this VLAN as an interface in the tab interface assignments and configure it to be enabled, name GuestVLAN and to use a static IP (192.168.0.1/20). FInally, we go to Menu->Services->DHCP-Server and choose the Tab GuestVLAN and enable a DHCP Server for the full availbale range. If we now connect anything to the VLAN 10, they will become guests. We have to remember that for the installation of our access points later. 

# Preparation of GitLab
## Create the OpenHAB structure
=======
# Step 3: Configure everything
## Create the OpenHAB structure in GitLab
>>>>>>> b32f64c09242e4c0a655ae2eafc837f3c81082fb
Next, we create a "group" (e.g. openHouse) to collect all things openHouse related. In there, we create a subgroup (e.g. OpenHAB) to collect all things OpenHAB related. In there, we create 2 projects:
* var_lib_openhab2 
* etc_openhab2

## Finalize Installation of OpenHAB
Let's ssh (in windows, use powershell) into Openhab (command is ssh youruser@10.0.0.3) and:

- follow [those steps](https://www.openhab.org/docs/installation/openhabian.html#manual-setup) to get openhabian installed
- use the openhabian-config tool to add some "optional components"
    - Mosquitto (also see [here](http://docs.openhab.org/v2.1/addons/bindings/mqtt1/readme.html))
    - influxDB+Grafana (also see [here](https://community.openhab.org/t/influxdb-grafana-persistence-and-graphing/13761))
    - Speedtest-cli (also see [here](https://community.openhab.org/t/speedtest-cli-internet-up-downlink-measurement-integration/7611))
- use the openhabian-config tool to "Apply improvements"
- use the openhabian-config tool to "OpenHab related" and setup nginx as reverse proxy, so you can access openhab using http(s)://10.0.0.3 (without the port 8080)

Using the browser, we connect to https://10.0.0.3 and install the "standard packages".

## push OpenHab Config to GitLab
Next, we go in those important config folders and sync them with our Git-Projects. (TODO) - support for SSL.

    export GIT_SSL_NO_VERIFY=true  
    cd /etc/openhab2  
    git init
    git remote add origin https://10.0.0.4/openHouse/openHAB/etc_openhab2.git
    git add .
    git commit -m "Initial commit"
    git push -u origin master
    cd /var/lib/openhab2
    git init
    git remote add origin https://10.0.0.4/openHouse/openHAB/var_lib_openhab2.git
    git add .
    git commit -m "Initial commit"
    git push -u origin master



## Install Backup Routines in the hypervisor
Nearly done. Now Let's talk about backup and restore. We need some space somewhere to store the backup. I will use my (real, not virtual) Synology for that. There, I created a new shared folder named VMWare_Backups on a non-redundant volumne(I don't need backups of backups I say) and activated NFS access for the (WAN-side)IP of this virtual machine on the NFS-permissions tab.

Using the hypervisor's webinterface-Storage->create new data storage, I used those information to add the NAS-drive to the VMWare Server. PS: Do not use special characters nor spaces in the name of the Storage, even if you could.

Download and install [ghettoVCB](https://github.com/lamw/ghettoVCB) as explained in the GitHub Readme. Read the [Documentation](https://communities.vmware.com/docs/DOC-8760) because you have to change at least the file ghettovcb.sh parameter VM_BACKUP_VOLUME.
To connect to the servers's ssh interface, you have to enable it first: 

- webinterface->host->action->services->enable ssh 

Sidenote: I had to cp it to /vmfs/volumes/datastore1 first as it was read only within /opt/ghettovcb/bin directory. this way, I could download/change/upload it, avoiding that crappy VI editor. 

To do this automatically every night at 1:55, add this line to file "/var/spool/cron/crontab/root"

    55   1    *   *   *   /opt/ghettovcb/bin/ghettoVCB.sh -a -l /vmfs/volumes/SynologyNAS/backup.txt
(the cron job at night only works if that VM is turned on, duh).

This is also the way you "transfer" virtual instances from one machine to another. Once the development is completed and the hardware is available, I will backup to my NAS and restore them on that dedicated Server. We will also add a function in OpenHAB to create those backups on the press of a button. 

# Final Words
Hope you could follow the steps so far. What you have now is "one" virtual machine that represents a big part of the software in your home automation scenario in your home network. If you feel it to be a "slower than expected" I too think so. But once those VMs were uploaded to a dedicated VMware hypervisor hardware, it became very smooth and performant. 
But that was just the beginning, to warm up. What's next:

### Autostart everything
In the hypervisor's webinterface->Manage->Autostart, you can define that with the VMware Server, all instances will turn on automatically as well. Verify that they all start automatically when the host VM (esxi) starts. pfSense should boot first. 

### Configure OpenHAB
Check each the subsection of the Instances that have been installed for more in-depth options and packages to improve and build those instances. 

### Move to Production
Ready for production? Check the subsection of hardware to get your own dedicated VMWare Server, then just restore the backup'ed instances on that server and run them. 

