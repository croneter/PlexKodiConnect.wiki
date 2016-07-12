# Welcome to PlexKodiConnect (PKC)

**Combine the best frontend media client Kodi with the best multimedia backend server: Plex**

This allows you to use all the native functionalities of Kodi while using your Plex server to manage your media. It's the best of both world and you will see a great boost in performance while using Kodi. You will experience ultra smooth navigation, beautiful UIs and be able to playback any file under the sun. So let's get started!

* How to get started: [Installation of PKC](Installation), and then you should [configure PKC on the first run](Configure-PKC-on-the-First-Run)
* Customize your Kodi homescreen and [break up your Plex libraries](Video-Nodes-and-Skins)
* Setup Kodi for [several users](Several-Plex-Users)
* Setup Kodi for [several Plex Media Servers](Multiple-Plex-Media-Servers)
* Do check the [Frequently Asked Questions (FAQ)](faq) to optimize your setup!


### Important links

* [Our forums at plex.tv](https://forums.plex.tv/discussion/210023/plexkodiconnect-let-kodi-talk-to-your-plex)
* How to get help and [how to report a problem/bug](How-to-Report-A-Bug)

### Languages

PKC supports the following languages (just set the [Kodi language accordingly](http://kodi.wiki/view/Settings/Appearance#International)):
* English
* German

### What is currently supported?

Currently these features are working:
* Movies and Home Videos
* TV Shows
* Pictures and Photos
* [Plex Watch Later / Plex It!](https://support.plex.tv/hc/en-us/sections/200211783-Plex-It-)
* Full sync at first run, then periodic delta syncs every 60min (customizable)
* Instant watched state/resume status sync: This is a 2-way synchronisation. Any watched state or resume status will be instantly (within seconds) reflected to or from Kodi and the server
* [Plex Companion](https://support.plex.tv/hc/en-us/sections/200276908-Plex-Companion): fling Plex media (or anything else) from other Plex devices to PlexKodiConnect
* Play directly from network paths (e.g. "\\\\server\\Plex\\movie.mkv" or "smb://server/Plex/movie.mkv") instead of slow HTTP (e.g. "192.168.1.1:32400"). You have to setup all your Plex libraries to point to such network paths. Do have a look at [the wiki here](https://github.com/croneter/PlexKodiConnect/wiki/Direct-Paths)
* [Plex Transcoding](https://support.plex.tv/hc/en-us/articles/200250377-Transcoding-Media)


### Important note about MySQL Database in Kodi

The addon is not and never will be compatible with the MySQL database replacement in Kodi. In fact, PlexKodiConnect takes over the point of having a MySQL database because it acts as a "man in the middle" for your entire media library.
