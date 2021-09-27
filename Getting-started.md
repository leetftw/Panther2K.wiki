# Note
The Wiki is not finished yet. You might see some stuff that's wrong or links that don't work yet.
# Getting started

There's two main ways to install Windows with Panther2K:

 1. Installing from a live system
 2. Installing from a bootable flash drive

See the guides below to see how to get each method running.

# Live installation quick guide

Panther2K can be used to install Windows onto an external drive from an already installed system. This saves time making a bootable USB flash drive and performs the installation faster.

## Download Panther2K
~~Panther2K can be downloaded from the Releases page on the right. Be sure to select the latest release build, as development builds can have unexpected issues.~~  Panther2K does not have builds available yet. You have to compile from source. Extract the files to an empty directory **on an NTFS volume.**

## Download Windows

You can download Windows from any Microsoft supported source. The recommended source is either the ISO downloads, or the Media Creation tool. Both are supplied by Microsoft and can be downloaded free of charge here: https://www.microsoft.com/nl-nl/software-download/windows10

## Mount the Windows ISO

Starting from Windows 8, you can mount ISO's directly from Windows Explorer. Just double click the ISO file and Windows will mount the ISO to a drive letter for you.

On Windows 7 and older you can use a tool like WinCDEmu to mount the ISO. You can download that here: https://wincdemu.sysprogs.org/

## Installing Windows

At this point you can just run Panther2K as Administrator. It'll load up to the Welcome screen and guide you through the installation process. For more details about the installation process, check out Panther2K Installation.

# Bootable ISO installation quick guide

The bootable ISO installation can be used in cases where a live installation isn't available, or if you want a ready to go installer for Windows available at all times. This is a bit more complex but then a live installation but shouldn't be too difficult.

**Note:** You can not use this method as the boot ISO is not available yet.

## Prerequisites

 - Rufus (available [here](https://rufus.ie/))
 - The Panther2K boot ISO (~~available here~~ Not available yet)
 - The latest Panther2K build (see [Download Panther2K](#Download%20Panther2K) under the Live installation guide)
 - A Windows ISO (see [Download Windows](#Download%20Windows) under the Live installation guide)
 - A USB flash drive with at least 8GB of space.*

Make sure you download all these files **with the correct architecture (x86/x64)** before starting with creating a bootable installer.
> (*) Smaller drives might work, but more recent WIM files are more than 4GB in size.

## Apply the Panther2K boot ISO

Open up Rufus and select the Panther2K boot ISO. Select your USB flash drive and make sure NTFS is selected as the file system. Press START to apply the ISO to the USB flash drive.

## Copy the Panther2K files

Copy the files you extracted from the Panther2K release to "X:\Panther2K\", where X is the drive letter of your USB flash drive. This path is case-sensitive.

## Mount the Windows ISO to extract the WIM file

See [Mount the Windows ISO](#Mount%20the%20Windows%20ISO) under the Live installation guide.

## Copy the WIM file from the ISO to install media.

On the mounted ISO there will be a folder called "sources". Inside that folder is a file called either "install.wim" or "install.esd". Copy that file to "X:\sources\install.wim" or "X:\sources\install.esd" accordingly. X represents the drive letter of your USB flash drive.

## Booting the image

At this point you should have a fully working Panther2K bootable USB drive.
