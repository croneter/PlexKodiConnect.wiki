# How to get started

This software is yet under development. It's probable that you will need to fully resync and reset your setup because of a  future PKC update.

### Requirements

* A [Plex Media Server](https://plex.tv/downloads) or access to a friend's PMS
* [Kodi](https://kodi.tv/) or a derivative like [Openelec](http://openelec.tv/) for the Raspberry Pi

### Use of Low-Power/Low-CPU devices (Raspberry Pi, CuBox)

If your low-power device crashes or becomes instable, go to the [PKC settings, Sync Options](PKC-settings#sync-options):
* Limit artwork cache threads: choose 5
* Limit download sync threads: choose 1

I personally use a Raspberry Pi 2 that works flawless with 25 artwork and 5 download threads.

### Compatibility

* It is advisable to uninstall everything else Plex-related first, e.g. **PlexBMC** and **PlexBMC Helper**.
* PKC is not yet compatible to the Kodi plugin **Video Extras**. Video Extras will cause videos to start randomly.
* Don't use PKC together with **Emby for Kodi**.
* PKC is not and never will be compatible to Kodi **MySQL databases**

### Installation from Repository (recommended)

This method allows an easier installation and - above all - automatic updates. 

1. Download the PlexKodiConnect Repository for Kodi from here   
[ ![Download](https://api.bintray.com/packages/croneter/PlexKodiConnect/PlexKodiConnect/images/download.svg) ](https://dl.bintray.com/croneter/PlexKodiConnect/bin/repository.plexkodiconnect/repository.plexkodiconnect-1.0.0.zip)
2. Follow this [guideline to install the file you just downloaded from Zip](http://kodi.wiki/view/HOW-TO:Install_add-ons_from_zip_files)
3. Navigate to Add-ons > Install from repository > PlexKodiConnect Addons.
The listing might not appear at first. Simply press "c" on your keyboard or open the context menu while your cursor is on PKC repository and select "Force Refresh"
4. Install PKC by entering the PlexKodiConnect repo and selecting Video Add-ons > PlexKodiConnect.
5. Configure PKC: keep reading and see below!!

### Manual Installation (not recommended)

You will **not** receive automatic updates of PlexKodiConnect.

1. Download the following Kodi plugin ZIP files and put them somewhere where you can access them from Kodi:
    * [plugin.video.plexkodiconnect.movies](https://github.com/croneter/plugin.video.plexkodiconnect.movies/releases)
    * [plugin.video.plexkodiconnect.tvshows](https://github.com/croneter/plugin.video.plexkodiconnect.tvshows/releases)
    * The main plugin [PlexKodiConnect](https://github.com/croneter/PlexKodiConnect/releases)
2. Open each ZIP file you downloaded and make sure that the folders they contain are named exactly like this:
    * plugin.video.plexkodiconnect.movies
    * plugin.video.plexkodiconnect.tvshows
    * plugin.video.plexkodiconnect
3. Follow this [guideline to install from Zip](http://kodi.wiki/view/HOW-TO:Install_add-ons_from_zip_files). Install the main plugin last!
4. Within a few seconds you should be prompted to log into plex.tv. If you are not prompted to log into plex.tv, try to restart Kodi

### How to configure PKC on the first run

You may change any of these settings later. However, it might be necessary to resync your entire Plex library.

1. PKC first prompts you to log into plex.tv. This is mandatory if you have several Plex users, otherwise you can skip. If PKC needs credentials to connect to your PMS, it will automatically take you back to log into plex.tv
2. PKC lists all Plex servers that it could find in the local LAN and remote PMS outside your LAN (if you signed in to plex.tv). Pick yours. If your PMS is not listed, you may cancel. PKC will then take you to the settings where you can enter your PMS' IP address manually
3. PKC will ask you whether you want to use **Addon (Default)** or **Native (direct paths)**. See [Direct Paths](Direct-Paths) for further information and how to set it up. If you are unsure, pick Addon (Default)!
4. PKC will ask whether you would like to disable Plex Music. If you choose Yes, no music at all will be synched to Kodi. If you choose to enable Plex Music, be aware that Kodi treats music differently and that there are [still some PKC issues](https://github.com/croneter/PlexKodiConnect/issues?utf8=%E2%9C%93&q=is%3Aissue%20music)
5. PKC will ask you whether you would like to download additional fanart from [Fanart.tv](https://fanart.tv) like CD art and banners (stuff Plex does not have). Be aware that enabling this will increase sync duration. Alternatively, you can use the Kodi plugin [Artwork Downloader](http://kodi.wiki/view/Add-on:Artwork_Downloader).
6. PKC will then take you to the settings, if you want to make additional changes. In that case, you will need to restart Kodi manually.
7. Kodi will restart to apply the changes.
8. If you have several Plex users, PKC will ask you to pick one.
9. Once you have successfully authenticated, the initial sync will start. Be patient, this can take a long time depending on the size of your library, the power of your PMS server and your network speed.

### Further tweaking and settings

Be sure to check out the following:
* [Kodi skins and Plex libraries](Video-Nodes-and-Skins); split your Plex libraries appart
* [PKC Settings](PKC-settings)