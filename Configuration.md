# Note
The Wiki is not finished yet. You might see some stuff that's wrong or links that don't work yet.
# Configuration
Panther2K is extensively configurable, even to the point of fully unattended installations. It uses a plaintext INI file to store it's settings and parses them at load time to circumvent syntax errors later on in the installation.

Some general rules about the config file:
 - All values are case-sensitive
 - For boolean (true or false) values use `Yes` and `No`.
 - For other values see the text above the configuration item

The first part of the config file contains the settings for throughout the entire installation. This is divided in two sections:
 - Generic settings
 - Console settings

Panther2K's setup procedure is divided into "phases". Each phase either retrieves a certain piece of information or performs a certain action. The rest of the config file has it's settings divided over the different phases:
 - Phase 1: Welcome Phase
 - Phase 2: WIM and Image discovery Phase
 - Phase 3: Boot method selection Phase
 - Phase 4: Partition selection Phase
 - Phase 5: Installation Phase
 - Phase 6: Boot creation Phase
 - Phase 7: Finalization Phase

When a information retrieval phase (phases 2-4) has all of it's members set to valid values, the entire phase will be skipped as the information needed was already supplied in the configuration file.

# Generic settings

    Generic\CanGoBack

[Boolean] Contrary to Windows Setup (pre-Panther), Panther2K allows the user to go back within the Setup. This property determines whether to allow it or not.

# Console settings

Note: The Panther2K console will always start with the IBM VGA font, Code Page 437, 80x25 characters and the BIOS color scheme. The console settings are only loaded after all other settings are loaded successfully.

    Console\Font

The name of any monospaced font can be used here.
Panther2K's bootable WIM image includes 
 - `Windows Setup` (set height to 12)
 - `Bm437 IBM VGA 8x16` (set height to 16)
 - `Cascadia Code` (set to any height) as default fonts.

> Note: Bitmap fonts must use Code Page 437 (Windows calls it OEM/DOS). Other code pages do not include the box drawing charactars required in Setup.
> Note: PowerLine fonts will render without their PowerLine attributes.


    Console\FontHeight

The height of the font you would like to use.
> Note: This value is in raw pixels, not in points.

    Console\FontSmoothing

[Boolean] Enables font smoothing and, if enabled on the system, ClearType.

    Console\UseCodePage437

[Boolean] Sends characters to Windows text drawing functions in Code Page 437 as opposed to Unicode. This is required for bitmap fonts to properly render box drawing characters.

    Console\Columns and Console\Rows

The desired console size in rows and columns. Console size must be at least 80 columns and 22 rows.

    Console\ColorScheme

The color scheme to be used by Panther2K's console. Possible values are:
 - `Windows Setup` (Windows NT)
 - `BIOS (Blue)` (Windows 3 to ME)
 - `BIOS (Black)` (Windows 1 and 2)
 - `Custom`

For `Custom`, see the config properties below.

    Console\BackgroundColor
    Console\ForegroundColor
    Console\ErrorColor
    Console\ProgressBarColor
    Console\LightForegroundColor
    Console\DarkForegroundColor
  
