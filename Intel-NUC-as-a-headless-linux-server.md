Recently I purchased an Intel NUC NUC5CPYH to replace my Raspberry Pi. This model comes with an Intel Celeron N3050 processor. You can equip it with a maximum of 8Gb RAM. My NUC has a [Kingston ValueRam 8GB DDR3 SODimm 1600MHz CL1](http://www.kingston.com/en/memory/search/?partid=kvr16ls11/8). Beware you need a SODimm of 1.35 Volt.

You can install a SSD drive in the bottom of the box. In my case I took a [Kingston 60Gb SSD](http://www.kingston.com/en/ssd/consumer/sv300s3). Just be carefull when you open the NUC since the bottom plate is connected with wires for power and data.  The disk can have a maximum thickness of 9,5mm. Basicly you just slide in the disk in it’s holder and that is it. Well designed Intel!

I’ve installed Ubuntu 16.04TLS i386 on my NUC. All hardware including the WiFi adapter is being recognised.

### Going headles

I’ve stumbled on only a tiny problem (and lots of NUC enthousiasts with me); You can not let the NUC run headless…

To overcome this problem I’ve purchased a plug from [Amazon](http://www.amazon.de/dp/B00FLZXGJ6/ref=pe_386171_130884501_TE_item_image) that simulates a screen connected to the HDMI port. It seems that Mac Mini’s have the same issue.

The trick to make the NUC start headless is to go into the BIOS (F2) and go to peripherals section and then to video. Select the HDMI as your primary source and the VGA as the secondary source (if you make use of that port). Plugin the FIT-Headless adapter and Voila! The NUC boots headless.