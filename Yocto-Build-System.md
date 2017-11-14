Yocto Project aim to develop embedded Linux images and user-space applications that run on
targeted devices like IoT-LAB gateway or open A8 nodes.

## Getting Set Up

You must clone the iot-lab-yocto repository and install on your computer the system requirements.

```
my_computer$ git clone https://github.com/iot-lab/iot-lab-yocto.git
my_computer$ vi README.md
```

## IoT-LAB Layer

The OpenEmbedded build system supports organizing Metadata into multiple layers. Layers are basically a group of directories and meta data in configuration and recipes files. Layers allow you to isolate different types of customizations from each other. Folders that represent layers typically have names that begin with the string meta-*. So you can find the custom IoT-LAB layer in the meta-iotlab directory with its configuration and the layer.conf file. (eg. directory meta-iotlab/conf). 

```
# We have a conf and classes directory, add to BBPATH
BBPATH .= ":${LAYERDIR}"

# We have a recipes-* directories, add to BBFILES
BBFILES += "${LAYERDIR}/recipes-*/*/*.bb ${LAYERDIR}/recipes-*/*/*.bbappend"

BBFILE_COLLECTIONS += "iotlab"
BBFILE_PATTERN_iotlab = "^${LAYERDIR}"
BBFILE_PRIORITY_iotlab = "8"
```
You can note for example that the Bitbake recipes for the layer are appended to **BBFILES** variable, the layer name is appended to **BBFILE_COLLECTIONS** and you define layer priority (allows to choose the layer that takes precedence) in **BBFILE_PRIORITY_iotlab**.

If you want that OpenEmbedded build system use your new layer you must enable it. The layer's path is adding to the BBLAYERS variable in the bblayers.conf file of your build directory (eg. build/conf/)

```
# LAYER_CONF_VERSION is increased each time build/conf/bblayers.conf
# changes incompatibly
POKY_BBLAYERS_CONF_VERSION = "2"

BBPATH = "${TOPDIR}"
BBFILES ?= ""

BBLAYERS ?= " \
  ${TOPDIR}/../poky/meta \
  ${TOPDIR}/../poky/meta-poky \
  ${TOPDIR}/../meta-openembedded/meta-oe \
  ${TOPDIR}/../meta-openembedded/meta-networking \
  ${TOPDIR}/../meta-openembedded/meta-python \
  ${TOPDIR}/../meta-java/ \
  ${TOPDIR}/../meta-iotlab/ \
  "
BBLAYERS_NON_REMOVABLE ?= " \
  ${TOPDIR}/../poky/meta \
  ${TOPDIR}/../poky/meta-poky \
```

## IoT-LAB Layer recipes

Recipes used to append Metadata are called BitBake append files (.bbappend or .bb suffix). You can find all recipes of a layer in directories recipes-*. A bitbake recipe file is a set of instructions from creating one, or more, packages for installation on the target device (eg. ipkg package). For example we have written a bitbake append file (eg. ftdi-utils_1.1.0.bb) for IoT-LAB FTDI tools (ftdi-devices-list and ftdi-eeprom-config). 

```
DESCRIPTION = "IOT-LAB ftdi list and configuration"
LICENSE = "CECILL-2.0"
LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/CECILL-2.0;md5=574109ac4bdff61f9c3e0de892ecbd19"

PACKAGES =+ "${PN}-list ${PN}-config"
S = "${WORKDIR}"
FILESEXTRAPATHS_prepend := "${THISDIR}/src:"

# metapackage
DEPENDS = "libftdi libusb1"

RDEPENDS_${PN} += "${PN}-list ${PN}-config"
ALLOW_EMPTY_${PN} = "1"


DESCRIPTION_${PN}-list = "IOT-LAB ftdi list"
FILES_${PN}-list = "${bindir}/ftdi-devices-list"
RDEPENDS_${PN}-list = "libftdi libusb1"

DESCRIPTION_${PN}-config = "IOT-LAB ftdi eeprom config"
FILES_${PN}-config = "${bindir}/ftdi-eeprom-config"
RDEPENDS_${PN}-config = "libftdi libusb1"

SRC_URI = "git://github.com/iot-lab/iot-lab-ftdi-utils.git;protocol=git;tag=${PV}"
S = "${WORKDIR}/git/"


do_compile () {
  export LDFLAGS="$(pkg-config --libs libftdi1) ${LDFLAGS}"
  export CFLAGS="$(pkg-config --cflags-only-I libftdi1) -DLIBFTDI1=1 ${CFLAGS}"

  oe_runmake
}

do_install () {
  install -d ${D}${bindir}
  install -m 755 ${S}/ftdi-devices-list  ${D}${bindir}/
  install -m 755 ${S}/ftdi-eeprom-config ${D}${bindir}/
}
```