Color values for a custom color scheme. Format with seperating commas and no spaces, for example: `255,0,255` (#FF00FF)

# Phase 1: Welcome Phase

    Phase1\SkipWelcome

[Boolean] Skips the first phase of the setup entirely and continues on with locating and loading the WIM image.

# Phase 2: WIM and Image discovery Phase

    Phase2\WimFile

The file path of the WIM file to be used in the installation. 
Panther2K can automatically detect a WIM or ESD file in these paths on any drive letter:
 -  `\sources\install.wim`
 -  `\sources\install.esd`

Set WimFile to `Auto` to try one of the paths above, and to ask the user if the image was not found. Set WimFile to `Ask` to always ask the user where the file is located.

To reference the drive that Panther2K resides on (Not the drive that Panther2K uses as working directory), you can leave out the drive letter in the file path. For example: `\Path\To\Install.wim`

    Phase2\WimImageIndex

The index of the image inside the WIM file to be used in the installation. You can set this to -1 to ask the user which image they want to install.

# Phase 3: Boot method selection Phase

    Phase3\BootMethod

The method of booting to be used by the Windows installation. Possible values: `Legacy`, `UEFI` and `Ask`.

# Phase 4: Partition selection Phase

This is probably the most advanced, complicated, confusing and easy to mess up part in the entire configuration. Make sure you thoroughly read this part.

**Important Note:** If `Phase3\BootMethod` is set to `Ask`, the entirety of the Phase 4 configuration section will be skipped. Setting the partitions requires you to also set the boot method

---

    Phase4\Partition1
    Phase4\Partition2
    Phase4\Partition3

The partitions to be used in the installation. The numbers represent the following partitions:

|     |UEFI                  |Legacy           |Mount Point during installation|
|-----|----------------------|-----------------|-------------------------------|
|  1  |EFI System Partition  |System Reserved  |.\$Panther2K\Sys\              |
|  2  |Recovery              |N/A              |.\$Panther2K\Rec\              |
|  3  |Windows files         |Windows files    |.\$Panther2K\Win\              |
---
Supported formats (Prepend 'V', 'N' or 'M' to specify which one you supplied):
- Volume Device ID. 
  Example: `V\\?\Volume{54750b2f-9f33-40fe-9a52-1e610254d443}\`
 - Disk and Partition number. 
   Example: `Nd3,p4`
 - Mount point with backslash. 
   Example: `MC:\`
 - Setting the key to Ask will make Panther2K ask the user about that partition. (See restrictions below)

---
The partitions have a list of restrictions that need to be met in order to show up in Panther2K:

|           |Filesystem  |Free space               |Capacity|
|-----------|------------|-------------------------|--------|
|ESP:       |FAT32*      |40MB                     |-       |
|Reserved:  |NTFS*       |-                        |500MB   |
|Recovery:  |NTFS*       |-                        |500MB   |
|Windows:   |NTFS**      |WIM size + Install size  |-       |
 > \* Can be overriden in config (Phase4\AllowOtherFileSystems)

 > ** Can not be overriden. Windows must reside in a NTFS path.

 > Note: These values are in MB (a million bytes), not MiB (1 048 576 bytes)

 > Note: These restrictions only apply when settings the value of a partition to "Ask". When you manually set a partition, these values will be ignored.
---
Other notes about partitions in Panther2K:

 > Note: You should only use mount points to refer to a partition in the config when running Panther2K from an already installed system, and not from the bootable image! Mount points can change from boot to boot on WinPE.

 > Note: Be aware that Panther2K does not behave like Windows Setup. It does not move your old Windows installation to `Windows.old`. It will happily install Windows over an already existing installation (as in: replace the files) if you are not careful with what partitions you supply in the config/select in the Setup.

---

    Phase4\AllowOtherFileSystems

[Boolean] Removes file system restrictions displayed in the table above. The other criteria will still need to be met in order display a partition.

    Phase4\AllowSmallVolumes

[Boolean] Removes volume capacity and free space restrictions displayed in the table above. The other criteria will still need to be met in order display a partition.

# Phase 5: Installation Phase

    Phase5\ShowFileNames

[Boolean] Determines whether to display the name of the files being copied during the installation on the bottom right corner of the screen. 

 > Note: At higher resolutions it might look like Panther2K is slowed down by this. This is not the case. Panther2K prioritizes the file copying over the displaying of what files are being copied. This can make it appear slow, while in fact it's using resources to actually copy.

    Phase5\FileNameLength

Specifies how many characters of the filename should be displayed:
 - Any positive integer: Shows the last x numbers of the filename
- -1: Shows the 8.3 variant of the filename

# Phase 6: Boot creation Phase

    Phase6\ContinueWithoutRecovery

[Boolean] Sometimes the WIM/ESD image does not contain any recovery file. Setting this to `Yes` will make the installation continue without setting up Windows RE when that's the case.

 > Note: Windows RE will still be set up if the recovery file is present.
 > Note: This is not something to worry too much about, Windows Update will most likely resolve this issue and set up Windows RE automatically. 

# Phase 7: Finalization Phase

    Phase7\RebootTimer

Determines how long the final page should be displayed before rebooting. Set to -1 to skip the last page and reboot immediately.
