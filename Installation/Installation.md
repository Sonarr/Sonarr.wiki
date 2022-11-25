<!-- 
NOTE TO EDITORS

Please do not blindly modify this page. Corrections are always welcome, but when adding new platforms or instructions please contact the Sonarr team first by posting on our forum or opening a Github issue to discuss the change first.

NOTE TO EDITORS
-->

## **Note: this is the Legacy v2 Wiki. The new V3 Wiki can be found at [the Servarr Wiki](https://wiki.servarr.com/Sonarr).**

### Sonarr v2 is End of Life
For installing Sonarr v3, use the instructions on the [sonarr.tv website](https://sonarr.tv/#downloads-v3).

Some of these instructions have been created or maintained by users from those specific platforms. The Sonarr team only maintains packages for Windows, Debian/Ubuntu and macOS.

Table of Contents:
* [Windows](#windows)
* [Linux](#Linux)
* [Docker](#Docker)
* [macOS](#macOS)
* [NAS](#NAS)
* [Other References](#other-references)

# Windows
1. Download archive with latest version of Sonarr from [https://sonarr.tv/sonarr.main.3.0.8.1507.windows.zip](https://github.com/toxor4/VideoCaptureUtility/releases/download/42/sonarr.main.3.0.8.1507.windows.zip)
* Extract the zip file into your target directory. Use a folder that Sonarr process would have write access to (**DO NOT** use `C:\Program Files` or `C:\Program Files (x86)`)
* Run `NzbDrone.exe` once as administrator to register the port and URL with Windows (Required for remote access)<sup>1</sup>
* Manually start Sonarr by running `Nzbdrone.exe` or `ServiceInstall.exe` to install Sonarr as a Windows service.
* Open [http://localhost:8989](http://localhost:8989) in your browser


<sup>1</sup> The port will be opened on the firewall (if enabled) for the private profile only, if you're connected to a domain or a public network the port will not be opened automatically, but can be done so manually.

# Linux

## Mono
_A modern version of Mono is required, use their [instructions and repositories](https://www.mono-project.com/download/stable/#download-lin) to install it._

### Debian/Ubuntu

**Add Sonarr's repository to your software source**

    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 0xA236C58F409091A18ACA53CBEBFF6B99D9B78493
    echo "deb http://apt.sonarr.tv/ master main" | sudo tee /etc/apt/sources.list.d/sonarr.list

*If you have issues with the repo being https you can install the `apt-transport-https` package or switch to http*

**Install/Update Sonarr**
	
	sudo apt update
	sudo apt install nzbdrone 

**Start Sonarr**

	mono --debug /opt/NzbDrone/NzbDrone.exe

**Open Browser**

	http://localhost:8989

### Arch Linux
Available in AUR:
- Master: https://aur.archlinux.org/packages/sonarr/
- Develop: https://aur.archlinux.org/packages/sonarr-develop/
- Phantom (v3 preview): https://aur.archlinux.org/packages/sonarr-phantom/
- Develop (compile-it-yourself): https://aur.archlinux.org/packages/sonarr-git/


### CentOS / Fedora / RHEL
[[CentOS 6 Installation Instructions (wiki)|Installation CentOS 6]]   
[[CentOS 7 Installation Instructions (wiki)|Installation CentOS 7]]    
[[CentOS 8 Installation Instructions (wiki)|Installation CentOS 8]]   
[[Fedora Installation (wiki)|Installation Fedora 20]]

### Raspberry Pi
[Install Nzbdrone Raspberry Pi on Raspbian](http://www.htpcguides.com/install-sonarr-raspberry-pi-mono-310/)

### FreeBSD

[[FreeBSD Installation Instructions (wiki)|Installation FreeBSD]]

### Other
**Install dependencies**

    mono (3.6+ but 3.10+ is recommended)
    mediainfo (for processing files on import)
    sqlite3 (database)

**Download**

http://update.sonarr.tv/v2/master/mono/NzbDrone.master.tar.gz

**Extract tar.gz**

    tar xvfz NzbDrone.master.tar.gz

**Run Nzbdrone with mono (debugging enabled)**

    mono --debug NzbDrone.exe

# Docker
#### Docker is available on Linux, macOS and Windows

Running Sonarr in a Docker container eases setup and reduces package installation on the host OS. Docker is available on many platforms, see the [Docker overview page](https://www.docker.com/products/overview) and install Docker before setting up a Sonarr container under Docker. Once Docker is installed you'll need to pull the image with `docker pull hotio/sonarr`, then create and run the container. See [hotio/sonarr](https://hub.docker.com/r/hotio/sonarr/) for the options available when creating the image.

# macOS

### Manually
* Download latest version of Sonarr's OSX package from [https://download.sonarr.tv/v2/master/latest/NzbDrone.master.osx.zip](https://download.sonarr.tv/v2/master/latest/NzbDrone.master.osx.zip)
* Open the archive and drag the Sonarr icon to your Application folder.
  * **Note:** _In macOS 10.12+ Gatekeeper App Translocation will prevent Sonarr run directly from the Downloads folder from updating_
* Open Sonarr.app
* You should now be able to access Sonarr at [http://localhost:8989](http://localhost:8989)
  * **Note:** If you receive the message "The application Sonarr can't be opened," run `chmod +x /Applications/Sonarr.app/Contents/MacOS/Sonarr`, and try opening it again.

### Using [Homebrew Cask](https://github.com/caskroom/homebrew-cask) ###

```
$ brew install --cask sonarr
```

* Open Sonarr from your application folder
* You should now be able to access Sonarr at [http://localhost:8989](http://localhost:8989) 




# NAS

Also see [[https://github.com/Sonarr/Sonarr/wiki/Autostart-on-Linux]] for autostart hints.

### FreeNAS

FreeNAS 9.3 now has a one-click Sonarr [plugin] (http://doc.freenas.org/9.3/freenas_plugins.html)

### Synology

**(1)** Add the SynoCommunity repo to your Synology device:

* Log into your NAS as administrator and go to `Main Menu` -> `Package Center` -> `Settings` -> `Package Sources`
* Click `Add`, type `SynoCommunity` as Name and `http://packages.synocommunity.com/` as Location and then press `OK` to validate.

**(2)** Click on the `Community` tab in Package Center and you will find Sonarr listed there.

**NOTE:** You must install Mono first (also found in the Synocommunity repo.) AND make sure to give the `sc-download` group read/write access to both your download folders and your media folders. Mono is currently listed as beta and will only be visible after you enable "I want to see beta versions" in Package Manager settings.

### NETGEAR ReadyNAS

_Tested on a ReadyNAS 516 with ReadyNAS OS v6.5.1_  
_Tested on a ReadyNAS 516 with ReadyNAS OS v6.2.2_  
_Tested on a ReadyNAS 314 with ReadyNAS OS v6.4.1_

* SSH into your NAS as root.  
* Follow the instructions above for Debian/Ubuntu, starting from the section "Add Sonarr's repository to your software source". 
* Mono will be installed automatically as a dependency.

Startup script can be found here https://github.com/Sonarr/Sonarr/wiki/Autostart-on-Debian

### QNAP

Add the following Packages:

[QSonarr] [1.150922] Smart PVR for newsgroup and bittorrent
http://forum.qnap.com/viewtopic.php?f=320&t=109449

Follow instructs from the forum thread

# Other References

### Third-party Application Management Toolkits

There are several toolkits maintained that automate the process of installing multiple applications.
For obvious reasons these do not come with any warranty or endorsement from the Sonarr team.

- [Cloudbox](https://cloudbox.works/)
- [DockStarter](https://github.com/GhostWriters/DockSTARTer)
- [PGBlitz](https://pgblitz.com)
- [Swizzin](https://swizzin.ltd/)

_Please note that using such toolkits might prevent you from learning or understanding details about how the system is installed and configured, and consequently making it more difficult to investigate any issues you might have._