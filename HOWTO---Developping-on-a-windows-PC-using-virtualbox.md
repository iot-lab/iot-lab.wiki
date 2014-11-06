# Introduction
It is possible to develop on IoT-LAB with a PC under Windows using a Virtual Machine (VM). This HOWTO is a guideline to install and run a VM customized for IoT-LAB on a Windows PC.

# Installation

## Download and install virtualbox 
First, download the [VirtualBox 4.3.18 for windows](http://download.virtualbox.org/virtualbox/4.3.18/VirtualBox-4.3.18-96516-Win.exe) for Windows installation program. [VirtualBox](https://www.virtualbox.org/) is a general-purpose full virtualizer for x86 hardware, targeted at server, desktop and embedded use. 

Then install VirtualBox 4.3.18 by running the .exe file and following the instructions.

## Download and install 7-zip
You need a file archiver for a next step. If it is not the case, you can install [7-zip](http://www.7-zip.org/) which is an open source software.

## Download the Xubuntu 14.04 disk image
We have customized a Xubuntu 14.04 disk image from [virtualboximages.com](http://virtualboximages.com/).
The disk image can be downloaded here (_link to be defined_)

## Disable your anti-virus software
Some users have found that their anti-virus software interferes with the running of Virtual Machines. While installing and setting up the VM, disable your anti-virus software if you run into errors from VirtualBox.
# Create the virtual machine (VM)

## Create a new machine
Start VirtualBox and click on the **New button** in the top-left corner of the VirtualBox Manager. This will open the **Create Virtual Machine** dialog box.

Name and operating system:
* **Name**: mymachine_Xubuntu-14-04;
* **Type**: select Linux from the drop-down menu;
* **Version**: Ubuntu should be automatically selected.

Press **Next**.

Memory size:

Move the slider as far to the right in the green band that you can - you want your machine to run as fast as possible without taking too much memory from the host operating system.

Press **Next**.

Hard drive:

 * Select the Use an existing virtual hard drive radio button.

 * Select the VDI file (Xubuntu 14.04 disk image) downloaded on our local disk.

 * Press **Create**.


Now, you are ready to use the platform !

# Start the Xubuntu Virtual-machine
Select the VM in the Oracle VM VirtualBox Manager and press **Start**. This will start the VM running. 

## Start and login
You are connected with login `adminuser`. The passwd is `adminuser` and can be also used for the `sudo` command.

## Configure our ssh connection for IoT-LAB

The first step before to use IoT-LAB is to [configure the ssh-access](https://www.iot-lab.info/tutorials).

If you are not familiar with IoT-LAB you can use this VM to perform [IoT-LAB tutorials](https://www.iot-lab.info/tutorials/).

# The Guest Additions

The "Guest Additions" are software add-ons to the guest VM (i.e. the one we've just installed) that make it run smoothly on the host machine (your Windows machine). It is usefull, for example, if you want the VM use the fully screen of our computer.

First, download the "Guest Additions" [here](http://download.virtualbox.org/virtualbox/4.3.18/Oracle_VM_VirtualBox_Extension_Pack-4.3.18-96516.vbox-extpack)

Then we need to virtually insert the "Guest Additions" installation CD. To do this, open the Devices menu in the VM window and select the Insert Guest Additions CD image... item. The CD will automatically mount (load up).

 * `cd /media/adminuser/VBOXADDITIONS_4.3.18/`
 * `sudo sh ./VBoxLinuxAdditions.run`

When the installation is done, shut down the VM.


