# Introduction

# Installation

## Download and install virtualbox 
First, download the [VirtualBox 4.3.18 for windows](http://download.virtualbox.org/virtualbox/4.3.18/VirtualBox-4.3.18-96516-Win.exe) for Windows installation program. [VirtualBox](https://www.virtualbox.org/) is a general-purpose full virtualizer for x86 hardware, targeted at server, desktop and embedded use. 

Then install VirtualBox 4.3.18 by running the .exe file and following the instructions.

## Download and install 7-zip
You need a file archiver for a next step. If it is not the case, you can install [7-zip](http://www.7-zip.org/) which is an open source software.

## Download the Xubuntu 14.04 disk image
We have customized a Xubuntu 14.04 disk image from [virtualboximages.com](http://virtualboximages.com/).
The disk image can be downloaded [here]() 

## Disable your anti-virus software
Some users have found that their anti-virus software interferes with the running of Virtual Machines. While installing and setting up the VM, disable your anti-virus software if you run into errors from VirtualBox.
# Create the virtual machine (VM)

## Create a new machine
Start VirtualBox and click on the New button in the top-left corner of the VirtualBox Manager. This will open the **Create Virtual Machine** dialog box.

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

## Start and login
login: adminuser / adminuser

## Configure our ssh connection for IoT-LAB
ssh connection to IoT-LAB

# The Guest Additions



