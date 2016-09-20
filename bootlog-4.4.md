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
		 ###########################################################
		 231.4 KiB/s
	done
	Bytes transferred = 3626392 (375598 hex)
	Using DaVinci-EMAC device
	TFTP from server 10.0.0.106; our IP address is 10.0.0.250
	Filename 'ccgx/am3517-ccgx.dtb'.
	Load address: 0x81000000
	Loading: ###########
		 169.9 KiB/s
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
	[    0.000000] Linux version 4.4.0-00005-g9fc1f1e (jeroen@blue) (gcc version 5.4.0 20160609 (Ubuntu/Linaro 5.4.0-6ubuntu1~16.04.1) ) #62 SMP Tue Sep 20 20:09:45 CEST 2016
	[    0.000000] CPU: ARMv7 Processor [411fc087] revision 7 (ARMv7), cr=10c5387d
	[    0.000000] CPU: PIPT / VIPT nonaliasing data cache, VIPT nonaliasing instruction cache
	[    0.000000] Machine model: VictronEnergy CCGX (with TAM3517 SOM)
	[    0.000000] cma: Reserved 16 MiB at 0x8e800000
	[    0.000000] Memory policy: Data cache writeback
	[    0.000000] CPU: All CPU(s) started in SVC mode.
	[    0.000000] AM3517 ES1.1 (l2cache sgx neon )
	[    0.000000] PERCPU: Embedded 14 pages/cpu @cfb3f000 s24936 r8192 d24216 u57344
	[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 64448
	[    0.000000] Kernel command line: console=ttyO0,115200n8 root=ubi0:rootfs rootfstype=ubifs ubi.mtd=9 omapdss.def_disp=lcd omapfb.vram=0:2M vram=2M mtdparts=omap2-nand.0:512k(MLO),1m(u-boot),256k(env1),256k(env2),1m(u-boot2),256k(bootparms),768k(splash),6m(kernel),200m(data),-(rootfs)
	[    0.000000] PID hash table entries: 1024 (order: 0, 4096 bytes)
	[    0.000000] Dentry cache hash table entries: 32768 (order: 5, 131072 bytes)
	[    0.000000] Inode-cache hash table entries: 16384 (order: 4, 65536 bytes)
	[    0.000000] Memory: 222260K/260096K available (6652K kernel code, 746K rwdata, 2240K rodata, 440K init, 8263K bss, 21452K reserved, 16384K cma-reserved, 0K highmem)
	[    0.000000] Virtual kernel memory layout:
	[    0.000000]     vector  : 0xffff0000 - 0xffff1000   (   4 kB)
	[    0.000000]     fixmap  : 0xffc00000 - 0xfff00000   (3072 kB)
	[    0.000000]     vmalloc : 0xd0800000 - 0xff800000   ( 752 MB)
	[    0.000000]     lowmem  : 0xc0000000 - 0xd0000000   ( 256 MB)
	[    0.000000]     pkmap   : 0xbfe00000 - 0xc0000000   (   2 MB)
	[    0.000000]     modules : 0xbf000000 - 0xbfe00000   (  14 MB)
	[    0.000000]       .text : 0xc0008000 - 0xc08b7430   (8894 kB)
	[    0.000000]       .init : 0xc08b8000 - 0xc0926000   ( 440 kB)
	[    0.000000]       .data : 0xc0926000 - 0xc09e09d8   ( 747 kB)
	[    0.000000]        .bss : 0xc09e3000 - 0xc11f4c10   (8264 kB)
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
	[    0.000077] clocksource: timer1: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 147020034397 ns
	[    0.000180] OMAP clocksource: timer1 at 13000000 Hz
	[    0.001643] Console: colour dummy device 80x30
	[    0.001741] Lock dependency validator: Copyright (c) 2006 Red Hat, Inc., Ingo Molnar
	[    0.001759] ... MAX_LOCKDEP_SUBCLASSES:  8
	[    0.001774] ... MAX_LOCK_DEPTH:          48
	[    0.001788] ... MAX_LOCKDEP_KEYS:        8191
	[    0.001803] ... CLASSHASH_SIZE:          4096
	[    0.001818] ... MAX_LOCKDEP_ENTRIES:     32768
	[    0.001832] ... MAX_LOCKDEP_CHAINS:      65536
	[    0.001847] ... CHAINHASH_SIZE:          32768
	[    0.001862]  memory used by lock dependency info: 5167 kB
	[    0.001877]  per task-struct memory footprint: 1536 bytes
	[    0.001921] Calibrating delay loop... 597.60 BogoMIPS (lpj=2988032)
	[    0.095881] pid_max: default: 32768 minimum: 301
	[    0.096505] Security Framework initialized
	[    0.096724] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes)
	[    0.096750] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes)
	[    0.102034] Initializing cgroup subsys io
	[    0.102205] Initializing cgroup subsys memory
	[    0.102335] Initializing cgroup subsys devices
	[    0.102477] Initializing cgroup subsys freezer
	[    0.102692] Initializing cgroup subsys perf_event
	[    0.102811] CPU: Testing write buffer coherency: ok
	[    0.105704] CPU0: thread -1, cpu 0, socket -1, mpidr 0
	[    0.106084] Setting up static identity map for 0x80008280 - 0x800082f0
	[    0.112593] Brought up 1 CPUs
	[    0.112630] SMP: Total of 1 processors activated (597.60 BogoMIPS).
	[    0.112649] CPU: All CPU(s) started in SVC mode.
	[    0.119698] devtmpfs: initialized
	[    0.236397] VFP support v0.3: implementor 41 architecture 3 part 30 variant c rev 1
	[    0.313262] omap_hwmod: mcbsp2_sidetone using broken dt data from mcbsp
	[    0.315458] omap_hwmod: mcbsp3_sidetone using broken dt data from mcbsp
	[    0.430511] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
	[    0.434123] pinctrl core: initialized pinctrl subsystem
	[    0.443172] NET: Registered protocol family 16
	[    0.453284] DMA: preallocated 256 KiB pool for atomic coherent allocations
	[    0.457037] cpuidle: using governor ladder
	[    0.457093] cpuidle: using governor menu
	[    0.458002] Reprogramming SDRC clock to 332000000 Hz
	[    0.467092] platform 480c5000.aes: Cannot lookup hwmod 'aes'
	[    0.477810] OMAP GPIO hardware version 2.5
	[    0.498630] irq: no irq domain found for /ocp/l4@48000000/scm@2000/pinmux@30 !
	[    0.499697] irq: no irq domain found for /ocp/l4@48000000/scm@2000/pinmux@30 !
	[    0.507969] platform 480c3000.sham: Cannot lookup hwmod 'sham'
	[    0.508942] platform 480cb000.smartreflex: Cannot lookup hwmod 'smartreflex_core'
	[    0.522138] omap-gpmc 6e000000.gpmc: GPMC revision 5.0
	[    0.522472] gpmc_mem_init: disabling cs 0 mapped at 0x0-0x1000000
	[    0.524571] platform 480ab000.usb_otg_hs: Cannot lookup hwmod 'usb_otg_hs'
	[    0.533071] No ATAGs?
	[    0.533123] hw-breakpoint: debug architecture 0x4 unsupported.
	[    0.535111] omap4_sram_init:Unable to allocate sram needed to handle errata I688
	[    0.535152] omap4_sram_init:Unable to get sram pool needed to handle errata I688
	[    0.537312] OMAP DMA hardware revision 4.0
	[    0.597228] omap-dma-engine 48056000.dma-controller: OMAP DMA engine driver
	[    0.606123] SCSI subsystem initialized
	[    0.626935] omap_i2c 48070000.i2c: bus 0 rev3.3 at 400 kHz
	[    0.629302] omap_i2c 48072000.i2c: bus 1 rev3.3 at 100 kHz
	[    0.629778] omap_i2c 48060000.i2c: could not find pctldev for node /ocp/l4@48000000/scm@2000/pinmux@30/pinmux_i2c3_pins, deferring probe
	[    0.630380] pps_core: LinuxPPS API ver. 1 registered
	[    0.630403] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
	[    0.630508] PTP clock support registered
	[    0.637744] clocksource: Switched to clocksource timer1
	[    0.886240] NET: Registered protocol family 2
	[    0.890000] TCP established hash table entries: 2048 (order: 1, 8192 bytes)
	[    0.890107] TCP bind hash table entries: 2048 (order: 4, 73728 bytes)
	[    0.891111] TCP: Hash tables configured (established 2048 bind 2048)
	[    0.891460] UDP hash table entries: 256 (order: 2, 20480 bytes)
	[    0.891751] UDP-Lite hash table entries: 256 (order: 2, 20480 bytes)
	[    0.893184] NET: Registered protocol family 1
	[    0.896050] RPC: Registered named UNIX socket transport module.
	[    0.896088] RPC: Registered udp transport module.
	[    0.896108] RPC: Registered tcp transport module.
	[    0.896127] RPC: Registered tcp NFSv4.1 backchannel transport module.
	[    0.903889] hw perfevents: enabled with armv7_cortex_a8 PMU driver, 5 counters available
	[    0.913326] futex hash table entries: 256 (order: 2, 16384 bytes)
	[    0.913737] audit: initializing netlink subsys (disabled)
	[    0.914140] audit: type=2000 audit(0.910:1): initialized
	[    0.922963] VFS: Disk quotas dquot_6.6.0
	[    0.923408] VFS: Dquot-cache hash table entries: 1024 (order 0, 4096 bytes)
	[    0.927796] NFS: Registering the id_resolver key type
	[    0.928496] Key type id_resolver registered
	[    0.928527] Key type id_legacy registered
	[    0.928845] jffs2: version 2.2. (NAND) (SUMMARY)  © 2001-2006 Red Hat, Inc.
	[    0.938908] io scheduler noop registered
	[    0.938971] io scheduler deadline registered
	[    0.939068] io scheduler cfq registered (default)
	[    0.942611] pinctrl-single 48002030.pinmux: 284 pins at pa fa002030 size 568
	[    0.943438] pinctrl-single 48002a00.pinmux: 46 pins at pa fa002a00 size 92
	[    0.944512] pinctrl-single 480025d8.pinmux: 18 pins at pa fa0025d8 size 36
	[    0.946786] ------------[ cut here ]------------
	[    0.946832] WARNING: CPU: 0 PID: 1 at drivers/regulator/pbias-regulator.c:181 pbias_regulator_probe+0x238/0x28c()
	[    0.946851] pbias-regulator 2b0.pbias_regulator: using legacy dt data for pbias offset
	[    0.946868] Modules linked in:
	[    0.946905] CPU: 0 PID: 1 Comm: swapper/0 Not tainted 4.4.0-00005-g9fc1f1e #62
	[    0.946922] Hardware name: Generic AM3517 (Flattened Device Tree)
	[    0.946967] [<c0017b1c>] (unwind_backtrace) from [<c0013e50>] (show_stack+0x10/0x14)
	[    0.946999] [<c0013e50>] (show_stack) from [<c034f8d4>] (dump_stack+0x80/0x98)
	[    0.947038] [<c034f8d4>] (dump_stack) from [<c003cd9c>] (warn_slowpath_common+0x78/0xb4)
	[    0.947070] [<c003cd9c>] (warn_slowpath_common) from [<c003ce08>] (warn_slowpath_fmt+0x30/0x40)
	[    0.947099] [<c003ce08>] (warn_slowpath_fmt) from [<c03b388c>] (pbias_regulator_probe+0x238/0x28c)
	[    0.947137] [<c03b388c>] (pbias_regulator_probe) from [<c03eb7f8>] (platform_drv_probe+0x50/0xac)
	[    0.947166] [<c03eb7f8>] (platform_drv_probe) from [<c03e9e14>] (driver_probe_device+0x1f0/0x2f4)
	[    0.947193] [<c03e9e14>] (driver_probe_device) from [<c03e9fac>] (__driver_attach+0x94/0x98)
	[    0.947220] [<c03e9fac>] (__driver_attach) from [<c03e8268>] (bus_for_each_dev+0x6c/0xa0)
	[    0.947246] [<c03e8268>] (bus_for_each_dev) from [<c03e93cc>] (bus_add_driver+0x18c/0x214)
	[    0.947273] [<c03e93cc>] (bus_add_driver) from [<c03ea83c>] (driver_register+0x78/0xf8)
	[    0.947301] [<c03ea83c>] (driver_register) from [<c00097ec>] (do_one_initcall+0x80/0x1e0)
	[    0.947334] [<c00097ec>] (do_one_initcall) from [<c08b8ec8>] (kernel_init_freeable+0x200/0x2cc)
	[    0.947374] [<c08b8ec8>] (kernel_init_freeable) from [<c0651140>] (kernel_init+0x8/0xe8)
	[    0.947659] [<c0651140>] (kernel_init) from [<c000f750>] (ret_from_fork+0x14/0x24)
	[    0.947745] ---[ end trace ca97f52b78beaa19 ]---
	[    0.951955] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
	[    0.962999] omap_uart 4806a000.serial: no wakeirq for uart0
	[    0.963951] 4806a000.serial: ttyO0 at MMIO 0x4806a000 (irq = 88, base_baud = 3000000) is a OMAP UART0
	[    1.974749] console [ttyO0] enabled
	[    1.982355] irq: no irq domain found for /ocp/l4@48000000/scm@2000/pinmux@30 !
	[    1.990245] omap_uart 4806c000.serial: no wakeirq for uart1
	[    1.996589] 4806c000.serial: ttyO1 at MMIO 0x4806c000 (irq = 89, base_baud = 3000000) is a OMAP UART1
	[    2.008828] irq: no irq domain found for /ocp/l4@48000000/scm@2000/pinmux@30 !
	[    2.016459] omap_uart 49020000.serial: no wakeirq for uart2
	[    2.022924] 49020000.serial: ttyO2 at MMIO 0x49020000 (irq = 90, base_baud = 3000000) is a OMAP UART2
	[    2.101555] brd: module loaded
	[    2.144470] loop: module loaded
	[    2.152576] mtdoops: mtd device (mtddev=name/number) must be supplied
	[    2.161612] nand: device found, Manufacturer ID: 0x2c, Chip ID: 0xbc
	[    2.168383] nand: Micron MT29F4G16ABBDAH4
	[    2.172589] nand: 512 MiB, SLC, erase size: 128 KiB, page size: 2048, OOB size: 64
	[    2.180579] nand: WARNING: omap2-nand.0: the ECC used on your system is too weak compared to the one required by the NAND chip
	[    2.192592] 10 cmdlinepart partitions found on MTD device omap2-nand.0
	[    2.199474] Creating 10 MTD partitions on "omap2-nand.0":
	[    2.205139] 0x000000000000-0x000000080000 : "MLO"
	[    2.220888] 0x000000080000-0x000000180000 : "u-boot"
	[    2.233444] 0x000000180000-0x0000001c0000 : "env1"
	[    2.245113] 0x0000001c0000-0x000000200000 : "env2"
	[    2.256544] 0x000000200000-0x000000300000 : "u-boot2"
	[    2.268984] 0x000000300000-0x000000340000 : "bootparms"
	[    2.280692] 0x000000340000-0x000000400000 : "splash"
	[    2.292634] 0x000000400000-0x000000a00000 : "kernel"
	[    2.309301] 0x000000a00000-0x00000d200000 : "data"
	[    2.496077] 0x00000d200000-0x000020000000 : "rootfs"
	[    2.786686] mousedev: PS/2 mouse device common for all mice
	[    2.792764] i2c /dev entries driver
	[    2.801656] ledtrig-cpu: registered to indicate activity on CPUs
	[    2.810265] oprofile: using arm/armv7
	[    2.815413] Initializing XFRM netlink socket
	[    2.820775] NET: Registered protocol family 10
	[    2.830327] sit: IPv6 over IPv4 tunneling driver
	[    2.839309] NET: Registered protocol family 17
	[    2.844105] NET: Registered protocol family 15
	[    2.849552] Key type dns_resolver registered
	[    2.854482] omap2_set_init_voltage: unable to find boot up OPP for vdd_mpu_iva
	[    2.862150] omap2_set_init_voltage: unable to set vdd_mpu_iva
	[    2.868266] omap2_set_init_voltage: unable to find boot up OPP for vdd_core
	[    2.875554] omap2_set_init_voltage: unable to set vdd_core
	[    2.883171] PM: no software I/O chain control; some wakeups may be lost
	[    2.890288] pm: Failed to request pm_wkup irq
	[    2.894947] ThumbEE CPU extension supported.
	[    2.899548] Registering SWP/SWPB emulation handler
	[    2.904589] SmartReflex Class3 initialized
	[    2.924976] omap_i2c 48060000.i2c: bus 2 rev3.3 at 400 kHz
	[    2.933500] ubi0: attaching mtd9
	[    3.616772] ubi0: scanning is finished
	[    3.639113] ubi0: attached mtd9 (name "rootfs", size 302 MiB)
	[    3.645159] ubi0: PEB size: 131072 bytes (128 KiB), LEB size: 129024 bytes
	[    3.652457] ubi0: min./max. I/O unit sizes: 2048/2048, sub-page size 512
	[    3.659525] ubi0: VID header offset: 512 (aligned 512), data offset: 2048
	[    3.666624] ubi0: good PEBs: 2416, bad PEBs: 0, corrupted PEBs: 0
	[    3.673041] ubi0: user volume: 1, internal volumes: 1, max. volumes count: 128
	[    3.680649] ubi0: max/mean erase counter: 2/0, WL threshold: 4096, image sequence number: 352787811
	[    3.690149] ubi0: available PEBs: 0, total reserved PEBs: 2416, PEBs reserved for bad PEB handling: 80
	[    3.701251] hctosys: unable to open rtc device (rtc0)
	[    3.706566] sr_init: No PMIC hook to init smartreflex
	[    3.712966] sr_init: platform driver register failed for SR
	[    3.799810] vmmc: disabling
	[    3.805398] ubi0: background thread "ubi_bgt0d" started, PID 75
	[    3.865420] UBIFS (ubi0:0): UBIFS: mounted UBI device 0, volume 0, name "rootfs", R/O mode
	[    3.874222] UBIFS (ubi0:0): LEB size: 129024 bytes (126 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
	[    3.884645] UBIFS (ubi0:0): FS size: 299464704 bytes (285 MiB, 2321 LEBs), journal size 9033728 bytes (8 MiB, 71 LEBs)
	[    3.895871] UBIFS (ubi0:0): reserved for root: 0 bytes (0 KiB)
	[    3.902027] UBIFS (ubi0:0): media format: w4/r0 (latest is w4/r0), UUID A01AF3BC-ADBC-4B8C-9803-ADCE1909005E, small LPT model
	[    3.915795] VFS: Mounted root (ubifs filesystem) readonly on device 0:15.
	[    3.925339] devtmpfs: mounted
	[    3.930045] Freeing unused kernel memory: 440K (c08b8000 - c0926000)
