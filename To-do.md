### Configure WAN and Data LED's through 01_leds file [NFA]
Doable but requires kmod-ledtrig-netdev kernel module which adds on what I consider bloat. WAN status can already be observed when the designated WAN port's LED is blinking fast, indicating RX/TX activity. Ethernet LED's are connected to the switch's fixed LED controller which doesn't eat CPU cycle and memory.

Because the RX/TX status is already wired, the only status to do is 'Link'. It shows whether WAN connection is established, thus a simple on/off state. Installing a kernel module for this trivial function seems counter productive.

***
### Batch processing of network packets [PENDING]
This feature is introduced in kernel v4.19 but until now (20190619 - kernel v5.2 in development) the bcm63xx_enet driver (and also almost all ethernet driver in upstream kernel source) does not have it. This will have to wait until 2020 when kernel v4.19 is used in OpenWrt. Seems easy to add.

[https://lwn.net/Articles/763056/](https://lwn.net/Articles/763056/)

Update 1 Jul 2019: Attempts to do simple batching on kernel v4.14 by looping netif_receive_skb() separately using a list resulted in kernel crash. Logically it should not happen. No further attempts in order to preserve flash memory life.

Update 19 Oct 2020: Using OpenWrt-master on kernel v5.4 and a BCM6328 router, I'm able to have netif_receive_skb_list working nicely, noticeably reducing RX workload. Will integrate in the next OpenWrt stable version.

***
### Bulk network packet transmission [DONE]
Introduced in kernel v3.18. A bit of complexity because hardware (DMA) is involved and implementation is not uniform across different drivers. This function only activates when certain conditions are met, mainly when the TX in the kernel is swamped. For routing purpose, flow offload and RX batch processing creating higher TX pressure may trigger this. API: netdev_xmit_more()

[https://lwn.net/Articles/615238/](https://lwn.net/Articles/615238/)

[http://netoptimizer.blogspot.com/2014/10/unlocked-10gbps-tx-wirespeed-smallest.html](http://netoptimizer.blogspot.com/2014/10/unlocked-10gbps-tx-wirespeed-smallest.html)

Update 17 Jun 2020: This requires BQL to be enabled in driver, which bcm63xx_enet isn't.

Update 30 Nov 2020: I've submitted a PR to OpenWrt and enabled this feature in BCM6333. It's not earth-shattering because xmit_more rarely triggers. There is no reduction in performance with the extra code though.

***
### Change dev_kfree_skb() to dev_consume_skb_any() [NFA]
when freeing skb's transmitted successfully. May not be implemented because it is only useful for debugging. It still wraps kfree_skb() internally and has an attribute indicating the skb being consumed or not.

[https://patchwork.ozlabs.org/patch/297131/](https://patchwork.ozlabs.org/patch/297131/)

### Added 19 Oct 2020: Change dev_kfree_skb() to napi_consume_skb() in TX path [BUSTED]
to take advantage of bulk free infrastructure. Probably can look into napi_alloc_skb for rx reclaim, not sure if fits into the function's usage description.

Update 30 Nov 2020: No change in performance. Sometimes it might reduce performance by a bit.

***
### Generic Receive Offload (GRO) / Generic Segmentation Offload (GSO) support [Deprecated by netif_receive_skb_list() in v4.19][BUSTED]
Main use of GRO is to merge compatible packets during RX so as to reduce workload in routing/firewall/etc. GSO complements by splitting the packets again before TX. API: napi_gro_receive()

netif_receive_skb_list() does not add extra workload but optimizes cache access that surpasses GRO performance. There is a planned GRO optimization that uses skb list but its performance is inconclusive.

Update 1 Jul 2019: Test on openwrt-master showed some performance decrease without flow offload. It performed badly with flow offload, registering increases in the low single digits. Avoid GRO at all cost to reap the full benefit of flow offload. It can be theorized that GRO may perform better with larger packet queue so that it can combine more packets. However larger packet queue means more memory is needed.

Update 19 Oct 2020: This needs hardware checksum offload to really boost performance. GRO/GSO put substantial checksum workload on the CPU. Some OpenWrt targets have removed GRO support because of this.

***
### Move DMA write in bcm_enet_refill_rx() main loop [BUSTED]
to outside of it, thereby reducing multiple DMA writes to only one.

Update 1 Jul 2019: Tests on openwrt-master showed no performance increase, but in fact decreased slightly probably due to addition of some simple instructions and proved that (at least that particular) DMA write has no penalty.

***
### Increase NAPI poll weight from current 16 [NFA]
The increasing overhead of latest kernel code mean that softirq rate can be reduced to lessen interrupts on CPU. Weight can be increased to 32 or 64 that are common in other drivers.

Update 19 Oct 2020: Opinions are split whether increasing or decreasing weight is better. Decreased weight puts less pressure on d-cache, thereby increasing skb reuse and cache warmth. Increased weight reduces interrupt frequency at the cost of latency and memory usage, ergo the cache pressure.

***
### Use build_skb() [WIP]
The function build_skb() is used to increase cache-use efficiency by delaying skb initialization until just before packet processing. Between initialization and packet processing, the skb is still hot in the cache therefore increasing cache-use efficiency. Before build_skb() is used, memory buffer is used to store packet data.

[https://git.sphere.ly/varun.chitre15/thunderzap_sprout/commit/e52fcb2462ac484e6dd6e68869536609f0216938](https://git.sphere.ly/varun.chitre15/thunderzap_sprout/commit/e52fcb2462ac484e6dd6e68869536609f0216938)

Update 19 Oct 2020: Too much code to change for this chipset going into sunset.

Update 30 Nov 2020: I've changed the driver code to use build_skb. It's easier than I thought. However, there is no performance boost but a slight decrease. It needs to combine with NET_IP_ALIGN and netif_receive_skb_list() to outperform upstream code. Unfortunately, BCM6333 does not support NET_IP_ALIGN so this feature will probably be left out.