You can view in this file:
* **DEPENDS**: lists a recipe's build-time dependencies  (other recipes files).
* **PACKAGES**: the list of packages the recipe creates ($PN is the recipe name)
* **ALLOW_EMPTY**: is used to control the creation of empty packages (rg. virtual package) which will install other packages
* **SRC_URI**: the list of source files and here IoT-LAB public GitHub repository iot-lab-ftdi-utils
* **do_compile**: provide a compile task which tells Bitbake how to compile. We set CFLAGS and LDFLAGS environment variables and launch oe_runmake used to run make
* **do_install**: provide install task files

The result on A8 node:
```
root@a8-1:~# opkg list | grep ftdi
ftdi-utils - 1.0.0-r0
ftdi-utils-config - 1.0.0-r0
ftdi-utils-list - 1.0.0-r0

root@a8-1:~# opkg files ftdi-utils       
Package ftdi-utils (1.0.0-r0) is installed on root and has the following files:

root@a8-1:~# opkg files ftdi-utils-list
Package ftdi-utils-list (1.0.0-r0) is installed on root and has the following files:
/usr/bin/ftdi-devices-list

root@a8-1:~# opkg files ftdi-utils-config
Package ftdi-utils-config (1.0.0-r0) is installed on root and has the following files:
/usr/bin/ftdi-eeprom-config
```

## Customizing Images

You can customize an image by creating a custom image recipe file that defines additional software as part of the image. The easiest way is to use **IMAGE_INSTALL** variable which specify the **packagegroup** to install into an image. View the iotlab-image-open-a8.bb recipe file for the open A8 image generation. (eg. meta-iotlab/recipes-core/images directory)

```
DESCRIPTION = "IoT-LAB image for Open A8 used by users"
include iotlab-image.inc

IMAGE_INSTALL += "open-a8-packagegroup"
```
This file include a generic iotlab-image.inc file with the minimal IoT-LAB requirements and open-a8-packagegroup recipe with Open A8 customization. Thus you can simply add in the A8 packagegroup recipe file (eg. recipes-core/packagegroups/open-a8-packagegroup.bb) your custom package in RDEPENDS_${PN} variable. 

```
DESCRIPTION = "Package group list for open A8 image"
LICENSE = "GPLv2"

inherit packagegroup

RDEPENDS_${PN} += " \
    base-packagegroup \
    base-config \
    flash-scripts-open-a8 \
    ftdi-utils-list \
    initrdscripts-mounta8 \
    initrdscripts-ipv6 \
    initrdscripts-flashidle \
    initrdscripts-serial \
    root-ssh-keys-open-a8 \
    mosquitto \
    mosquitto-rsmb \
    nodejs \
    openjdk-8 \
    openjre-8 \
    python-paho-mqtt \
    wpantund \
    "
```
 
In the iotlab-image.inc you can view that we inherit of core-image which is the most basic image allowing a device to boot to a Linux. We also use **IMAGE_FEATURES** variable to enable or high-level feature like use openssh server instead of minimal dropbear or activate read_only filesystem and **DISTRO_FEATURES** with ipv6 support. 

```
DESCRIPTION = "IoT-LAB base image, supports target devices"
LICENSE = "GPLv2"
inherit core-image


IMAGE_FEATURES += "          \
        ssh-server-openssh   \
        package-management   \
        tools-sdk            \
        tools-debug          \
        read-only-rootfs     \
        "

DISTRO_FEATURES += "nfs ipv6"

IMAGE_INSTALL +="               \
        iotlab-version          \
        u-boot-fw-utils         \
        tzdata                  \
        cronie                  \
        logrotate               \
```

