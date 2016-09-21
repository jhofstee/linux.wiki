	[    0.000000] Booting Linux on physical CPU 0x0
	[    0.000000] Initializing cgroup subsys cpuset
	[    0.000000] Initializing cgroup subsys cpu
	[    0.000000] Initializing cgroup subsys cpuacct
	[    0.000000] Linux version 4.4.0-00006-g75dbf72-dirty (jeroen@blue) (gcc version 5.4.0 20160609 (Ubuntu/Linaro 5.4.0-6ubuntu1~16.04.1) ) #69 SMP Wed Sep 21 10:08:44 CEST 2016
	[    0.000000] CPU: ARMv7 Processor [411fc087] revision 7 (ARMv7), cr=10c5387d
	[    0.000000] CPU: PIPT / VIPT nonaliasing data cache, VIPT nonaliasing instruction cache
	[    0.000000] Machine model: VictronEnergy CCGX (with TAM3517 SOM)
	[    0.000000] cma: Reserved 16 MiB at 0x8e800000
	[    0.000000] Memory policy: Data cache writeback
	[    0.000000] On node 0 totalpages: 65024
	[    0.000000] free_area_init_node: node 0, pgdat c0a2e980, node_mem_map cfbb1000
	[    0.000000]   Normal zone: 576 pages used for memmap
	[    0.000000]   Normal zone: 0 pages reserved
	[    0.000000]   Normal zone: 65024 pages, LIFO batch:15
	[    0.000000] CPU: All CPU(s) started in SVC mode.
	[    0.000000] AM3517 ES1.1 (l2cache sgx neon )
	[    0.000000] PERCPU: Embedded 14 pages/cpu @cfb3f000 s24680 r8192 d24472 u57344
	[    0.000000] pcpu-alloc: s24680 r8192 d24472 u57344 alloc=14*4096
	[    0.000000] pcpu-alloc: [0] 0
	[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 64448
	[    0.000000] Kernel command line: console=ttyO0,115200n8 root=ubi0:rootfs rootfstype=ubifs ubi.mtd=9 omapdss.def_disp=lcd omapfb.vram=0:2M vram=2M mtdparts=omap2-nand.0:512k(MLO),1m(u-boot),256k(env1),256k(env2),1m(u-boot2),256k(bootparms),768k(splash),6m(kernel),200m(data),-(rootfs)
	[    0.000000] PID hash table entries: 1024 (order: 0, 4096 bytes)
	[    0.000000] Dentry cache hash table entries: 32768 (order: 5, 131072 bytes)
	[    0.000000] Inode-cache hash table entries: 16384 (order: 4, 65536 bytes)
	[    0.000000] Memory: 221904K/260096K available (6893K kernel code, 754K rwdata, 2324K rodata, 444K init, 8283K bss, 21808K reserved, 16384K cma-reserved, 0K highmem)
	[    0.000000] Virtual kernel memory layout:
	[    0.000000]     vector  : 0xffff0000 - 0xffff1000   (   4 kB)
	[    0.000000]     fixmap  : 0xffc00000 - 0xfff00000   (3072 kB)
	[    0.000000]     vmalloc : 0xd0800000 - 0xff800000   ( 752 MB)
	[    0.000000]     lowmem  : 0xc0000000 - 0xd0000000   ( 256 MB)
	[    0.000000]     pkmap   : 0xbfe00000 - 0xc0000000   (   2 MB)
	[    0.000000]     modules : 0xbf000000 - 0xbfe00000   (  14 MB)
	[    0.000000]       .text : 0xc0008000 - 0xc0908a44   (9219 kB)
	[    0.000000]       .init : 0xc0909000 - 0xc0978000   ( 444 kB)
	[    0.000000]       .data : 0xc0978000 - 0xc0a34bc0   ( 755 kB)
	[    0.000000]        .bss : 0xc0a37000 - 0xc124dc00   (8283 kB)
	[    0.000000] Running RCU self tests
	[    0.000000] Hierarchical RCU implementation.
	[    0.000000]  RCU lockdep checking is enabled.
	[    0.000000]  Build-time adjustment of leaf fanout to 32.
	[    0.000000]  RCU restricting CPUs from NR_CPUS=2 to nr_cpu_ids=1.
	[    0.000000] RCU: Adjusting geometry for rcu_fanout_leaf=32, nr_cpu_ids=1
	[    0.000000] NR_IRQS:16 nr_irqs:16 16
	[    0.000000] IRQ: Found an INTC at 0xfa200000 (revision 4.0) with 96 interrupts
	[    0.000000] Clocking rate (Crystal/Core/MPU): 26.0/332/600 MHz
	[    0.000000] OMAP clockevent source: timer2 at 13000000 Hz
	[    0.000031] sched_clock: 32 bits at 13MHz, resolution 76ns, wraps every 165191050201ns
	[    0.000074] clocksource: timer1: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 147020034397 ns
	[    0.000174] OMAP clocksource: timer1 at 13000000 Hz
	[    0.001629] Console: colour dummy device 80x30
	[    0.001726] Lock dependency validator: Copyright (c) 2006 Red Hat, Inc., Ingo Molnar
	[    0.001743] ... MAX_LOCKDEP_SUBCLASSES:  8
	[    0.001758] ... MAX_LOCK_DEPTH:          48
	[    0.001772] ... MAX_LOCKDEP_KEYS:        8191
	[    0.001786] ... CLASSHASH_SIZE:          4096
	[    0.001800] ... MAX_LOCKDEP_ENTRIES:     32768
	[    0.001813] ... MAX_LOCKDEP_CHAINS:      65536
	[    0.001827] ... CHAINHASH_SIZE:          32768
	[    0.001841]  memory used by lock dependency info: 5167 kB
	[    0.001856]  per task-struct memory footprint: 1536 bytes
	[    0.001900] Calibrating delay loop... 594.73 BogoMIPS (lpj=2973696)
	[    0.095769] pid_max: default: 32768 minimum: 301
	[    0.096373] Security Framework initialized
	[    0.096575] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes)
	[    0.096600] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes)
	[    0.101774] Initializing cgroup subsys io
	[    0.101948] Initializing cgroup subsys memory
	[    0.102072] Initializing cgroup subsys devices
	[    0.102217] Initializing cgroup subsys freezer
	[    0.102428] Initializing cgroup subsys perf_event
	[    0.102547] CPU: Testing write buffer coherency: ok
	[    0.105399] CPU0: thread -1, cpu 0, socket -1, mpidr 0
	[    0.105608] Setting up static identity map for 0x80008280 - 0x800082f0
	[    0.112215] Brought up 1 CPUs
	[    0.112254] SMP: Total of 1 processors activated (594.73 BogoMIPS).
	[    0.112272] CPU: All CPU(s) started in SVC mode.
	[    0.119269] devtmpfs: initialized
	[    0.235541] VFP support v0.3: implementor 41 architecture 3 part 30 variant c rev 1
	[    0.310607] omap_hwmod: mcbsp2_sidetone using broken dt data from mcbsp
	[    0.312742] omap_hwmod: mcbsp3_sidetone using broken dt data from mcbsp
	[    0.429833] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
	[    0.433449] pinctrl core: initialized pinctrl subsystem
	[    0.442494] NET: Registered protocol family 16
	[    0.452677] DMA: preallocated 256 KiB pool for atomic coherent allocations
	[    0.456488] cpuidle: using governor menu
	[    0.457543] Reprogramming SDRC clock to 332000000 Hz
	[    0.467166] platform 480c5000.aes: Cannot lookup hwmod 'aes'
	[    0.474533] gpiochip_add: registered GPIOs 0 to 31 on device: gpio
	[    0.477169] OMAP GPIO hardware version 2.5
	[    0.479551] gpiochip_add: registered GPIOs 32 to 63 on device: gpio
	[    0.483264] gpiochip_add: registered GPIOs 64 to 95 on device: gpio
	[    0.487129] gpiochip_add: registered GPIOs 96 to 127 on device: gpio
	[    0.490859] gpiochip_add: registered GPIOs 128 to 159 on device: gpio
	[    0.494499] gpiochip_add: registered GPIOs 160 to 191 on device: gpio
	[    0.497831] irq: no irq domain found for /ocp/l4@48000000/scm@2000/pinmux@30 !
	[    0.498879] irq: no irq domain found for /ocp/l4@48000000/scm@2000/pinmux@30 !
	[    0.506849] platform 480c3000.sham: Cannot lookup hwmod 'sham'
	[    0.507814] platform 480cb000.smartreflex: Cannot lookup hwmod 'smartreflex_core'
	[    0.520699] omap-gpmc 6e000000.gpmc: GPMC revision 5.0
	[    0.521043] gpmc_mem_init: disabling cs 0 mapped at 0x0-0x1000000
	[    0.523116] platform 480ab000.usb_otg_hs: Cannot lookup hwmod 'usb_otg_hs'
	[    0.533300] No ATAGs?
	[    0.533353] hw-breakpoint: debug architecture 0x4 unsupported.
	[    0.535320] omap4_sram_init:Unable to allocate sram needed to handle errata I688
	[    0.535360] omap4_sram_init:Unable to get sram pool needed to handle errata I688
	[    0.537556] OMAP DMA hardware revision 4.0
	[    0.597639] omap-dma-engine 48056000.dma-controller: OMAP DMA engine driver
	[    0.599883] of_get_named_gpiod_flags: can't parse 'gpio' property of node '/vmmc[0]'
	[    0.609228] SCSI subsystem initialized
	[    0.610533] libata version 3.00 loaded.
	[    0.629241] omap_i2c 48070000.i2c: bus 0 rev3.3 at 400 kHz
	[    0.631602] omap_i2c 48072000.i2c: bus 1 rev3.3 at 100 kHz
	[    0.632057] omap_i2c 48060000.i2c: could not find pctldev for node /ocp/l4@48000000/scm@2000/pinmux@30/pinmux_i2c3_pins, deferring probe
	[    0.632677] pps_core: LinuxPPS API ver. 1 registered
	[    0.632700] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
	[    0.632808] PTP clock support registered
	[    0.639954] clocksource: Switched to clocksource timer1
	[    0.894238] NET: Registered protocol family 2
	[    0.897574] TCP established hash table entries: 2048 (order: 1, 8192 bytes)
	[    0.897681] TCP bind hash table entries: 2048 (order: 4, 73728 bytes)
	[    0.898676] TCP: Hash tables configured (established 2048 bind 2048)
	[    0.899062] UDP hash table entries: 256 (order: 2, 20480 bytes)
	[    0.899350] UDP-Lite hash table entries: 256 (order: 2, 20480 bytes)
	[    0.901010] NET: Registered protocol family 1
	[    0.903856] RPC: Registered named UNIX socket transport module.
	[    0.903896] RPC: Registered udp transport module.
	[    0.903915] RPC: Registered tcp transport module.
	[    0.903934] RPC: Registered tcp NFSv4.1 backchannel transport module.
	[    0.911838] hw perfevents: enabled with armv7_cortex_a8 PMU driver, 5 counters available
	[    0.921140] futex hash table entries: 256 (order: 2, 16384 bytes)
	[    0.921522] audit: initializing netlink subsys (disabled)
	[    0.921938] audit: type=2000 audit(0.920:1): initialized
	[    0.930887] VFS: Disk quotas dquot_6.6.0
	[    0.931146] VFS: Dquot-cache hash table entries: 1024 (order 0, 4096 bytes)
	[    0.935125] NFS: Registering the id_resolver key type
	[    0.935810] Key type id_resolver registered
	[    0.935838] Key type id_legacy registered
	[    0.936172] jffs2: version 2.2. (NAND) (SUMMARY)  © 2001-2006 Red Hat, Inc.
	[    0.945773] io scheduler noop registered
	[    0.945836] io scheduler deadline registered
	[    0.945927] io scheduler cfq registered (default)
	[    0.949447] pinctrl-single 48002030.pinmux: 284 pins at pa fa002030 size 568
	[    0.950602] pinctrl-single 48002a00.pinmux: 46 pins at pa fa002a00 size 92
	[    0.951710] pinctrl-single 480025d8.pinmux: 18 pins at pa fa0025d8 size 36
	[    0.956933] 48050000.dss supply vdda_video not found, using dummy regulator
	[    0.957964] OMAP DSS rev 2.0
	[    0.958565] omapdss_dss 48050000.dss: bound 48050400.dispc (ops dispc_component_ops)
	[    0.960915] panel-dpi display@0: GPIO lookup for consumer enable
	[    0.960951] panel-dpi display@0: using device tree for GPIO lookup
	[    0.961090] of_get_named_gpiod_flags: parsed 'enable-gpios' property of node '/display@0[0]' - status (0)
	[    0.985639] Console: switching to colour frame buffer device 60x34
	[    0.994174] omapfb omapfb: using display 'lcd' mode 480x272
	[    1.000467] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
	[    1.010825] omap_uart 4806a000.serial: no wakeirq for uart0
	[    1.010873] of_get_named_gpiod_flags: can't parse 'rts-gpio' property of node '/ocp/serial@4806a000[0]'
	[    1.011768] 4806a000.serial: ttyO0 at MMIO 0x4806a000 (irq = 88, base_baud = 3000000) is a OMAP UART0
	[    1.873987] console [ttyO0] enabled
	[    1.881286] irq: no irq domain found for /ocp/l4@48000000/scm@2000/pinmux@30 !
	[    1.888936] omap_uart 4806c000.serial: no wakeirq for uart1
	[    1.894912] of_get_named_gpiod_flags: can't parse 'rts-gpio' property of node '/ocp/serial@4806c000[0]'
	[    1.895398] 4806c000.serial: ttyO1 at MMIO 0x4806c000 (irq = 89, base_baud = 3000000) is a OMAP UART1
	[    1.907332] irq: no irq domain found for /ocp/l4@48000000/scm@2000/pinmux@30 !
	[    1.915087] omap_uart 49020000.serial: no wakeirq for uart2
	[    1.920995] of_get_named_gpiod_flags: can't parse 'rts-gpio' property of node '/ocp/serial@49020000[0]'
	[    1.921491] 49020000.serial: ttyO2 at MMIO 0x49020000 (irq = 90, base_baud = 3000000) is a OMAP UART2
	[    1.997256] brd: module loaded
	[    2.042174] loop: module loaded
	[    2.050380] mtdoops: mtd device (mtddev=name/number) must be supplied
	[    2.059259] nand: device found, Manufacturer ID: 0x2c, Chip ID: 0xbc
	[    2.066048] nand: Micron MT29F4G16ABBDAH4
	[    2.070311] nand: 512 MiB, SLC, erase size: 128 KiB, page size: 2048, OOB size: 64
	[    2.078253] nand: WARNING: omap2-nand.0: the ECC used on your system is too weak compared to the one required by the NAND chip
	[    2.090306] 10 cmdlinepart partitions found on MTD device omap2-nand.0
	[    2.097146] Creating 10 MTD partitions on "omap2-nand.0":
	[    2.102870] 0x000000000000-0x000000080000 : "MLO"
	[    2.119386] 0x000000080000-0x000000180000 : "u-boot"
	[    2.132020] 0x000000180000-0x0000001c0000 : "env1"
	[    2.143578] 0x0000001c0000-0x000000200000 : "env2"
	[    2.154949] 0x000000200000-0x000000300000 : "u-boot2"
	[    2.167013] 0x000000300000-0x000000340000 : "bootparms"
	[    2.178997] 0x000000340000-0x000000400000 : "splash"
	[    2.191026] 0x000000400000-0x000000a00000 : "kernel"
	[    2.207420] 0x000000a00000-0x00000d200000 : "data"
	[    2.393313] 0x00000d200000-0x000020000000 : "rootfs"
	[    2.675756] libphy: Fixed MDIO Bus: probed
	[    2.680740] CAN device driver interface
	[    2.729873] davinci_mdio davinci_mdio.0: davinci mdio revision 1.5
	[    2.736369] davinci_mdio davinci_mdio.0: detected phy mask fffffffe
	[    2.748622] libphy: davinci_mdio.0: probed
	[    2.753165] davinci_mdio davinci_mdio.0: phy[0]: device davinci_mdio.0:00, driver SMSC LAN8710/LAN8720
	[    2.767385] mousedev: PS/2 mouse device common for all mice
	[    2.773702] i2c /dev entries driver
	[    2.782963] ledtrig-cpu: registered to indicate activity on CPUs
	[    2.791649] oprofile: using arm/armv7
	[    2.796810] Initializing XFRM netlink socket
	[    2.802116] NET: Registered protocol family 10
	[    2.811683] sit: IPv6 over IPv4 tunneling driver
	[    2.820686] NET: Registered protocol family 17
	[    2.825495] NET: Registered protocol family 15
	[    2.830318] can: controller area network core (rev 20120528 abi 9)
	[    2.837064] NET: Registered protocol family 29
	[    2.841828] can: raw protocol (rev 20120528)
	[    2.846510] can: broadcast manager protocol (rev 20120528 t)
	[    2.852575] can: netlink gateway (rev 20130117) max_hops=1
	[    2.859196] Key type dns_resolver registered
	[    2.864175] omap2_set_init_voltage: unable to find boot up OPP for vdd_mpu_iva
	[    2.871823] omap2_set_init_voltage: unable to set vdd_mpu_iva
	[    2.877885] omap2_set_init_voltage: unable to find boot up OPP for vdd_core
	[    2.885227] omap2_set_init_voltage: unable to set vdd_core
	[    2.892852] PM: no software I/O chain control; some wakeups may be lost
	[    2.899982] pm: Failed to request pm_wkup irq
	[    2.904642] ThumbEE CPU extension supported.
	[    2.909179] Registering SWP/SWPB emulation handler
	[    2.914290] SmartReflex Class3 initialized
	[    2.939127] rtc-ds1307 2-0068: rtc core: registered ds1307 as rtc0
	[    2.945888] rtc-ds1307 2-0068: 56 bytes nvram
	[    2.950882] omap_i2c 48060000.i2c: bus 2 rev3.3 at 400 kHz
	[    2.958973] ubi0: attaching mtd9
	[    3.641521] ubi0: scanning is finished
	[    3.664247] ubi0: attached mtd9 (name "rootfs", size 302 MiB)
	[    3.670443] ubi0: PEB size: 131072 bytes (128 KiB), LEB size: 129024 bytes
	[    3.677647] ubi0: min./max. I/O unit sizes: 2048/2048, sub-page size 512
	[    3.684713] ubi0: VID header offset: 512 (aligned 512), data offset: 2048
	[    3.691868] ubi0: good PEBs: 2416, bad PEBs: 0, corrupted PEBs: 0
	[    3.698246] ubi0: user volume: 1, internal volumes: 1, max. volumes count: 128
	[    3.705850] ubi0: max/mean erase counter: 2/0, WL threshold: 4096, image sequence number: 352787811
	[    3.715368] ubi0: available PEBs: 0, total reserved PEBs: 2416, PEBs reserved for bad PEB handling: 80
	[    3.727150] davinci_emac davinci_emac.0: using random MAC addr: ae:8f:0e:dd:53:b9
	[    3.741407] of_get_named_gpiod_flags: parsed 'gpios' property of node '/gpio_keys/up[0]' - status (0)
	[    3.741530] of_get_named_gpiod_flags: parsed 'gpios' property of node '/gpio_keys/right[0]' - status (0)
	[    3.741620] of_get_named_gpiod_flags: parsed 'gpios' property of node '/gpio_keys/down[0]' - status (0)
	[    3.741704] of_get_named_gpiod_flags: parsed 'gpios' property of node '/gpio_keys/left[0]' - status (0)
	[    3.741790] of_get_named_gpiod_flags: parsed 'gpios' property of node '/gpio_keys/middle[0]' - status (0)
	[    3.741876] of_get_named_gpiod_flags: parsed 'gpios' property of node '/gpio_keys/escape[0]' - status (0)
	[    3.741962] of_get_named_gpiod_flags: parsed 'gpios' property of node '/gpio_keys/enter[0]' - status (0)
	[    3.745320] input: gpio_keys as /devices/platform/gpio_keys/input/input0
	[    3.754742] ubi0: background thread "ubi_bgt0d" started, PID 76
	[    3.763763] rtc-ds1307 2-0068: setting system clock to 2016-09-21 08:09:57 UTC (1474445397)
	[    3.772645] sr_init: No PMIC hook to init smartreflex
	[    3.779158] sr_init: platform driver register failed for SR
	[    3.867700] vmmc: disabling
	[    3.901919] UBIFS (ubi0:0): recovery needed
	[    4.012028] ubi0: fixable bit-flip detected at PEB 1464
	[    4.017533] ubi0: schedule PEB 1464 for scrubbing
	[    4.034712] ubi0: fixable bit-flip detected at PEB 1464
	[    4.125497] ubi0: scrubbed PEB 1464 (LEB 0:740), data moved to PEB 1456
	[    6.037016] UBIFS (ubi0:0): recovery deferred
	[    6.042805] UBIFS (ubi0:0): UBIFS: mounted UBI device 0, volume 0, name "rootfs", R/O mode
	[    6.051564] UBIFS (ubi0:0): LEB size: 129024 bytes (126 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
	[    6.062004] UBIFS (ubi0:0): FS size: 299464704 bytes (285 MiB, 2321 LEBs), journal size 9033728 bytes (8 MiB, 71 LEBs)
	[    6.073255] UBIFS (ubi0:0): reserved for root: 0 bytes (0 KiB)
	[    6.079369] UBIFS (ubi0:0): media format: w4/r0 (latest is w4/r0), UUID A01AF3BC-ADBC-4B8C-9803-ADCE1909005E, small LPT model
	[    6.092880] VFS: Mounted root (ubifs filesystem) readonly on device 0:15.
	[    6.102399] devtmpfs: mounted
	[    6.107029] Freeing unused kernel memory: 444K (c0909000 - c0978000)