Up until recently there seemed to be no working proof of OpenWRT supporting the Broadcom BCM6333, even though its chipset family (bcm63xx) were (and still are) very popular in the OpenWRT community for more than a decade. Unlike its sister chipsets, there is little to no information on what differentiates the BCM6333. Luckily, it shares the same CPU ID and most of the internals with BCM6338 which was quite popular.

Basing the initial port on BCM6338 examples was a failure as it could not initiate the external switch chip. While other problems such as SPI flash read/write and switch VLAN support were solved with some detective work, the BCM6333-switch interface proved elusive. This endeavour went on and off for a few years until recently I stumbled upon an FCC database for a BCM6333-based board, complete with full schematics! This was how I discovered that the SoC was connected to the switch using MDIO-GPIO and Ethernet via chip-to-chip direct connection. This is totally different from how the bcm63xx family in OpenWRT were implemented. There was no precedence for such design. Normally the bcm63xx family would connect to a switch chip using dedicated MII and MDIO buses.

And so I spent a few weeks of reading, coding and flashing until the I could successfully ping the router. There was a bit of luck involved as I still don't completely understand the Linux device driver architecture and the solution seems like a hack. But hey it's working!

The BCM6333 was designed for the DSL era and couldn't keep up with modern 1Gbps fibre internet. It can perform at ~15 Mbps (~30 Mbps with flow offload from OpenWrt v19.07 onwards!) with IPv4 + NAT + PPPoE. Please enable flow offload for free <=2x throughput uplift!


### What's working
* IPv4 - IPv6 is currently useless for my ISP, thus not installed.
* BCM5325E switch with VLAN ID >15 - Just don't specify VLAN ID's with the same lower 4 bits.
* SPI flash read/write


### What's not working
* DSL core - No complete implementation
* Wifi - No SDIO driver and documentation for the bcm63xx family
* CPU port override - BCM5325E only supports overriding MII port state, not the individual Ethernet ports.


### Possible routers to support
* D-Link DSL-2640B ver. T1 (Board ID 96333W)  
Note: I have 1 with ISP customised firmware. Unfortunately there's no firmware file online and attempts to backup the firmware from the flash chip failed. I've tried cfetool and ramdisk with no success. The dm command in the firmware's CFE crashes after dumping 1MB and I can't get any firmware (1703KB is the leanest I've gotten on v19.07) to boot in the RAM. Curiously the firmware, made in 2012, is much newer than the last SEA version in 2010. I have not wipe out the stock firmware to test OpenWrt but you guys out there can do it. Just feedback to me on what's not working.
**Update 20201103**: I've been testing this device on ramdisk version of OpenWrt v14.07 "Barrier Breaker". Fortunately it doesn't differ much from other BCM6333 devices, except for almost all LEDs that run from the switch chip.
### Performance
With PPPoE, VLAN, NAT, DHCP, DNS forwarding, default firewall configurations
Speedtest.net - ~16/15 Mbps down/up. Relatively close to DSL max speed considering modern kernel overhead.
**Update 20200210**: v19.07.1 can perform at ~18 Mbps down/up without PPPoE and DNS forwarding. _**>=30 Mbps with flow offloading.**_

### Future
**Update 20200210**: _**[DONE]**_ Official support in Linux kernel v4.14 LTS with backported flow offload via future OpenWRT version. Will probably boost speed to 30+ Mbps.

Batch processing of network packets using netif_receive_skb_list in Linux kernel <=v4.19 LTS in the next OpenWRT version. Will probably boost speed by 25%.