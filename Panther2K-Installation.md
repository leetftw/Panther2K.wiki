# Note
The Wiki is not finished yet. You might see some stuff that's wrong or links that don't work yet.
# Panther2K Installation

This page documents the different parts of the installation process in Panther2K. These parts are mostly divided up into Phases that each perform a specific action, or retrieve a piece of information.

# Keyboard input

As opposed to Windows Setup, Panther2K uses only keyboard inputs to navigate through the installation. The different keyboards shortcuts available at different times are always displayed in the status bar. The only exceptions to this rule are the console shortcuts. 

`ENTER=Continue`
Progresses the setup to the next phase.
`ENTER=Select`
Continues the setup with the item selected through the ARROW keys.
`UP and DOWN ARROW keys`
These keys are used to select an item in a list.
`F3=Quit`
Quits Panther2K. A dialog box will appear asking for confirmation first.
`HOME`
Resizes Panther2K's console window to the standard (not scaled) size for the font, rows and columns specified in the config.
`F11`
Enabled or disables full screen. Full screen mode will fill your entire screen and remove your mouse cursor.
`F7`
Allows you to select a different color scheme mid-setup. This doesn't work in the Installation Phase.

# Launching Panther2K

When launching Panther2K, it will go into full screen and you will be seeing the Panther2K loading screen first:

![Imgur](https://i.imgur.com/LM5HHB9.png)<br>
This screen loads all the configuration data and prepares Setup to be ran. You can exit full screen at any time by pressing `F11`.
When Panther2K is fully loaded you'll be presented with the Welcome screen. This is the first phase of the installation:

# WIM and Image discovery

In this part of the setup you're going to tell Panther2K **what** you want to install. Usually this will be an imaged version of Windows present in a WIM or ESD file. First you'll need to select a WIM file that contains the image:


More often than not there are multiple images present inside a WIM file. This is very common as Windows ISO's contain multiple editions of Windows (Home, Pro and Enterprise). Specify which image you want to install:

![](https://i.imgur.com/1pDUhjt.png)<br>
# Boot method discovery

Panther2K supports creating both Legacy and UEFI based installations of Windows. This page will allow you to select how you want to boot your computer:

![Imgur](https://i.imgur.com/dnBOrkc.png)<br>
 > Note: Panther2K allows you to select Legacy with a Windows 11 image but the installation will be unbootable as BIOS booting was deprecated in Windows 11.

# Partition discovery

Here Panther2K will ask you which partitions you want to use for the installation. Possible partitions will be displayed in a list:

![Imgur](https://i.imgur.com/5eCKjek.png)<br>
Depending on the type of installation (BIOS or Legacy) this screen will appear two or three times. (	
 > **Common errors related to partitions:**
 > * Any error with code 0x00000005
 >   * Panther2K is not running with (full) Administrative privileges.
 > * Mounting partition to mount point ?:\ failed (0x00000057)
 >   * This commonly indicates Windows did not find the volume specified.
 >  * Mounting partition to mount point ?:\$Panther2K\??? failed (0x00000001)
 >    * Indicative of a working directory on a non NTFS drive. Panther2K must be ran from an NTFS drive in order to properly mount partitions.

# Installation and boot creation Phase

As soon as you have selected your partitions, Panther2K will start installing Windows. This should take about 4 to 5 minutes to finish:

![Imgur](https://i.imgur.com/HNSItLC.png)

When the Windows files have been copied, Panther2K will make the installation bootable:



This step should only take about 10 seconds.

# The End

Panther2K has finished installing Windows on your computer. After restarting your computer should boot right into your Windows installation.


