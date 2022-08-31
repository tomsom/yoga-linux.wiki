

# 1.1 Shrink the Windows partition
_In order to install Linux the Windows partition has to be shrunken or wiped._

_You may want to consider keeping Windows installed for following reasons:_
* _firmware updates_
* _apps/features not working on Linux_
* _dual booting_
* _easier to revert back if Linux is not for you(on this device)_

_After all I'd (unfortunately) suggest not to wipe Windows completely._

_If you still want to go all out and delete Windows completely you can skip the first two steps._

---

## 1.1.1 Set up Windows
As the device comes encrypted with Bit Locker by default, the Windows partition has to be shrunken from within Windows.
So boot up the device and go through the setup process.

**(Optional:) Set up Windows without a Microsoft account.**

If you don't want to create a Microsoft account just to use Windows, you can currently still get a local account in Win 11 with a little hack:
* Go through with the setup process until you get asked for network access
* Connect to WiFi or use a Ethernet-dongle, precede to the next step
* Now power off the device e.G. by long pressing the power button
* Kill off the internet connection by temporarily disabling your WiFi router or just walk out of the WiFi range. If you used a dongle disconnect it from the device
* Then power on the device. It should have no connection to the internet now. You should be prompted right where you left off.
* Precede with the installation; without a connection you should be able to create a local account

For more details check out this article:
https://www.windowscentral.com/how-set-windows-11-without-microsoft-account

## 1.1.2 Shrink the Windows/Bit Locker partition
_Note: If you already have any data on the PC it is recommended back it up before preceding_
* Open Disk Management:
  * Press `Win + r`
  * Type `Diskmgmt.msc`
* Right click the Windows Partition(`Windows-SSD (C:`)
* Open the `Shrink Volume` Dialog
![Screenshot of Disk Management tool](https://user-images.githubusercontent.com/50613331/187725286-3f30ddba-bd1c-4094-b79b-73950bc4089d.png)
_Just ignore the extra partitions in the screenshot_

* Enter your desired shrinking size. To keep Windows usable you probably want to leave at least a few extra gigs free.
* Click Shrink and you should be done in just a few moments.
![Screenshot of shrinking dialog](https://user-images.githubusercontent.com/50613331/187725473-acd701ce-afad-4f6f-b7d8-55b7eb6104bc.png)
_Note: the numbers in the screenshot won't match up with yours!_

Okay, now we should be done with windows. Time to power off and getting our Linux stick!

# 1.2 Installing Linux
_Note: I'll be using Fedora Workstation 36(currently the latest). If you want to use a different distro some commands will be different!_

## 1.2.1 Getting Linux on a stick
You are probably not completely new to Linux and know how to make a bootable Linux Flash drive. If not.. yeah you may want to give Linux a shot on a different device first.. on this it won't be an easy journey.

[Get the Fedora Live ISO from here](https://getfedora.org/en/workstation/download/)

_Little side note: if you distro-hop frequently or want to have multiple ISOs installed on one USB drive for some other reason check out [Ventoy](https://www.ventoy.net/) if you haven't already_


_to be continued_