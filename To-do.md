### Configure WAN and Data LED's through 01_leds file
Doable but requires kmod-ledtrig-netdev kernel module which adds on what I consider bloat. WAN status can already be observed when the designated WAN port's LED is blinking fast, indicating RX/TX activity. Ethernet LED's are connected to the switch's built-in LED controller which doesn't eat CPU cycle and memory.

Because the RX/TX status is already wired, the only status to do is 'Link'. It shows whether WAN connection is established, thus a simple on/off state. Installing a kernel module for this trivial function seems counter productive.