## IoT-LAB Layer recipes list (eg. meta-iotlab directory)

<pre>

<b>recipes.txt</b>: documentation about recipes structure

<b>recipes-core</b>:
    <b>images</b>
       * iotlab-image.inc: minimal image recipe (included by all other image recipes)
       * iotlab-image-gateway: gateway image recipe
       * iotlab-image-open-a8: open A8 image recipe
    <b>packagegroups</b>
       * base-packagegroup.bb: package group for all images
       * gateway-packagegroup.bb: package group for gateway image
       * open-a8-packagegroup.bb: package group for open A8 image
       * open-a8-autotest-packagegroup.bb: package group for open A8 autotest image
    <b>base-config</b>
       * base-config: minimal image config + sysctl.conf, hosts, inputrc files and hostname symlink 
         (included by all others config recipes)
       * gateway-config: gateway config 
       * open-a8-config: open A8 config + serial redirection script (eg. socat) and source IPv6 configuration
    <b>initrdscripts</b>: all initrd scripts
       * set ntpd time (eg. set_time.sh)
       * set default values to volatile files (eg. nameserver in resolv.conf and 
         nfsserver & networkgateway in hosts files with set_default_values_to_volatile.sh)
       * open A8: set ipv6 network (eg. networking_ipv6)
       * open A8: flash ia8_m3|atmega2560 ilde firmware (eg. flash_idle)
       * open A8: A8 and /var/local/config directories mount NFS (eg. nfs_mount_conf_a8)
       * Gateway: Users homedir and /var/local/config directories mount NFS (eg. nfs_mount_conf_users)
    <b>sshkeys</b>
       * root-sshd-ssh-keys-gw: Openssh server keys and SSH root user key 
         (eg. iot-lab-dev IoT-LAB Github)
       * root-ssh-keys-open-a8: SSH root user key
       * admin-servers-ssh-keys: authorized_keys with admin and servers SSH public keys
         (eg. iot-lab-dev IoT-LAB Github)
    <b>initscripts</b>: modification of default Yocto scripts 
       * check root file system (checkroot.sh)
       * /var/lib volatile directory management (read-only-rootfs-hook.sh)  
    <b>udev</b>: add udev extrarules
    <b>netbase</b>: hosts file volatile management
    <b>busybox</b>: busybox async-dhclient patch
    <b>base-files</b>: base-files don't create hostname file 

<b>recipes-bsp</b>:
    <b>u-boot</b>: building U-boot bootloader (eg. uboot_hkb IoT-LAB Github)

<b>recipes-kernel</b>:
    <b>linux</b>: building Linux kernel (eg. 3.19 version and linux_hkb IoT-LAB Github)

<b>recipes-support</b>:
    <b>ftdi-utils</b>: ftdi-devices-list and ftdi-eeprom-config tools
               (eg. iot-lab-ftdi-utils IoT-LAB Github)
    <b>libftdi</b>: libftdi for FTDI chips (eg. openocd)
    <b>gateway-code</b>: gateway code (eg. iot-lab-gateway IoT-LAB Github)
    <b>flash-scripts</b>: &lt;flash|reset|debug&gt;_&lt;m3|a8_m3|cn&gt; scripts

<b>recipes-connectivity</b>:
    <b>openssl</b>: compilation with FPIC option
    <b>ntp</b>: standard ntp query program (eg. ntp_wait_synced.sh script)
    <b>openssh</b>: add UseDNS option in sshd_config 
    <b>oml2</b>: OML measurement library (TODO: fix native support + oml webserver is down)
    <b>libwebsockets</b>: websocket library
    <b>mosquitto</b>: mosquitto MQTT server
    <b>mosquitto-rsmb</b>: mosquitto MQTT-SN server
    <b>wpantund</b>:  OpenThread implementation for RIOT

<b>recipes-devtools</b>: 
    <b>python</b>: all python and python3 packages
    <b>openocd</b>: openOCD debugger
    <b>avrdude</b>: avrdude (eg. Arduino)
    <b>cc2538-bsl</b>: firefly BSL flash script
    <b>jimtcl</b>: Jim Tcl implementation (eg. openocd) 

</pre>




