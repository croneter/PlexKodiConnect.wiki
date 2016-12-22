Due to the fact that PlexKodiConnect is tightly linked to your Kodi video and music databases, playlists and videonodes, uninstalling PKC completely is a bit more complicated than simply removing the add-on from within Kodi.

Here the steps to completely remove PKC from your system:

1. In Kodi, navigate to Settings, Add-ons then the PlexKodiConnect repository (or All Add-ons). Uninstall all 3 PKC add-ons. 
2. Shutdown Kodi and navigate to your [Kodi userdata folder](http://kodi.wiki/view/userdata)
    * Android: `Android/data/org.xbmc.kodi/files/.kodi/userdata/`
    * iOS: `/private/var/mobile/Library/Preferences/Kodi/userdata/`
    * LibreELEC/OpenELEC: `/storage/.kodi/userdata/`
    * Linux: `~/.kodi/userdata/`
    * Mac: `/Users/<your_user_name>/Library/Application Support/Kodi/userdata/`
    * Windows: Start - type `%APPDATA%\kodi\userdata` - press <Enter>
3. In the userdata folder, navigate to `addon_data`. Delete the folders `plugin.video.plexkodiconnect`, `plugin.video.plexkodiconnect.movies`, `plugin.video.plexkodiconnect.tvshows`, 
4. In the userdata folder, navigate to `Database`. Delete all files located in that folder
5. In the userdata folder, navigate to `library`. Delete all files located in that folder
6. In the userdata folder, navigate to `Playlists`. In each subfolder, delete every file starting with `Plex` (or if you did not have your own playlists, simply delete all subfolders). 
7. In the userdata folder, navigate to `Thumbnails`. Delete all the subfolders
8. In the userdata folder, delete `sources.xml`
9. If you have additional Kodi users/profile in use also connected to PKC/Plex, navigate to `profiles` and then that profiles name. Repeat steps 3 to 8