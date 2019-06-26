### Configure WAN and Data LED's through 01_leds file
Doable but requires kmod-ledtrig-netdev kernel module which adds on what I consider bloat. WAN status can already be observed when the designated WAN port's LED is blinking fast, indicating RX/TX activity. Ethernet LED's are connected to the switch's built-in LED controller which doesn't eat CPU cycle and memory.

Because the RX/TX status is already wired, the only status to do is 'Link'. It shows whether WAN connection is established, thus a simple on/off state. Installing a kernel module for this trivial function seems counter productive.

***
### Batch processing of network packets
This feature is introduced in kernel v4.19 but until now (20190619 - kernel v5.2 in development) the bcm63xx_enet driver (and also almost all ethernet driver in upstream kernel source) does not have it. This will have to wait until 2020 when kernel v4.19 is used in OpenWrt. Seems easy to add.

[https://lwn.net/Articles/763056/](https://lwn.net/Articles/763056/)

***
### Bulk network packet transmission
Introduced in kernel v3.18. A bit of complexity because hardware (DMA) is involved and implementation is not uniform across different drivers. This function only activates when certain conditions are met, mainly when the TX in the kernel is swamped. For routing purpose, flow offload and RX batch processing creating higher TX pressure may trigger this. API: netdev_xmit_more()

[https://lwn.net/Articles/615238/](https://lwn.net/Articles/615238/)

[http://netoptimizer.blogspot.com/2014/10/unlocked-10gbps-tx-wirespeed-smallest.html](http://netoptimizer.blogspot.com/2014/10/unlocked-10gbps-tx-wirespeed-smallest.html)

***
### Change dev_kfree_skb() to dev_consume_skb_any()
when freeing skb's transmitted successfully. May not be implemented because it is only useful for debugging. It still wraps kfree_skb() internally and has an attribute indicating the skb being consumed or not.

[https://patchwork.ozlabs.org/patch/297131/](https://patchwork.ozlabs.org/patch/297131/)

***
### Generic Receive Offload (GRO) / Generic Segmentation Offload (GSO) support [Deprecated by netif_receive_skb_list() in v4.19]
Main use of GRO is to merge compatible packets upon RX so as to reduce workload in routing/firewall/etc. GSO complements by splitting the packets again before TX. API: napi_gro_receive()

netif_receive_skb_list() does not add extra workload but optimizes cache access that surpasses GRO performance. There is a planned GRO optimization that uses skb list but its performance is inconclusive.

***
### Move DMA write in bcm_enet_refill_rx() main loop
to outside of it, thereby reducing multiple DMA writes to only one.

***
### Increase NAPI poll weight from current 16
The increasing overhead of latest kernel code mean that softirq rate can be reduced to lessen interrupts on CPU. Weight can be increased to 32 or 64 that are common in other drivers.