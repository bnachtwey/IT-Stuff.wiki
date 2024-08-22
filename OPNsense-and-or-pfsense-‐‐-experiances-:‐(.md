Having a proxmox virtual environment, I'd like to control the traffic of all my VMs and setting up dedicated VLANs.<br>
Sure, proxmox itself offers a rich opportunity for defining rules including NATing and PATing and so on -- usable if you're a guru in the iptables CLI.

So it seems obvious installing another VM with a common firewall that also allows to monitor the traffic, perhaps doing QoS and -- most important allows to do the setup without being a network nerd.

After some research two firewalls seems to fit my requirements:
- opnsense
- pfsense

While pfsense has a community edition, you have to pay for the access with lots of personal data, so I started with opnsense, which is really open source, later on I guess the full path for the pfsense ISO images and could get it, too ;-)

Starting with a summary, you really don't need such a deep knowledge on IPTABLES as for the proxmox FW, but lots of patience and a deeper understanding of both products instead ... and being a network nerd would be helpful at all :-(

The main pain points:
- you can only access the firewall from the so called "LAN" side.<br> Before starting you must set up a bypass bridge with another VM otherwise no access is possible.<br> As mentioned before, I'm not a netword nerd, but is bypassing a firewall a really good idea?
- There a many descriptions how to access the GUI from outside, but unfortunately the GUI shows many submenues, but the links behind are completely broken if you come from then "WAN", so better set up the bypass.
- during installation many things are automatically configured, such as DHCP servers -- as well for the LAN as for the WAN.<br> you're well advised to pull the network cable on the WAN side, if the VM should not disturb the running environment.

