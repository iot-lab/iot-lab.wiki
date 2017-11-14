Yocto Project (Krogoth - 2.1) aim to develop embedded Linux images and user-space applications that run on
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

Recipes used to append Metadata are called BitBake append files (.bbappend or .bb suffix). You can find all recipes of a layer in directories recipes-*. A bitbake recipe file is a set of instructions from creating one, or more, packages for installation on the target device (eg. ipkg package). 

For example we have written a bitbake append file (eg. ftdi-utils_1.1.0.bb) for IoT-LAB FTDI tools (ftdi-devices-list and ftdi-eeprom-config). 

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

## Build/Test a package

It's also possible to build packages (eg. ipkg files) and install them for example on A8 nodes with 
opkg package manager. In this way you can test your recipe and install new packages during your IoT-LAB experiment. 

```
my_computer:~/iot-lab-yocto$ make build-pkg-<recipe_name>
my_computer:~/iot-lab-yocto$ make build-pkg-ftdi-utils
....
ftdi-utils ipk package files should be found here:
ls build/tmp/deploy/ipk/cortexa8hf-neon/ftdi-utils*
build/tmp/deploy/ipk/cortexa8hf-neon/ftdi-utils_1.1.0-r0_cortexa8hf-neon.ipk
build/tmp/deploy/ipk/cortexa8hf-neon/ftdi-utils-config_1.1.0-r0_cortexa8hf-neon.ipk
build/tmp/deploy/ipk/cortexa8hf-neon/ftdi-utils-dbg_1.1.0-r0_cortexa8hf-neon.ipk
build/tmp/deploy/ipk/cortexa8hf-neon/ftdi-utils-dev_1.1.0-r0_cortexa8hf-neon.ipk
build/tmp/deploy/ipk/cortexa8hf-neon/ftdi-utils-list_1.1.0-r0_cortexa8hf-neon.ipk

root@a8-1:~# opkg install ~/A8/<package_name>.ipk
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
You can note here that:
 * **base-config, flash-scripts-open-a8,...**: bitbake recipes come from **meta-iotlab** layer
 * **openjdk|jre-8**: bitbake recipes come from **meta-java** layer 
 * **nodejs/python-paho-mqtt**: bibake recipes come from **meta-openembedded** layer

Indeed you must write your own bitbake recipe in **meta-iotlab** layer only if it doesn't provide by other layers. You should also patch or update version of an existing bitbake recipe if you copy from another layer the recipe in meta-iotlab layer. Indeed the meta-iolab layer priority is greater than other layers. Finally if you don't find a bitbake recipe in **iot-lab-yocto** repository you can search examples on https://layers.openembedded.org/layerindex/branch/krogoth/recipes/   
 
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

## Build an image

Full build of an image takes ~2h and requires ~15G of disk space.

```
my_computer:~/iot-lab-yocto$ make iotlab-image-open-a8
....
iotlab-image-open-a8 image files should be found here:
ls build/tmp/deploy/images/var-som-am35/iotlab-image-open-a8*
build/tmp/deploy/images/var-som-am35/iotlab-image-open-a8-var-som-am35-20171114134746.rootfs.manifest
build/tmp/deploy/images/var-som-am35/iotlab-image-open-a8-var-som-am35-20171114134746.rootfs.tar.gz
build/tmp/deploy/images/var-som-am35/iotlab-image-open-a8-var-som-am35.manifest
build/tmp/deploy/images/var-som-am35/iotlab-image-open-a8-var-som-am35.tar.gz
```

## IoT-LAB Layer recipes list (eg. meta-iotlab directory)

* **recipes-bsp**: Anything with links to specific hardware or hardware configuration information
* **recipes-connectivity**: Libraries and applications related to communication with other devices
* **recipes-core**: What's needed to build a basic working Linux image including commonly used dependencies
*** recipes-devtools**: Tools primarily used by the build system (but can also be used on targets)
* **recipes-extended**: Applications which whith is not essential add features compared to the alternatives in core.
* **recipes-kernel**: The kernel and generic applications/libraries with strong kernel dependencies
* **recipes-support**: Recipes used by other recipes but that are not directly included in images


### Recipes-core

| Directory            | Recipes name          | Recipes description
| -------------------- | -------------------- | --------------------
| **images**               | iotlab-image<br>iotlab-image-open-a8 | minimal image<br>open A8 image
| **packagegroups**        | base-packagegroup.bb<br>open-a8-packagegroup.bb | package group for all images<br>package group for open A8 image
| **initrdscripts**        | initrdscripts | init scripts: ntp synchronisation, ipv6 configuration, flash idle firmware on A8_M3 node, mount A8 homedir directory
| **sshkeys**              | root-ssh-keys-open-a8 | root user ssh keys (eg. volatile)
| **initscripts**          | initscripts | Override checkroot.sh & read-only-rootfs-hook.sh (eg. read only filesystem)
| **udev**                 | udev-extrarules | extra udev rules for IoT-LAB nodes (eg. M3, A8_M3, SAMR21, ...)
| **busybox**              | busybox | busybox patch
| **base-files**           | base-files | hostname file creation
| **base-config**          | base-config  | Minimal configuration (hostname, sysctl, profile, bashrc)
| **netbase**              | netbase | Manage volatile hosts file

### Recipes-bsp 

| Directory            | Recipes name          | Recipes description
| -------------------- | --------------------  | --------------------
| **u-boot**           | uboot | Build U-boot (eg. 2015.01 version - https://github.com/iot-lab/iot-lab-uboot/tree/2015.01)

### Recipes-kernel 

| Directory            | Recipes name          | Recipes description
| -------------------- | --------------------  | --------------------
| **linux**            | linux | Build Linux kernel (eg. 3.19 version - https://github.com/iot-lab/iot-lab-linux/tree/3.19.0)

### Recipes-support

| Directory            | Recipes name          | Recipes description
| -------------------- | --------------------  | --------------------
| **ftdi-utils**       | ftdi-utils | IoT-LAB ftdi tools (https://github.com/iot-lab/iot-lab-ftdi-utils)
| **libftdi**          | libftdi | Library to talk to FTDI chips
| **flash-scripts**    | flash-scripts |  &lt;flash\|reset\|debug&gt;-&lt;m3\|a8_m3&gt; scripts

### Recipes-connectivity

| Directory            | Recipes name          | Recipes description
| -------------------- | --------------------  | --------------------
| **oml2**             | oml2 | OML measurement library 
| **mosquitto**    | mosquitto |  Mosquitto MQTT server
| **mosquitto-rsmb**    | mosquitto-rsmb |  Mosquitto MQTT-SN server
| **wpantund**    | wpantund |  OpenThread implementation
| **openssh**          | openssh | UseDNS option in sshd_config
| **ntp**          | openssh | Standard ntp query program 

### Recipes-devtools

| Directory            | Recipes name          | Recipes description
| -------------------- | --------------------  | --------------------
| **python**           | python-* & python3-*  | All python and python3 packages
| **openocd**          | openocd |  openOCD debugger
| **avrdude**          | avrdude |  Software for programming Atmel AVR Microcontrollers
| **cc2538-bsl**       | wpantund |  BSL flash script for firefly board




