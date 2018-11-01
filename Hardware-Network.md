# Overview
A reliable Network is important for a smart home. If the desired commands do not reach the device, it can kill the mood. So here are my thoughts around the hardware that I use to connect all the things.

My current network consists of the following devices:
- 1 VMware Esxi Server
- 2 private Laptops
- 2 business Laptops
- 1 Desktop
- 2 Phones
- 3 Survaillance Cams 
- 1 Doorbird intercom
- 1 Synology NAS
- 1 UPS


## Requirements
As I don't have space for a dedicated rack, the components must be small and silent. The APs and Cams work with would really benefit from a PoE-Switch. Oh, and I live on a budget.

## Cheap vs expensive networking
Having such a small network, I originally wanted to build it with high quality network equipment. But at the end - because it is a small network - it made me wonder if it's worth the price and where to draw the line. At the end, I choose the following setup:

- free modem provided by ISP
- doing gateway, firewall, IDS, Routing etc. using PFsense in a virtual Instance
- 2 non-managed fanless PoE Switches [DES-1008P](https://amzn.to/2Jr6qEV)
- High Quality Access Points [Ubiquiti's Unifi AP AC NanoHD](https://amzn.to/2SqbjBZ)

As most of my devices will be connected by WiFi, so I did spend the money there. Those Access Points have MuMiMo-Technology (love that wording) and enough bandwith for me and my wife to stream seperate things and include extras like the extra guest network capabilities. 

I did not spend the money on a dedicated gateway device like for example the [SG-3100](https://www.netgate.com/solutions/pfsense/sg-3100.html) because I have a VMWare server and where is the point in having a virtual machine server if I buy or create dedicated hardware to fullfill individual tasks :) I also feel more safe as I can restore the gateway virtually on any computer that has 2 network connections.

I went for 2 switches because there is no *fanless* 16 port PoE Switch available. 
- The mroe expensive but nicer setup would consist of those 2 Ubiquiti Switch(es) [US-8](https://amzn.to/2Sr26Jx) and [US-8-150W](https://amzn.to/2Sohq9X)(Poe) for currently 285€. 
- Alternately, going with zyxel switches instead [GS1900-8](https://amzn.to/2CKfF1A) and [GS1900-8HP](https://amzn.to/2CL4up6) would draw 175€ from my budget. 
- using non-managed switches is the cheapest option, e.g. using 2 of those [DES-1008P](https://amzn.to/2Jr6qEV) for a total of 110€
- If fanless is not important, an unmanaged 16 port PoE Switch [gs116lp](https://amzn.to/2AxVsuj) is available for 169€, if you want it managed by unifiy, it is [US-16-150W](https://amzn.to/2AvsjQh) for 288€

Although the two Ubiquiti Switches are most attractive from a "prosumer" point of view, I draw the line here as they are nearly 3 times more expensive than the two cheaper non-managed switches. As most of my networking activity is wireless streaming, I don't see my need for the high end solution.
