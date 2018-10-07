# Introduction
I'd like to start with the explaining why I use virtualization for my setup and not the more "common" approach to use a raspberry pi. That decision is based on the following circumstances:
I need a system that is running 24/7. I have no time to work on hardware and software fixes. Once set up, it needs to run. Not for weeks or month, but years. And in case something breaks, I need to get it back up and ready quickly. With that requirement in mind, I have had 2 choices.

## Solution 1: Everything is installed on Raspberry Pi(s).
You have a Raspberry Pi for each major service. For example, one Raspberry Pi using Openhabian, with Grafana, NodeRed, ChatBot etc. installed, and another Raspberry Pi with OpenVPN and PFSense. And then a windows machine running VisualCode and other tools to work on Openhabian and it's components (e.g. z-wave cloner). And maybe one for local GitLab to trace every change.
A regular job runs a DD command to clone the SD Card to a NAS and in case something breaks, a backup SD card is written with the latest backup or a backup Raspberry Pi is pulled out of the drawer and everything is back running again. 
Sidenote: I tried the amanda solution but really didn't like it, and for my scenario, I don't need to backup the configuration when I can backup the whole SD card. I also looked into outsourcing the SD card to the NAS to avoid SD Card issues, [Tutorial1](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bootmodes/net_tutorial.md)
[Tutorial2](https://developer-blog.net/raspberry-pi-ueber-das-netzwerk-booten/), but that just shifts the problem from SD failure to NAS failure, which is rare yes, but has way more consequences and is not fixed in hours, and I have no experience in running an important system over a network with the possible downsides.

### Advantages: 
- Easy and cheap setup that can be replaced quickly because identical hardware is cheap.
### Disadvantages: 
- I read the SD-Cards are not that reliable, so that will happen more often that I like
- Performance is not the best, it"s a raspberry. 

## Solution 2: Everything is virtualized
8 years ago, I bought a celeron headless Celeron 1500U with 8Gb of ram and its running VMware hypervisor on it. 24/7 since then (on WD back 2,5" HDD!), besides some downtimes when I moved between cities or moved from the states back to Germany. I have instances running for Mail (Zimbra), Windows, I had a NAS, PFSense and OpenVPN Access server, and this was my play-area since I started with OpenHAB in 2013 or so. 
For the given scenario, I create an instance for each major service, like Openhab is one instance, PFsense is another etc. All services (expect the synology-NAS, which I love as it is) would be virtual running on that machine. The windows instance has Veeam running to backup all VMs regularily to the NAS. 
In case the VM breaks, I can start up any one of my computer (e.g. my old lenovo Thinkpad T410) and run all VMs from there using VMware Workstation. In case any Instance breaks (probably miss-configuration while playing), I can revert the changes using those backups or snapshots which I normally do before touching an instance. 

### Advantages: 
- Performance is great
- Realiable hardware
- Hardware can upgrade in the future without touching the software
### Disadvantages: 
- Expensive
- Single point of failure

## Conclusion
If you are running OH on a Raspberry Pi and have a second raspberry Pi in your drawer, and you develop and control the OpenHAB device from a dedicated laptop, than you have a decent concept from a backup and development perspective and you can react quickly in case something breaks.
If you change things, you would just try it out in the productive environment and if it didn't work out at the end, you will reverse to the last clone. Assuming Raspberry Pi 4 is backwards compatible, you can even upgrade on performance. 

For me, I will choose the virtual solution. In case software or hardware breaks, I can get back to a working system fast too. Additionally, I have big performance benefits over the raspberry Pi and from experience, those VMs do not fail me. With that many services on my network and in my basement to play with, I will have that VMware Server anyway and see no reason not to use that for the OpenHab work.

# Overview of the hardware and software
## Hardware
- My [VMware Hypervisor](https://www.vmware.com/de/products/vsphere-hypervisor.html) is running on a Celeron 1500U with 8GB Ram for 8 years now, 24/7, on a 2.5"laptop HDD (WD Black!) with 100GB with no problems. It has 2 ethernet connections and 4 USB Ports and is running with 12V DC 100W power supply (drawing an average of 15W).
- a 8-port PoE Switch
- 4 wireless access points
- a Philis Hue bridge connected to that switch (plus Backup)
- 3 Amazon Echos
- a Homematic CCU3 (plus Backup)
- 1 Z-Wave USB Stick (plus Backup)
- 1 Synology NAS
- 1 UPS for uninterrupted power

## Software
I have the following virtual instances running on my server:
- Windows 10 with
  - [Teamviewer](https://www.teamviewer.com/) so I can remotely connect to it
  - [Visual Code](https://code.visualstudio.com/) (to edit the openhab config files)
    - with GIT to sync it to a GITlab server
  - Browser with lots of Home Automation related favorites
  - many cloned home automation git repositories to get inspired
  - VMware vSphere client
  - [Veeam VM-Backup](https://www.veeam.com/de/virtual-machine-backup-solution-free.html) (this is actually the reason this Instance is running on Windows and not Ubuntu, too)
- [Openhabian](https://www.openhab.org/docs/installation/openhabian.html#quick-start) on Ubuntu
  - with those addons:
    - [Grafana](https://community.openhab.org/t/influxdb-grafana-persistence-and-graphing/13761#grafana-setup)
    - (soon) [HABot](https://github.com/ghys/habot)
  - with those bindings
    - Amazon echo control
    - Expire
    - Exec
    - Http 
    - Hue
    - Yahoo weather
    - Z-wave
  - with those MISC
    - OpenHAB Cloud connector
    - REST Documentation
  - with those persistences
    - InfluxDB (v1.0)
  - with those transformations
    - Exec transformation
    - RegEx transformations
  - with those User Interfaces
    - Basic UI
    - HABmin
    - HABPanel
    - Paper UI
![openHouse Vmware Instance of OpenHAB Installation Overview](https://raw.githubusercontent.com/openPhiL/openHouse/master/Wiki_images/openHouse_VMware_openhab_overview.png)
- (currently offline) [Gitlab Community Edition](https://about.gitlab.com/installation/#ubuntu) on Ubuntu
- (currently offline) [PFSense Community Edition](https://www.pfsense.org/download/) 

# Overview of the network
The internet connection is handled by a dedicated router and the only device that is connected to the router is the VMWare Server on eth0. Using a Vswitch, eth0 is connected to the PFsense Instance that is acting as router and firewall to seperate the WAN from my LAN.
Using another vSwitch, I connect all VM instances to eth1 of the VMWare Server that is connected to my physical 8-port PoE switch that is connected to the other cabled items in my house. 
![OpenHouse Network Infrastructure Overview](https://raw.githubusercontent.com/openPhiL/openHouse/master/Wiki_images/openHouse_network_infrastructure_overview.png)
