	U-Boot SPL 2013.01.01-00022-g463c873-dirty (Sep 17 2016 - 14:32:53)


	U-Boot 2013.01.01-00022-g463c873-dirty (Sep 19 2016 - 20:41:24)

	AM35XX-GP ES2.0, CPU-OPP2, L3-165MHz, Max CPU Clock 600 Mhz
	BPP3 + LPDDR/NAND
	I2C:   ready
	DRAM:  256 MiB
	NAND:  512 MiB
	MMC:   OMAP SD/MMC: 0
	In:    serial
	Out:   serial
	Err:   serial
	Die ID #00660001000000000146876c17005015
	Net:   DaVinci-EMAC
	gpio: pin 26 (gpio 26) value is 0
	bpp3=> tftp 80000000 ccgx/zImage && tftp 81000000 ccgx/am3517-ccgx.dtb && bootz 80000000 - 81000000
	Using DaVinci-EMAC device
	TFTP from server 10.0.0.106; our IP address is 10.0.0.250
	Filename 'ccgx/zImage'.
	Load address: 0x80000000
	Loading: #################################################################
		 #################################################################
		 #################################################################
		 #################################################################
		 #################################################################
		 #################################################################
		 #################################################################
		 #################################################################
		 #################################################################
		 #################################################################
		 #################################################################
		 #################
		 184.6 KiB/s
	done
	Bytes transferred = 3747104 (392d20 hex)
	Using DaVinci-EMAC device
	TFTP from server 10.0.0.106; our IP address is 10.0.0.250
	Filename 'ccgx/am3517-ccgx.dtb'.
	Load address: 0x81000000
	Loading: ###########
		 232.4 KiB/s
	done
	Bytes transferred = 55954 (da92 hex)
	## Flattened Device Tree blob at 81000000
	   Booting using the fdt blob at 0x81000000
	   Loading Device Tree to 8fadb000, end 8faeba91 ... OK

	Starting kernel ...

	[    0.000000] Booting Linux on physical CPU 0x0
	[    0.000000] Initializing cgroup subsys cpuset
	[    0.000000] Initializing cgroup subsys cpu
	[    0.000000] Initializing cgroup subsys cpuacct
	[    0.000000] Linux version 4.4.0-00005-g9fc1f1e (jeroen@blue) (gcc version 5.4.0 20160609 (Ubuntu/Linaro 5.4.0-6ubuntu1~16.04.1) ) #68 SMP Wed Sep 21 09:32:30 CEST 2016
	[    0.000000] CPU: ARMv7 Processor [411fc087] revision 7 (ARMv7), cr=10c5387d
	[    0.000000] CPU: PIPT / VIPT nonaliasing data cache, VIPT nonaliasing instruction cache
	[    0.000000] Machine model: VictronEnergy CCGX (with TAM3517 SOM)
	[    0.000000] cma: Reserved 16 MiB at 0x8e800000
	[    0.000000] Memory policy: Data cache writeback
	[    0.000000] CPU: All CPU(s) started in SVC mode.
	[    0.000000] AM3517 ES1.1 (l2cache sgx neon )
	[    0.000000] PERCPU: Embedded 14 pages/cpu @cfb3f000 s24680 r8192 d24472 u57344
	[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 64448
	[    0.000000] Kernel command line: console=ttyO0,115200n8 root=ubi0:rootfs rootfstype=ubifs ubi.mtd=9 omapdss.def_disp=lcd omapfb.vram=0:2M vram=2M mtdparts=omap2-nand.0:512k(MLO),1m(u-boot),256k(env1),256k(env2),1m(u-boot2),256k(bootparms),768k(splash),6m(kernel),200m(data),-(rootfs)
	[    0.000000] PID hash table entries: 1024 (order: 0, 4096 bytes)
	[    0.000000] Dentry cache hash table entries: 32768 (order: 5, 131072 bytes)
	[    0.000000] Inode-cache hash table entries: 16384 (order: 4, 65536 bytes)
	[    0.000000] Memory: 221912K/260096K available (6885K kernel code, 754K rwdata, 2324K rodata, 444K init, 8283K bss, 21800K reserved, 16384K cma-reserved, 0K highmem)
	[    0.000000] Virtual kernel memory layout:
	[    0.000000]     vector  : 0xffff0000 - 0xffff1000   (   4 kB)
	[    0.000000]     fixmap  : 0xffc00000 - 0xfff00000   (3072 kB)
	[    0.000000]     vmalloc : 0xd0800000 - 0xff800000   ( 752 MB)
	[    0.000000]     lowmem  : 0xc0000000 - 0xd0000000   ( 256 MB)
	[    0.000000]     pkmap   : 0xbfe00000 - 0xc0000000   (   2 MB)
	[    0.000000]     modules : 0xbf000000 - 0xbfe00000   (  14 MB)
	[    0.000000]       .text : 0xc0008000 - 0xc090699c   (9211 kB)
	[    0.000000]       .init : 0xc0907000 - 0xc0976000   ( 444 kB)
	[    0.000000]       .data : 0xc0976000 - 0xc0a32b60   ( 755 kB)
	[    0.000000]        .bss : 0xc0a35000 - 0xc124bc00   (8283 kB)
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
	[    0.000032] sched_clock: 32 bits at 13MHz, resolution 76ns, wraps every 165191050201ns
	[    0.000078] clocksource: timer1: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 147020034397 ns
	[    0.000180] OMAP clocksource: timer1 at 13000000 Hz
	[    0.001647] Console: colour dummy device 80x30
	[    0.001746] Lock dependency validator: Copyright (c) 2006 Red Hat, Inc., Ingo Molnar
	[    0.001764] ... MAX_LOCKDEP_SUBCLASSES:  8
	[    0.001778] ... MAX_LOCK_DEPTH:          48
	[    0.001793] ... MAX_LOCKDEP_KEYS:        8191
	[    0.001807] ... CLASSHASH_SIZE:          4096
	[    0.001821] ... MAX_LOCKDEP_ENTRIES:     32768
	[    0.001835] ... MAX_LOCKDEP_CHAINS:      65536
	[    0.001849] ... CHAINHASH_SIZE:          32768
	[    0.001863]  memory used by lock dependency info: 5167 kB
	[    0.001879]  per task-struct memory footprint: 1536 bytes
	[    0.001922] Calibrating delay loop... 594.73 BogoMIPS (lpj=2973696)
	[    0.095679] pid_max: default: 32768 minimum: 301
	[    0.096292] Security Framework initialized
	[    0.096494] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes)
	[    0.096519] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes)
	[    0.101670] Initializing cgroup subsys io
	[    0.101848] Initializing cgroup subsys memory
	[    0.101974] Initializing cgroup subsys devices
	[    0.102118] Initializing cgroup subsys freezer
	[    0.102333] Initializing cgroup subsys perf_event
	[    0.102449] CPU: Testing write buffer coherency: ok
	[    0.105299] CPU0: thread -1, cpu 0, socket -1, mpidr 0
	[    0.105505] Setting up static identity map for 0x80008280 - 0x800082f0
	[    0.112149] Brought up 1 CPUs
	[    0.112188] SMP: Total of 1 processors activated (594.73 BogoMIPS).
	[    0.112206] CPU: All CPU(s) started in SVC mode.
	[    0.119225] devtmpfs: initialized
	[    0.238916] VFP support v0.3: implementor 41 architecture 3 part 30 variant c rev 1
	[    0.315086] omap_hwmod: mcbsp2_sidetone using broken dt data from mcbsp
	[    0.317384] omap_hwmod: mcbsp3_sidetone using broken dt data from mcbsp
	[    0.434201] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
	[    0.437923] pinctrl core: initialized pinctrl subsystem
	[    0.446943] NET: Registered protocol family 16
	[    0.457283] DMA: preallocated 256 KiB pool for atomic coherent allocations
	[    0.460963] cpuidle: using governor menu
	[    0.462020] Reprogramming SDRC clock to 332000000 Hz
	[    0.471074] platform 480c5000.aes: Cannot lookup hwmod 'aes'
	[    0.481900] OMAP GPIO hardware version 2.5
	[    0.502921] irq: no irq domain found for /ocp/l4@48000000/scm@2000/pinmux@30 !
	[    0.503981] irq: no irq domain found for /ocp/l4@48000000/scm@2000/pinmux@30 !
	[    0.512293] platform 480c3000.sham: Cannot lookup hwmod 'sham'
	[    0.513271] platform 480cb000.smartreflex: Cannot lookup hwmod 'smartreflex_core'
	[    0.526560] omap-gpmc 6e000000.gpmc: GPMC revision 5.0
	[    0.526894] gpmc_mem_init: disabling cs 0 mapped at 0x0-0x1000000
	[    0.529007] platform 480ab000.usb_otg_hs: Cannot lookup hwmod 'usb_otg_hs'
	[    0.537515] No ATAGs?
	[    0.537567] hw-breakpoint: debug architecture 0x4 unsupported.
	[    0.539573] omap4_sram_init:Unable to allocate sram needed to handle errata I688
	[    0.539612] omap4_sram_init:Unable to get sram pool needed to handle errata I688
	[    0.541575] OMAP DMA hardware revision 4.0
	[    0.602689] omap-dma-engine 48056000.dma-controller: OMAP DMA engine driver
	[    0.614195] SCSI subsystem initialized
	[    0.634559] omap_i2c 48070000.i2c: bus 0 rev3.3 at 400 kHz
	[    0.637130] omap_i2c 48072000.i2c: bus 1 rev3.3 at 100 kHz
	[    0.637603] omap_i2c 48060000.i2c: could not find pctldev for node /ocp/l4@48000000/scm@2000/pinmux@30/pinmux_i2c3_pins, deferring probe
	[    0.638203] pps_core: LinuxPPS API ver. 1 registered
	[    0.638224] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
	[    0.638331] PTP clock support registered
	[    0.645326] clocksource: Switched to clocksource timer1
	[    0.901242] NET: Registered protocol family 2
	[    0.904528] TCP established hash table entries: 2048 (order: 1, 8192 bytes)
	[    0.904634] TCP bind hash table entries: 2048 (order: 4, 73728 bytes)
	[    0.905837] TCP: Hash tables configured (established 2048 bind 2048)
	[    0.906267] UDP hash table entries: 256 (order: 2, 20480 bytes)
	[    0.906557] UDP-Lite hash table entries: 256 (order: 2, 20480 bytes)
	[    0.908007] NET: Registered protocol family 1
	[    0.910837] RPC: Registered named UNIX socket transport module.
	[    0.910875] RPC: Registered udp transport module.
	[    0.910896] RPC: Registered tcp transport module.
	[    0.910915] RPC: Registered tcp NFSv4.1 backchannel transport module.
	[    0.918764] hw perfevents: enabled with armv7_cortex_a8 PMU driver, 5 counters available
	[    0.928242] futex hash table entries: 256 (order: 2, 16384 bytes)
	[    0.928628] audit: initializing netlink subsys (disabled)
	[    0.929002] audit: type=2000 audit(0.920:1): initialized
	[    0.938151] VFS: Disk quotas dquot_6.6.0
	[    0.938413] VFS: Dquot-cache hash table entries: 1024 (order 0, 4096 bytes)
	[    0.942340] NFS: Registering the id_resolver key type
	[    0.943000] Key type id_resolver registered
	[    0.943027] Key type id_legacy registered
	[    0.943334] jffs2: version 2.2. (NAND) (SUMMARY)  © 2001-2006 Red Hat, Inc.
	[    0.952908] io scheduler noop registered
	[    0.952966] io scheduler deadline registered
	[    0.953055] io scheduler cfq registered (default)
	[    0.956858] pinctrl-single 48002030.pinmux: 284 pins at pa fa002030 size 568
	[    0.957729] pinctrl-single 48002a00.pinmux: 46 pins at pa fa002a00 size 92
	[    0.958834] pinctrl-single 480025d8.pinmux: 18 pins at pa fa0025d8 size 36
	[    0.964035] 48050000.dss supply vdda_video not found, using dummy regulator
	[    0.965283] OMAP DSS rev 2.0
	[    0.965906] omapdss_dss 48050000.dss: bound 48050400.dispc (ops dispc_component_ops)
	[    0.992202] Console: switching to colour frame buffer device 60x34
	[    1.001832] omapfb omapfb: using display 'lcd' mode 480x272
	[    1.002961] ------------[ cut here ]------------
	[    1.003017] WARNING: CPU: 0 PID: 1 at drivers/regulator/pbias-regulator.c:181 pbias_regulator_probe+0x238/0x28c()
	[    1.003035] pbias-regulator 2b0.pbias_regulator: using legacy dt data for pbias offset
	[    1.003052] Modules linked in:
	[    1.003089] CPU: 0 PID: 1 Comm: swapper/0 Not tainted 4.4.0-00005-g9fc1f1e #68
	[    1.003107] Hardware name: Generic AM3517 (Flattened Device Tree)
	[    1.003153] [<c0017b9c>] (unwind_backtrace) from [<c0013eb4>] (show_stack+0x10/0x14)
	[    1.003190] [<c0013eb4>] (show_stack) from [<c0357774>] (dump_stack+0x80/0x98)
	[    1.003234] [<c0357774>] (dump_stack) from [<c003ec30>] (warn_slowpath_common+0x78/0xb4)
	[    1.003264] [<c003ec30>] (warn_slowpath_common) from [<c003ec9c>] (warn_slowpath_fmt+0x30/0x40)
	[    1.003296] [<c003ec9c>] (warn_slowpath_fmt) from [<c03d865c>] (pbias_regulator_probe+0x238/0x28c)
	[    1.003329] [<c03d865c>] (pbias_regulator_probe) from [<c04143f8>] (platform_drv_probe+0x50/0xac)
	[    1.003369] [<c04143f8>] (platform_drv_probe) from [<c0412a14>] (driver_probe_device+0x1f0/0x2f4)
	[    1.003399] [<c0412a14>] (driver_probe_device) from [<c0412bac>] (__driver_attach+0x94/0x98)
	[    1.003428] [<c0412bac>] (__driver_attach) from [<c0410e68>] (bus_for_each_dev+0x6c/0xa0)
	[    1.003456] [<c0410e68>] (bus_for_each_dev) from [<c0411fcc>] (bus_add_driver+0x18c/0x214)
	[    1.003482] [<c0411fcc>] (bus_add_driver) from [<c041343c>] (driver_register+0x78/0xf8)
	[    1.003510] [<c041343c>] (driver_register) from [<c00097ec>] (do_one_initcall+0x80/0x1e0)
	[    1.003539] [<c00097ec>] (do_one_initcall) from [<c0907ec8>] (kernel_init_freeable+0x200/0x2cc)
	[    1.003570] [<c0907ec8>] (kernel_init_freeable) from [<c0689c00>] (kernel_init+0x8/0xe8)
	[    1.003602] [<c0689c00>] (kernel_init) from [<c000f750>] (ret_from_fork+0x14/0x24)
	[    1.003685] ---[ end trace 77a7b67afbf8fb88 ]---
	[    1.008626] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
	[    1.019252] omap_uart 4806a000.serial: no wakeirq for uart0
	[    1.020263] 4806a000.serial: ttyO0 at MMIO 0x4806a000 (irq = 88, base_baud = 3000000) is a OMAP UART0
	[    2.059368] console [ttyO0] enabled
	[    2.067716] irq: no irq domain found for /ocp/l4@48000000/scm@2000/pinmux@30 !
	[    2.075520] omap_uart 4806c000.serial: no wakeirq for uart1
	[    2.081876] 4806c000.serial: ttyO1 at MMIO 0x4806c000 (irq = 89, base_baud = 3000000) is a OMAP UART1
	[    2.093811] irq: no irq domain found for /ocp/l4@48000000/scm@2000/pinmux@30 !
	[    2.101559] omap_uart 49020000.serial: no wakeirq for uart2
	[    2.107948] 49020000.serial: ttyO2 at MMIO 0x49020000 (irq = 90, base_baud = 3000000) is a OMAP UART2
	[    2.185786] brd: module loaded
	[    2.228936] loop: module loaded
	[    2.237364] mtdoops: mtd device (mtddev=name/number) must be supplied
	[    2.246427] nand: device found, Manufacturer ID: 0x2c, Chip ID: 0xbc
	[    2.253090] nand: Micron MT29F4G16ABBDAH4
	[    2.257381] nand: 512 MiB, SLC, erase size: 128 KiB, page size: 2048, OOB size: 64
	[    2.265382] nand: WARNING: omap2-nand.0: the ECC used on your system is too weak compared to the one required by the NAND chip
	[    2.277420] 10 cmdlinepart partitions found on MTD device omap2-nand.0
	[    2.284262] Creating 10 MTD partitions on "omap2-nand.0":
	[    2.289998] 0x000000000000-0x000000080000 : "MLO"
	[    2.305935] 0x000000080000-0x000000180000 : "u-boot"
	[    2.318533] 0x000000180000-0x0000001c0000 : "env1"
	[    2.330186] 0x0000001c0000-0x000000200000 : "env2"
	[    2.341501] 0x000000200000-0x000000300000 : "u-boot2"
	[    2.353949] 0x000000300000-0x000000340000 : "bootparms"
	[    2.365978] 0x000000340000-0x000000400000 : "splash"
	[    2.378020] 0x000000400000-0x000000a00000 : "kernel"
	[    2.394737] 0x000000a00000-0x00000d200000 : "data"
	[    2.581195] 0x00000d200000-0x000020000000 : "rootfs"
	[    2.864517] libphy: Fixed MDIO Bus: probed
	[    2.869505] CAN device driver interface
	[    2.880791] mousedev: PS/2 mouse device common for all mice
	[    2.887084] i2c /dev entries driver
	[    2.896109] ledtrig-cpu: registered to indicate activity on CPUs
	[    2.904476] oprofile: using arm/armv7
	[    2.909738] Initializing XFRM netlink socket
	[    2.914880] NET: Registered protocol family 10
	[    2.924364] sit: IPv6 over IPv4 tunneling driver
	[    2.933331] NET: Registered protocol family 17
	[    2.938290] NET: Registered protocol family 15
	[    2.942969] can: controller area network core (rev 20120528 abi 9)
	[    2.949781] NET: Registered protocol family 29
	[    2.954470] can: raw protocol (rev 20120528)
	[    2.959206] can: broadcast manager protocol (rev 20120528 t)
	[    2.965273] can: netlink gateway (rev 20130117) max_hops=1
	[    2.971839] Key type dns_resolver registered
	[    2.976807] omap2_set_init_voltage: unable to find boot up OPP for vdd_mpu_iva
	[    2.984383] omap2_set_init_voltage: unable to set vdd_mpu_iva
	[    2.990520] omap2_set_init_voltage: unable to find boot up OPP for vdd_core
	[    2.997866] omap2_set_init_voltage: unable to set vdd_core
	[    3.005681] PM: no software I/O chain control; some wakeups may be lost
	[    3.012693] pm: Failed to request pm_wkup irq
	[    3.017440] ThumbEE CPU extension supported.
	[    3.021980] Registering SWP/SWPB emulation handler
	[    3.027086] SmartReflex Class3 initialized
	[    3.053562] rtc-ds1307 2-0068: rtc core: registered ds1307 as rtc0
	[    3.060334] rtc-ds1307 2-0068: 56 bytes nvram
	[    3.065358] omap_i2c 48060000.i2c: bus 2 rev3.3 at 400 kHz
	[    3.073476] ubi0: attaching mtd9
	[    3.756771] ubi0: scanning is finished
	[    3.779946] ubi0: attached mtd9 (name "rootfs", size 302 MiB)
	[    3.786141] ubi0: PEB size: 131072 bytes (128 KiB), LEB size: 129024 bytes
	[    3.793346] ubi0: min./max. I/O unit sizes: 2048/2048, sub-page size 512
	[    3.800409] ubi0: VID header offset: 512 (aligned 512), data offset: 2048
	[    3.807564] ubi0: good PEBs: 2416, bad PEBs: 0, corrupted PEBs: 0
	[    3.813943] ubi0: user volume: 1, internal volumes: 1, max. volumes count: 128
	[    3.821552] ubi0: max/mean erase counter: 2/0, WL threshold: 4096, image sequence number: 352787811
	[    3.831066] ubi0: available PEBs: 0, total reserved PEBs: 2416, PEBs reserved for bad PEB handling: 80
	[    3.847508] input: gpio_keys as /devices/platform/gpio_keys/input/input0
	[    3.856710] ubi0: background thread "ubi_bgt0d" started, PID 75
	[    3.863663] rtc-ds1307 2-0068: setting system clock to 2016-09-21 07:33:24 UTC (1474443204)
	[    3.872531] sr_init: No PMIC hook to init smartreflex
	[    3.879038] sr_init: platform driver register failed for SR
	[    3.967680] vmmc: disabling
	[    4.001597] UBIFS (ubi0:0): recovery needed
	[    4.374394] UBIFS (ubi0:0): recovery deferred
	[    4.380081] UBIFS (ubi0:0): UBIFS: mounted UBI device 0, volume 0, name "rootfs", R/O mode
	[    4.388828] UBIFS (ubi0:0): LEB size: 129024 bytes (126 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
	[    4.399262] UBIFS (ubi0:0): FS size: 299464704 bytes (285 MiB, 2321 LEBs), journal size 9033728 bytes (8 MiB, 71 LEBs)
	[    4.410504] UBIFS (ubi0:0): reserved for root: 0 bytes (0 KiB)
	[    4.416671] UBIFS (ubi0:0): media format: w4/r0 (latest is w4/r0), UUID A01AF3BC-ADBC-4B8C-9803-ADCE1909005E, small LPT model
	[    4.430104] VFS: Mounted root (ubifs filesystem) readonly on device 0:15.
	[    4.439746] devtmpfs: mounted
	[    4.444366] Freeing unused kernel memory: 444K (c0907000 - c0976000)
