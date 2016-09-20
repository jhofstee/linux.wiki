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
		 ############################################
		 226.6 KiB/s
	done
	Bytes transferred = 3550704 (362df0 hex)
	Using DaVinci-EMAC device
	TFTP from server 10.0.0.106; our IP address is 10.0.0.250
	Filename 'ccgx/am3517-ccgx.dtb'.
	Load address: 0x81000000
	Loading: ###########
		 210 KiB/s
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
	[    0.000000] Linux version 4.1.0-rc5-next-20150529-07562-g1454bc2 (jeroen@blue) (gcc version 4.7.2 (GCC) ) #61 SMP Mon Sep 19 21:06:25 CEST 2016
	[    0.000000] CPU: ARMv7 Processor [411fc087] revision 7 (ARMv7), cr=10c5387d
	[    0.000000] CPU: PIPT / VIPT nonaliasing data cache, VIPT nonaliasing instruction cache
	[    0.000000] Machine model: VictronEnergy CCGX (with TAM3517 SOM)
	[    0.000000] cma: Reserved 16 MiB at 0x8e800000
	[    0.000000] Memory policy: Data cache writeback
	[    0.000000] CPU: All CPU(s) started in SVC mode.
	[    0.000000] AM3517 ES1.1 (l2cache sgx neon )
	[    0.000000] PERCPU: Embedded 13 pages/cpu @cfc40000 s22848 r8192 d22208 u53248
	[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 64704
	[    0.000000] Kernel command line: console=ttyO0,115200n8 root=ubi0:rootfs rootfstype=ubifs ubi.mtd=9 omapdss.def_disp=lcd omapfb.vram=0:2M vram=2M mtdparts=omap2-nand.0:512k(MLO),1m(u-boot),256k(env1),256k(env2),1m(u-boot2),256k(bootparms),768k(splash),6m(kernel),200m(data),-(rootfs)
	[    0.000000] PID hash table entries: 1024 (order: 0, 4096 bytes)
	[    0.000000] Dentry cache hash table entries: 32768 (order: 5, 131072 bytes)
	[    0.000000] Inode-cache hash table entries: 16384 (order: 4, 65536 bytes)
	[    0.000000] Memory: 223480K/261120K available (6474K kernel code, 737K rwdata, 2260K rodata, 440K init, 8237K bss, 21256K reserved, 16384K cma-reserved, 0K highmem)
	[    0.000000] Virtual kernel memory layout:
	[    0.000000]     vector  : 0xffff0000 - 0xffff1000   (   4 kB)
	[    0.000000]     fixmap  : 0xffc00000 - 0xfff00000   (3072 kB)
	[    0.000000]     vmalloc : 0xd0800000 - 0xff000000   ( 744 MB)
	[    0.000000]     lowmem  : 0xc0000000 - 0xd0000000   ( 256 MB)
	[    0.000000]     pkmap   : 0xbfe00000 - 0xc0000000   (   2 MB)
	[    0.000000]     modules : 0xbf000000 - 0xbfe00000   (  14 MB)
	[    0.000000]       .text : 0xc0008000 - 0xc088fda8   (8736 kB)
	[    0.000000]       .init : 0xc0890000 - 0xc08fe000   ( 440 kB)
	[    0.000000]       .data : 0xc08fe000 - 0xc09b6720   ( 738 kB)
	[    0.000000]        .bss : 0xc09b9000 - 0xc11c4590   (8238 kB)
	[    0.000000] Running RCU self tests
	[    0.000000] Hierarchical RCU implementation.
	[    0.000000]  RCU lockdep checking is enabled.
	[    0.000000]  Additional per-CPU info printed with stalls.
	[    0.000000]  Build-time adjustment of leaf fanout to 32.
	[    0.000000]  RCU restricting CPUs from NR_CPUS=2 to nr_cpu_ids=1.
	[    0.000000] RCU: Adjusting geometry for rcu_fanout_leaf=32, nr_cpu_ids=1
	[    0.000000] NR_IRQS:16 nr_irqs:16 16
	[    0.000000] IRQ: Found an INTC at 0xfa200000 (revision 4.0) with 96 interrupts
	[    0.000000] Clocking rate (Crystal/Core/MPU): 26.0/332/600 MHz
	[    0.000000] OMAP clockevent source: timer2 at 13000000 Hz
	[    0.000031] sched_clock: 32 bits at 13MHz, resolution 76ns, wraps every 165191050201ns
	[    0.000078] clocksource timer1: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 147020034397 ns
	[    0.000189] OMAP clocksource: timer1 at 13000000 Hz
	[    0.001741] Console: colour dummy device 80x30
	[    0.001839] Lock dependency validator: Copyright (c) 2006 Red Hat, Inc., Ingo Molnar
	[    0.001856] ... MAX_LOCKDEP_SUBCLASSES:  8
	[    0.001871] ... MAX_LOCK_DEPTH:          48
	[    0.001886] ... MAX_LOCKDEP_KEYS:        8191
	[    0.001900] ... CLASSHASH_SIZE:          4096
	[    0.001914] ... MAX_LOCKDEP_ENTRIES:     32768
	[    0.001928] ... MAX_LOCKDEP_CHAINS:      65536
	[    0.001942] ... CHAINHASH_SIZE:          32768
	[    0.001957]  memory used by lock dependency info: 5167 kB
	[    0.001973]  per task-struct memory footprint: 1152 bytes
	[    0.002017] Calibrating delay loop... 594.73 BogoMIPS (lpj=2973696)
	[    0.095698] pid_max: default: 32768 minimum: 301
	[    0.096367] Security Framework initialized
	[    0.096633] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes)
	[    0.096662] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes)
	[    0.101994] Initializing cgroup subsys blkio
	[    0.102070] Initializing cgroup subsys memory
	[    0.102218] Initializing cgroup subsys devices
	[    0.102372] Initializing cgroup subsys freezer
	[    0.102597] Initializing cgroup subsys perf_event
	[    0.102711] CPU: Testing write buffer coherency: ok
	[    0.105145] CPU0: thread -1, cpu 0, socket -1, mpidr 0
	[    0.105367] Setting up static identity map for 0x80008280 - 0x800082f0
	[    0.113356] Brought up 1 CPUs
	[    0.113400] SMP: Total of 1 processors activated (594.73 BogoMIPS).
	[    0.113421] CPU: All CPU(s) started in SVC mode.
	[    0.119809] devtmpfs: initialized
	[    0.238438] VFP support v0.3: implementor 41 architecture 3 part 30 variant c rev 1
	[    0.318428] omap_hwmod: mcbsp2_sidetone using broken dt data from mcbsp
	[    0.320697] omap_hwmod: mcbsp3_sidetone using broken dt data from mcbsp
	[    0.446266] clocksource jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
	[    0.450385] pinctrl core: initialized pinctrl subsystem
	[    0.459263] NET: Registered protocol family 16
	[    0.470094] DMA: preallocated 256 KiB pool for atomic coherent allocations
	[    0.473866] cpuidle: using governor ladder
	[    0.473916] cpuidle: using governor menu
	[    0.474824] Reprogramming SDRC clock to 332000000 Hz
	[    0.483988] platform 480c5000.aes: Cannot lookup hwmod 'aes'
	[    0.493928] OMAP GPIO hardware version 2.5
	[    0.512607] irq: no irq domain found for /ocp/l4@48000000/scm@2000/pinmux@30 !
	[    0.513650] irq: no irq domain found for /ocp/l4@48000000/scm@2000/pinmux@30 !
	[    0.521766] platform 480c3000.sham: Cannot lookup hwmod 'sham'
	[    0.522735] platform 480cb000.smartreflex: Cannot lookup hwmod 'smartreflex_core'
	[    0.536342] omap-gpmc 6e000000.gpmc: GPMC revision 5.0
	[    0.538686] platform 480ab000.usb_otg_hs: Cannot lookup hwmod 'usb_otg_hs'
	[    0.547335] No ATAGs?
	[    0.547384] hw-breakpoint: debug architecture 0x4 unsupported.
	[    0.552010] OMAP DMA hardware revision 4.0
	[    0.613519] omap-dma-engine 48056000.dma-controller: OMAP DMA engine driver
	[    0.621765] SCSI subsystem initialized
	[    0.643015] omap_i2c 48070000.i2c: bus 0 rev3.3 at 400 kHz
	[    0.645558] omap_i2c 48072000.i2c: bus 1 rev3.3 at 100 kHz
	[    0.646186] omap_i2c 48060000.i2c: could not find pctldev for node /ocp/l4@48000000/scm@2000/pinmux@30/pinmux_i2c3_pins, deferring probe
	[    0.653907] Switched to clocksource timer1
	[    0.924116] NET: Registered protocol family 2
	[    0.927428] TCP established hash table entries: 2048 (order: 1, 8192 bytes)
	[    0.927538] TCP bind hash table entries: 2048 (order: 4, 73728 bytes)
	[    0.928678] TCP: Hash tables configured (established 2048 bind 2048)
	[    0.929092] UDP hash table entries: 256 (order: 2, 20480 bytes)
	[    0.929420] UDP-Lite hash table entries: 256 (order: 2, 20480 bytes)
	[    0.931097] NET: Registered protocol family 1
	[    0.934351] RPC: Registered named UNIX socket transport module.
	[    0.934391] RPC: Registered udp transport module.
	[    0.934411] RPC: Registered tcp transport module.
	[    0.934430] RPC: Registered tcp NFSv4.1 backchannel transport module.
	[    0.940988] CPU PMU: Failed to parse /pmu/interrupt-affinity[0]
	[    0.941184] hw perfevents: enabled with armv7_cortex_a8 PMU driver, 5 counters available
	[    0.950909] futex hash table entries: 256 (order: 2, 16384 bytes)
	[    0.951438] audit: initializing netlink subsys (disabled)
	[    0.951849] audit: type=2000 audit(0.940:1): initialized
	[    0.959885] VFS: Disk quotas dquot_6.6.0
	[    0.960136] VFS: Dquot-cache hash table entries: 1024 (order 0, 4096 bytes)
	[    0.964478] NFS: Registering the id_resolver key type
	[    0.965189] Key type id_resolver registered
	[    0.965218] Key type id_legacy registered
	[    0.965574] jffs2: version 2.2. (NAND) (SUMMARY)  © 2001-2006 Red Hat, Inc.
	[    0.974998] io scheduler noop registered
	[    0.975053] io scheduler deadline registered
	[    0.975150] io scheduler cfq registered (default)
	[    0.978827] pinctrl-single 48002030.pinmux: 284 pins at pa fa002030 size 568
	[    0.979681] pinctrl-single 48002a00.pinmux: 46 pins at pa fa002a00 size 92
	[    0.980806] pinctrl-single 480025d8.pinmux: 18 pins at pa fa0025d8 size 36
	[    0.985263] 48050000.dss supply vdda_video not found, using dummy regulator
	[    0.986077] OMAP DSS rev 2.0
	[    1.020822] Console: switching to colour frame buffer device 60x34
	[    1.030357] omapfb omapfb: using display 'lcd' mode 480x272
	[    1.035747] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
	[    1.047091] omap_uart 4806a000.serial: no wakeirq for uart0
	[    1.048250] 4806a000.serial: ttyO0 at MMIO 0x4806a000 (irq = 88, base_baud = 3000000) is a OMAP UART0
	[    1.873993] console [ttyO0] enabled
	[    1.881588] irq: no irq domain found for /ocp/l4@48000000/scm@2000/pinmux@30 !
	[    1.889381] omap_uart 4806c000.serial: no wakeirq for uart1
	[    1.895847] 4806c000.serial: ttyO1 at MMIO 0x4806c000 (irq = 89, base_baud = 3000000) is a OMAP UART1
	[    1.907890] irq: no irq domain found for /ocp/l4@48000000/scm@2000/pinmux@30 !
	[    1.915665] omap_uart 49020000.serial: no wakeirq for uart2
	[    1.922013] 49020000.serial: ttyO2 at MMIO 0x49020000 (irq = 90, base_baud = 3000000) is a OMAP UART2
	[    1.986479] brd: module loaded
	[    2.022051] loop: module loaded
	[    2.030300] mtdoops: mtd device (mtddev=name/number) must be supplied
	[    2.039662] nand: device found, Manufacturer ID: 0x2c, Chip ID: 0xbc
	[    2.046532] nand: Micron MT29F4G16ABBDAH4
	[    2.050737] nand: 512 MiB, SLC, erase size: 128 KiB, page size: 2048, OOB size: 64
	[    2.058746] nand: WARNING: omap2-nand.0: the ECC used on your system is too weak compared to the one required by the NAND chip
	[    2.070786] 10 cmdlinepart partitions found on MTD device omap2-nand.0
	[    2.077673] Creating 10 MTD partitions on "omap2-nand.0":
	[    2.083362] 0x000000000000-0x000000080000 : "MLO"
	[    2.099758] 0x000000080000-0x000000180000 : "u-boot"
	[    2.111456] 0x000000180000-0x0000001c0000 : "env1"
	[    2.121958] 0x0000001c0000-0x000000200000 : "env2"
	[    2.132530] 0x000000200000-0x000000300000 : "u-boot2"
	[    2.144139] 0x000000300000-0x000000340000 : "bootparms"
	[    2.155186] 0x000000340000-0x000000400000 : "splash"
	[    2.166462] 0x000000400000-0x000000a00000 : "kernel"
	[    2.182228] 0x000000a00000-0x00000d200000 : "data"
	[    2.368374] 0x00000d200000-0x000020000000 : "rootfs"
	[    2.656796] mousedev: PS/2 mouse device common for all mice
	[    2.662688] i2c /dev entries driver
	[    2.672687] ledtrig-cpu: registered to indicate activity on CPUs
	[    2.681455] oprofile: using arm/armv7
	[    2.686820] Initializing XFRM netlink socket
	[    2.691573] NET: Registered protocol family 17
	[    2.696593] NET: Registered protocol family 15
	[    2.701924] Key type dns_resolver registered
	[    2.706900] omap2_set_init_voltage: unable to find boot up OPP for vdd_mpu_iva
	[    2.714552] omap2_set_init_voltage: unable to set vdd_mpu_iva
	[    2.720610] omap2_set_init_voltage: unable to find boot up OPP for vdd_core
	[    2.727951] omap2_set_init_voltage: unable to set vdd_core
	[    2.735711] PM: no software I/O chain control; some wakeups may be lost
	[    2.742715] pm: Failed to request pm_wkup irq
	[    2.747485] ThumbEE CPU extension supported.
	[    2.752018] Registering SWP/SWPB emulation handler
	[    2.757133] SmartReflex Class3 initialized
	[    2.779299] omap_i2c 48060000.i2c: bus 2 rev3.3 at 400 kHz
	[    2.788450] ubi0: attaching mtd9
	[    3.474706] ubi0: scanning is finished
	[    3.497943] ubi0: attached mtd9 (name "rootfs", size 302 MiB)
	[    3.504121] ubi0: PEB size: 131072 bytes (128 KiB), LEB size: 129024 bytes
	[    3.511319] ubi0: min./max. I/O unit sizes: 2048/2048, sub-page size 512
	[    3.518387] ubi0: VID header offset: 512 (aligned 512), data offset: 2048
	[    3.525538] ubi0: good PEBs: 2416, bad PEBs: 0, corrupted PEBs: 0
	[    3.531916] ubi0: user volume: 1, internal volumes: 1, max. volumes count: 128
	[    3.539524] ubi0: max/mean erase counter: 2/0, WL threshold: 4096, image sequence number: 352787811
	[    3.549035] ubi0: available PEBs: 0, total reserved PEBs: 2416, PEBs reserved for bad PEB handling: 80
	[    3.560953] hctosys: unable to open rtc device (rtc0)
	[    3.566407] sr_init: No PMIC hook to init smartreflex
	[    3.572136] sr_init: platform driver register failed for SR
	[    3.662682] vmmc: disabling
	[    3.668557] ubi0: background thread "ubi_bgt0d" started, PID 37
	[    3.703712] UBIFS (ubi0:0): recovery needed
	[    3.902883] UBIFS (ubi0:0): recovery deferred
	[    3.908594] UBIFS (ubi0:0): UBIFS: mounted UBI device 0, volume 0, name "rootfs", R/O mode
	[    3.917341] UBIFS (ubi0:0): LEB size: 129024 bytes (126 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
	[    3.927777] UBIFS (ubi0:0): FS size: 299464704 bytes (285 MiB, 2321 LEBs), journal size 9033728 bytes (8 MiB, 71 LEBs)
	[    3.939012] UBIFS (ubi0:0): reserved for root: 0 bytes (0 KiB)
	[    3.945172] UBIFS (ubi0:0): media format: w4/r0 (latest is w4/r0), UUID A01AF3BC-ADBC-4B8C-9803-ADCE1909005E, small LPT model
	[    3.958620] VFS: Mounted root (ubifs filesystem) readonly on device 0:15.
	[    3.968182] devtmpfs: mounted
	[    3.972810] Freeing unused kernel memory: 440K (c0890000 - c08fe000)