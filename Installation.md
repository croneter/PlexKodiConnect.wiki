* [**From now on, manage your media in Plex and not in Kodi**](#from-now-on-manage-your-media-in-plex-and-not-in-kodi)
* [**Requirements**](#requirements)
* [**Automatic Installation (highly recommended)**](#automatic-installation-highly-recommended)
* [**Manual installation (not recommended)**](#manual-installation-not-recommended)
* [**PKC beta versions**](#pkc-beta-versions)
* [**Manuals in other languages**](#manuals-in-other-languages)

### From now on, manage your media in Plex and not in Kodi
The idea of PKC is that you make all changes on the Plex side and then let PKC sync them to Kodi, potentially overwriting what Kodi has in its database. **You are highly discouraged to make any manual adjustments to your media on the Kodi side, such as setting artwork for movie sets**. Chances are that you will have to reset/resync the Kodi database at some point, **losing** all your manual changes. 

### Requirements

* A [Plex Media Server](https://plex.tv/downloads) or access to a friend's PMS
* [Kodi](https://kodi.tv/) or a derivative like [LibreELEC](https://libreelec.tv/) for the Raspberry Pi
* Compatibility considerations:
    - It is advisable to uninstall everything else Plex-related first, e.g. **PlexBMC** and **PlexBMC Helper**
    - PKC is not yet compatible to the Kodi plugin **Video Extras**. Video Extras will cause videos to start randomly
    - Don't use PKC together with **Emby for Kodi**
    - PKC is not and never will be compatible to Kodi **MySQL databases**

### Automatic Installation (highly recommended)

This method allows for an easier installation and - above all - automatic updates. Follow the links for detailed walk-throughs with screenshots. 

1. [Add a new PlexKodiConnect source in Kodi's file manager](Enable-PKC-Source)
    - Use these settings to add a new _network location_:
        - Protocol: `Web server directory (HTTPS)`
        - Server adress: `croneter.github.io`
        - Remote path: `pkc-source`
        - Port: `443`
    - **Alternatively** to adding the PKC source, download the repository ZIP-file directly by pushing the button below. Put the file somewhere you can find it again. Then follow the [Kodi wiki to install the ZIP file you just downloaded in Kodi](https://kodi.wiki/view/Add-on_manager#How_to_install_from_a_ZIP_file)   
[![stable version](https://img.shields.io/badge/stable_version-latest-blue.svg?maxAge=60&style=flat) ](https://github.com/croneter/binary_repo/raw/master/stable/repository.plexkodiconnect/repository.plexkodiconnect-1.0.2.zip)
2. [Install the PlexKodiConnect repository from ZIP file](Install-PKC-Repository)
3. [Finally install PlexKodiConnect from the new repository](Install-PKC-from-PKC-Repo)

You can now easily connect to your Plex Media Server. Continue with [configuring PKC](Configure-PKC-on-the-First-Run).   

> Why is PKC not "officially" available via the standard Kodi repository? PKC messes with your Kodi databases, something the [Kodi devs don't want to support](Is-PKC-'hacky'%3F). 


### Manual Installation (not recommended)

You will **not** receive automatic updates of PlexKodiConnect.

1. Download the dependency Kodi add-ons for both movies and tv shows: for each, hit `Clone or download`, then `Download ZIP`
    - [Dependency add-on for movies: plugin.video.plexkodiconnect.movies](https://github.com/croneter/plugin.video.plexkodiconnect.movies)
    - [Dependency add-on for tv shows: plugin.video.plexkodiconnect.tvshows](https://github.com/croneter/plugin.video.plexkodiconnect.tvshows)
2. In Kodi, [install both add-ons from ZIP file](https://kodi.wiki/view/Add-on_manager#How_to_install_from_a_ZIP_file)
3. Download the actual PlexKodiConnect release ZIP file you want and put it somewhere where you can access it from Kodi: [PlexKodiConnect](https://github.com/croneter/PlexKodiConnect/releases)
4. Open the ZIP file you downloaded and make sure that the folder it contains is renamed to `plugin.video.plexkodiconnect`
5. Use the modified ZIP file and in Kodi [install it from ZIP file](https://kodi.wiki/view/Add-on_manager#How_to_install_from_a_ZIP_file)
6. Within a few seconds you should be prompted to log into plex.tv. If you are not prompted to log into plex.tv, try to restart Kodi

### PKC Beta Versions
If you want to help out testing, you can install the PKC beta version from the PKC beta repository. Get it here:    
[![beta version](https://img.shields.io/badge/beta_version-latest-red.svg?maxAge=60&style=flat) ](https://github.com/croneter/binary_repo/raw/master/beta/repository.plexkodiconnectbeta/repository.plexkodiconnectbeta-1.0.2.zip)

Some notes on using the beta version:
* Please report bugs you find [here on Github](How-to-Report-A-Bug)
* You can only have either the beta version or the regular version installed
* You can switch between beta and regular by simply uninstalling the one you don't want anymore, then install the other
* You should not lose any data when switching from regular to beta or from beta back to the regular version (PKC sync stuff, media, metadata, PKC settings)


### [Configure your PKC!](Configure-PKC-on-the-First-Run)

It is **important to customize** your PKC setup so that it works like you want it to. See [how to configure PKC on the first run](Configure-PKC-on-the-First-Run) to get you started.



### Manuals In Other Languages
Did you find a nice manual in another language? Then thanks for editing the Wiki and adding it here!
* Deutsch (German): https://www.tutonaut.de/anleitung-kodi-als-player-plex-als-server/
