# Installation

Currently, only installation from Zip is supported. Automatic installation and updates via a dedicated repository is planned for later. 

**Requirements**

* A [Plex Media Server](https://plex.tv/downloads)
* [Kodi](https://kodi.tv/) or a derivative like [Openelec](http://openelec.tv/) for the Raspberry Pi

**How to install**

1. Uninstall everything else Plex related first, e.g. PlexBMC and PlexBMC Helper. 
2. Download the following Kodi plugin ZIP files and put them somewhere where you can access them from Kodi:
    * [plugin.video.plexkodiconnect.movies](https://github.com/croneter/plugin.video.plexkodiconnect.movies/releases)
    * [plugin.video.plexkodiconnect.tvshows](https://github.com/croneter/plugin.video.plexkodiconnect.tvshows/releases)
    * The main plugin [PlexKodiConnect](https://github.com/croneter/PlexKodiConnect/releases)
3. Follow this [guideline to install from Zip](http://kodi.wiki/view/HOW-TO:Install_add-ons_from_zip_files). Install the main plugin last!
4. Within a few seconds you should be prompted to log into plex.tv. This is mandatory if you have several Plex users, otherwise you can skip. If you are not prompted to log into plex.tv, try to restart Kodi
5. Once you have succesfully authenticated, the initial sync will start. Be patient, this can take a long time, depending on the size of your library, the power of your PMS server and your network speed.

This software is yet in a Beta version. You have been warned. It's very probable that you will need to fully resync and reset your setup on a regular basis.