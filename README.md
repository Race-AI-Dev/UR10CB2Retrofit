# UR10CB2Retrofit

This is the reproducible part of an exercise in stubbornness: getting a CB2-era
UR10 arm working from a mixed CB2/CB3.1 controller setup.

The story version is here: [The UR10 That Wasn't Supposed to Work](https://race-ai.com/resources/ur10-cb2-cb31-controller-retrofit.html)

TL;DR: I had a CB2-era UR10 arm, a CB3.1 controller chassis, and a CB2
JM766A masterboard. The CB2 software would boot on the newer controller PC, but
the PC still could not talk to the masterboard.

Why? The CB3.1 PC has Intel I210 Ethernet controllers. The CB2 kernel is old
enough that it has no `igb` driver. So the onboard NICs show up in `lspci`, and
then the CB2 software has no driver to bind to them.

This repo is the part I wanted written down cleanly:

- how I built `igb.ko` for `2.6.33.7-rt29URKernel`
- the little patches needed to make that old kernel tree and Intel's driver
  build on a modern-ish Linux box
- the `/etc/init.d/urcontrol.sh` startup hooks I used during retrofit testing
- the 100/full duplex setting for the PC-to-masterboard link

Controller images, extracted filesystems, manuals, kernel build trees, and
generated `.ko` files are not included here.

When the commands below say `/path/to/extracted-cb2`, that means the root
filesystem from the CB2 controller image after you have mounted or copied it
somewhere on the Linux build machine. In my case this was the extracted CB2
image, not a live controller.

## Target

```text
kernel: 2.6.33.7-rt29URKernel
NIC:    Intel I210, PCI ID 8086:1533
driver: Intel ethernet-linux-igb v5.3.5.42
arch:   32-bit x86
host:   AMD64 / x86_64 Linux machine
```

The goal is not to build a new kernel. The goal is to build one loadable
`igb.ko` with the same release string/vermagic as the CB2 runtime.

## Host Setup

I did this on an AMD64 Linux machine. Debian/Ubuntu package names:

```sh
sudo apt-get update
sudo apt-get install -y \
  build-essential curl xz-utils patch bc flex bison \
  gcc-10-i686-linux-gnu binutils-i686-linux-gnu kmod file
```

Use these for the target build commands:

```sh
export ARCH=x86
export CROSS_COMPILE=i686-linux-gnu-
export CC=i686-linux-gnu-gcc-10
```

GCC 10 is intentional. Linux 2.6.33 is old enough that newer compilers can turn
this into a different problem.

## Prepare The Kernel Tree

This is just enough kernel tree to build external modules against. It is not
installing a new kernel on the robot.

```sh
mkdir -p /root/ur-cb2-igb
cd /root/ur-cb2-igb

curl -LO https://cdn.kernel.org/pub/linux/kernel/v2.6/linux-2.6.33.7.tar.xz
curl -LO https://cdn.kernel.org/pub/linux/kernel/projects/rt/2.6.33/older/patch-2.6.33.7-rt29

tar -xf linux-2.6.33.7.tar.xz
cd linux-2.6.33.7
patch -p1 < ../patch-2.6.33.7-rt29

cp /path/to/extracted-cb2/boot/config-2.6.33.7-rt29URKernel .config
```

Then patch two spots so the old kernel headers survive the modern compiler:

```sh
patch -p1 <<'PATCH'
diff --git a/arch/x86/include/asm/bug.h b/arch/x86/include/asm/bug.h
--- a/arch/x86/include/asm/bug.h
+++ b/arch/x86/include/asm/bug.h
@@ -4,7 +4,7 @@
 #ifdef CONFIG_BUG
 #define HAVE_ARCH_BUG
 
-#ifdef CONFIG_DEBUG_BUGVERBOSE
+#if defined(CONFIG_DEBUG_BUGVERBOSE) && (__GNUC__ < 5)
 
 #ifdef CONFIG_X86_32
 # define __BUG_C0	"2:\t.long 1b, %c0\n"
diff --git a/include/linux/compiler-gcc.h b/include/linux/compiler-gcc.h
--- a/include/linux/compiler-gcc.h
+++ b/include/linux/compiler-gcc.h
@@ -84,4 +84,8 @@
 #define __gcc_header(x) #x
 #define _gcc_header(x) __gcc_header(linux/compiler-gcc##x.h)
 #define gcc_header(x) _gcc_header(x)
+#if __GNUC__ >= 4
+#include <linux/compiler-gcc4.h>
+#else
 #include gcc_header(__GNUC__)
+#endif
PATCH
```

Now prepare the tree:

```sh
make ARCH=x86 CROSS_COMPILE=i686-linux-gnu- oldconfig
make ARCH=x86 CROSS_COMPILE=i686-linux-gnu- CC=i686-linux-gnu-gcc-10 prepare scripts modules_prepare
make ARCH=x86 CROSS_COMPILE=i686-linux-gnu- CC=i686-linux-gnu-gcc-10 kernelrelease
```

That last command must print:

```text
2.6.33.7-rt29URKernel
```

If it does not, stop there. The module will not match the CB2 runtime.

The stock CB2 `e1000e.ko` and `/root/ur_module.ko` vermagic should be:

```text
2.6.33.7-rt29URKernel SMP preempt mod_unload ATOM
```

Useful CB2 config bits:

```text
CONFIG_LOCALVERSION="URKernel"
CONFIG_MATOM=y
CONFIG_PREEMPT_RT=y
CONFIG_MODULES=y
CONFIG_MODULE_UNLOAD=y
# CONFIG_MODVERSIONS is not set
CONFIG_PCI_MSI=y
# CONFIG_I2C is not set
```

## Build `igb.ko`

Intel driver source:

```text
https://github.com/intel/ethernet-linux-igb
tag: v5.3.5.42
```

Grab it:

```sh
cd /root/ur-cb2-igb

curl -L -o igb-v5.3.5.42.tar.gz \
  https://github.com/intel/ethernet-linux-igb/archive/refs/tags/v5.3.5.42.tar.gz

mkdir igb-v5.3.5.42
tar -xf igb-v5.3.5.42.tar.gz -C igb-v5.3.5.42 --strip-components=1
cd igb-v5.3.5.42
```

One more patch. The CB2 kernel does not have `ktime_get_boottime()`, and this
runtime also does not provide `ipv6_ext_hdr`. So... patch around both:

```sh
patch -p1 <<'PATCH'
--- a/src/kcompat.c
+++ b/src/kcompat.c
@@ -1652,6 +1652,16 @@ int __kc_dma_set_mask_and_coherent(struct device *dev, u64 mask)
  * ripped from linux/net/ipv6/exthdrs_core.c, GPL2, no direct copyright,
  * inferred copyright from kernel
  */
+static int __kc_ipv6_ext_hdr(u8 nexthdr)
+{
+	return ((nexthdr == NEXTHDR_HOP) ||
+		(nexthdr == NEXTHDR_ROUTING) ||
+		(nexthdr == NEXTHDR_FRAGMENT) ||
+		(nexthdr == NEXTHDR_AUTH) ||
+		(nexthdr == NEXTHDR_NONE) ||
+		(nexthdr == NEXTHDR_DEST));
+}
+
 int __kc_ipv6_find_hdr(const struct sk_buff *skb, unsigned int *offset,
 		       int target, unsigned short *fragoff, int *flags)
 {
@@ -1685,7 +1695,7 @@ int __kc_ipv6_find_hdr(const struct sk_buff *skb, unsigned int *offset,
 		unsigned int hdrlen;
 		found = (nexthdr == target);
 
-		if ((!ipv6_ext_hdr(nexthdr)) || nexthdr == NEXTHDR_NONE) {
+		if ((!__kc_ipv6_ext_hdr(nexthdr)) || nexthdr == NEXTHDR_NONE) {
 			if (target < 0 || found)
 				break;
 			return -ENOENT;
@@ -1725,7 +1735,7 @@ int __kc_ipv6_find_hdr(const struct sk_buff *skb, unsigned int *offset,
 			_frag_off = ntohs(*fp) & ~0x7;
 			if (_frag_off) {
 				if (target < 0 &&
-				    ((!ipv6_ext_hdr(hp->nexthdr)) ||
+				    ((!__kc_ipv6_ext_hdr(hp->nexthdr)) ||
 				     hp->nexthdr == NEXTHDR_NONE)) {
 					if (fragoff)
 						*fragoff = _frag_off;
--- a/src/kcompat.h
+++ b/src/kcompat.h
@@ -5327,7 +5327,11 @@ static inline u64 ktime_get_real_ns(void)
 
 static inline u64 ktime_get_boot_ns(void)
 {
+#if (LINUX_VERSION_CODE < KERNEL_VERSION(2,6,39))
+	return ktime_to_ns(ktime_get());
+#else
 	return ktime_to_ns(ktime_get_boottime());
+#endif
 }
 #endif /* RHEL < 7.3 */
 
PATCH
```

Build it:

```sh
cd src

make ARCH=x86 CROSS_COMPILE=i686-linux-gnu- CC=i686-linux-gnu-gcc-10 \
  KSRC=/root/ur-cb2-igb/linux-2.6.33.7 \
  BUILD_KERNEL=2.6.33.7-rt29URKernel \
  CFLAGS_EXTRA="-DNO_PTP_SUPPORT -fno-pic -fno-pie"
```

`NO_PTP_SUPPORT` is intentional. The CB2 kernel has no PTP clock support, and
PTP is not needed for the PC-to-masterboard link.

`-fno-pic -fno-pie` is also intentional. Without it, a modern Ubuntu cross
compiler can produce a module that depends on `_GLOBAL_OFFSET_TABLE_`, and the
CB2 loader will not like that.

## Check The Module

```sh
file igb.ko
modinfo igb.ko | grep -E '^(version|srcversion|alias:.*1533|depends|vermagic):'
if i686-linux-gnu-nm -u igb.ko | grep -E 'GLOBAL_OFFSET|ipv6_ext_hdr'; then
  echo "bad symbols found"
  exit 1
fi
```

Expected:

```text
ELF 32-bit LSB relocatable, Intel 80386
alias:          pci:v00008086d00001533sv*sd*bc*sc*i*
depends:
vermagic:       2.6.33.7-rt29URKernel SMP preempt mod_unload ATOM
```

The `nm` check should print nothing. If it prints `_GLOBAL_OFFSET_TABLE_` or
`ipv6_ext_hdr`, do not install that module.

Optional extra check against the CB2 `System.map`:

```sh
i686-linux-gnu-nm -u igb.ko | awk '{print $2}' | sort > /tmp/igb_undef.txt
awk '{print $3}' /path/to/extracted-cb2/boot/System.map-2.6.33.7-rt29URKernel | sort > /tmp/cb2_symbols.txt
comm -23 /tmp/igb_undef.txt /tmp/cb2_symbols.txt
```

That final `comm` should print nothing.

## Install On The CB2 Image

Copy the module into the booted CB2 filesystem:

```sh
install -D -m 0644 igb.ko \
  /lib/modules/2.6.33.7-rt29URKernel/kernel/drivers/net/igb/igb.ko
depmod -a 2.6.33.7-rt29URKernel
```

Load test:

```sh
modprobe igb
dmesg | tail -80
ifconfig -a
cat /proc/interrupts
```

Expected result: the I210 ports enumerate as Ethernet interfaces, usually
`eth0` and `eth1`.

If the link is unstable or interrupts do not increment, rebuild once with MSI
disabled:

```sh
make ARCH=x86 CROSS_COMPILE=i686-linux-gnu- CC=i686-linux-gnu-gcc-10 clean
make ARCH=x86 CROSS_COMPILE=i686-linux-gnu- CC=i686-linux-gnu-gcc-10 \
  KSRC=/root/ur-cb2-igb/linux-2.6.33.7 \
  BUILD_KERNEL=2.6.33.7-rt29URKernel \
  CFLAGS_EXTRA="-DNO_PTP_SUPPORT -fno-pic -fno-pie -DDISABLE_PCI_MSI"
```

## Force 100/Full

This matters for the masterboard link.

The masterboard side wants 100/full. My I210 came up as 100/half, which looked
like packet loss:

```text
CZ9A224  Ethernet package loss detected from PC to robot
G: outbuffer overflow error: 64
```

Force the link before `URControl` starts:

```sh
ethtool -s eth0 speed 100 duplex full autoneg off
```

## Startup Hook

This is the startup patch I used in `/etc/init.d/urcontrol.sh`.

It does two things:

- forces the robot Ethernet link to 100/full before URControl starts
- sends `disable teach pendant safety` after URControl starts

The second one is a temporary retrofit command for this mixed controller stack,
not a final safety solution. The E-stop / TP safety side still needs to be made
real.

```sh
cd /
patch -p0 <<'PATCH'
--- etc/init.d/urcontrol.sh.orig
+++ etc/init.d/urcontrol.sh
@@ -30,6 +30,36 @@
 
 . /lib/lsb/init-functions
 
+function configure_robot_ethernet {
+    if command -v ethtool >/dev/null 2>&1; then
+        log_action_msg "Forcing $DEVICE to 100/full"
+        ethtool -s $DEVICE speed 100 duplex full autoneg off || \
+            log_action_msg "Could not force $DEVICE to 100/full"
+        sleep 1
+        ethtool $DEVICE | egrep "Speed|Duplex|Auto-negotiation|Link detected"
+    else
+        log_action_msg "ethtool not found; robot Ethernet link mode not forced"
+    fi
+}
+
+function send_urcontrol_startup_command {
+    if ! command -v nc >/dev/null 2>&1; then
+        log_action_msg "nc not found; URControl startup command not sent"
+        return 1
+    fi
+
+    for TRY in 1 2 3 4 5; do
+        if printf "disable teach pendant safety\n" | nc -w 1 127.0.0.1 30001 >/dev/null 2>&1; then
+            log_action_msg "URControl startup command sent"
+            return 0
+        fi
+        sleep 1
+    done
+
+    log_action_msg "URControl startup command failed"
+    return 1
+}
+
 function set_real_time_priorities {
     # Hardware IRQ for eth0
     IRQS=`egrep -i "eth0" /proc/interrupts | awk -F: '{print $1}'`
@@ -102,8 +132,10 @@
 
 case "$1" in
     start)
+        configure_robot_ethernet
         set_real_time_priorities
         start_urcontrol
+        send_urcontrol_startup_command
         ;;
     stop)
         stop_urcontrol
PATCH
```

If you only want the manual version of the TP command:

```sh
printf "disable teach pendant safety\n" | nc -w 1 127.0.0.1 30001
```

## UR Module Device Selection

UR's realtime Ethernet module takes an interface name:

```sh
insmod /root/ur_module.ko net_device_name=eth0
```

If the I210 appears as `eth1`, use:

```sh
insmod /root/ur_module.ko net_device_name=eth1
```

Do the first `igb` driver load test with any automatic `ur_module.ko` loading
disabled. Once you know which interface is the masterboard link, wire that name
back into the startup path.

## Final Sanity Checks

Before calling the Ethernet side done:

```sh
modinfo /lib/modules/2.6.33.7-rt29URKernel/kernel/drivers/net/igb/igb.ko | grep vermagic
ifconfig -a
ethtool eth0
dmesg | tail -80
```

Things I wanted to see:

```text
vermagic: 2.6.33.7-rt29URKernel SMP preempt mod_unload ATOM
Speed: 100Mb/s
Duplex: Full
Auto-negotiation: off
Link detected: yes
```

After that... the PC can talk to the masterboard. The rest of the robot retrofit
is its own chapter.
