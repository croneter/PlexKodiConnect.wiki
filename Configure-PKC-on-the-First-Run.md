# How to configure PKC on the first run

You may change any of these settings later. However, it might be necessary to resync your entire Plex library.

1. PKC first prompts you to log into **plex.tv**. This is mandatory if you have several Plex users, otherwise you can skip. If PKC needs credentials to connect to your PMS, it will automatically take you back to log into plex.tv
    * If PKC does not offer you a prompt and nothing happens after installation:
        - navigate to `Add-ons -> Video Addons -> PlexKodiConnect --> Settings`. Then choose `Choose Plex Server from a list` in the `Connection` section
        - You will have to check the other settings and whether they are to your liking (e.g. Music sync)
2. PKC lists all **Plex servers** that it could find in the local LAN and remote PMS outside your LAN (if you signed in to plex.tv). Pick yours. If your PMS is not listed, you may cancel. PKC will then take you to the settings where you can enter your PMS' IP address manually
3. PKC will ask you whether you want to use **Addon (Default)** or **Native (direct paths)**. See [Direct Paths](Direct-Paths-Explained) for further information and how to set it up. If you are unsure, pick Addon (Default)! If you change this setting later, you will need to resync your library.
4. PKC will ask whether you would like to disable **Plex Music**. If you choose Yes, no music at all will be synched to Kodi. If you choose to enable Plex Music, be aware that Kodi treats music differently and that there are [still some PKC issues](https://github.com/croneter/PlexKodiConnect/issues?utf8=%E2%9C%93&q=is%3Aissue%20music)
5. PKC will ask you whether you would like to download **additional fanart** from [Fanart.tv](https://fanart.tv) like CD art and banners (stuff Plex does not have). Be aware that enabling this will increase sync duration. Alternatively, you can use the Kodi plugin [Artwork Downloader](http://kodi.wiki/view/Add-on:Artwork_Downloader).
6. PKC will then take you to the [**PKC settings**](PKC-settings), if you want to make additional changes. In that case, you will need to restart Kodi manually.
7. Kodi will restart to apply the changes.
8. If you have several **Plex users**, PKC will ask you to pick one. See [how to set PKC for several users](Several-Plex-Users).
9. Once you have successfully authenticated, the initial sync will start. Be patient, this can take a long time depending on the size of your library, the power of your PMS server and your network speed.

### Plex Media Server "bug" leads to frequent and slow syncs
Currently, the Plex Media Server has an issue that leads to PKC needing to sync the entire library frequently, daily in my case. If you're unlucky (like me), the sync will take longer because the PMS will scan every single Plex item anew (which seems quite unnecessary). Keep your fingers crossed that Plex will fix this...

For more info, have a look at the [github issue](https://github.com/croneter/PlexKodiConnect/issues/135)

### Further tweaking and settings

Be sure to check out the following:
* [Kodi skins and Plex libraries](Video-Nodes-and-Skins); split your Plex libraries apart if they are jumbled together.
* Check [how to use several Plex users](Several-Plex-Users)
* Check [how to connect to several Plex Media Servers](Multiple-Plex-Media-Servers) almost simultaneously
* [PKC Settings](PKC-settings) for an explanation what the settings mean.