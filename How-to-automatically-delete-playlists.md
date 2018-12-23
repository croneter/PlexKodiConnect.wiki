# How to delete all playlists from both Plex and Kodi

If you've been testing PKC thoroughly, it's possible that you unintentionally put PKC in a state where it kept spawning playlists on both the Plex and Kodi side. Using Plex Web, you'll see potentially hundreds to thousands of playlists listed, all of them ending in a digit like `_15`.

## Step-by-step guide
1. Exit **EVERY** Kodi instance that has PKC up and running
2. For every Kodi instance with PKC, delete the `Database` folder in the [Kodi userdata folder](https://kodi.wiki/view/Userdata). Also do this for all the Kodi profiles in the `profiles` folder, if you're using different Kodi users
3. Also delete the `playlists` folder of the userdata folder and also do this for all profiles
4. Using Plex Web, navigate to a single movie or show's information page. Hit the three dots `...` at the top right, then `Show Information`, then `Show XML-file`. A new browser window opens
5. The URL of the new browser window will be something like this:
```
https://82-123-96-251.7923ljfse892382.plex.direct:34698/library/metadata/12345?checkFiles=1&includeExtras=1&includeBandwidths=1&X-Plex-Token=alkjb84klafj83
```
For the script below, you'll need to copy-paste the following information:
* PMS address: in the example above, `https://82-123-96-251.7923ljfse892382.plex.direct`
* PMS port: in the example above, `34698`
* Your PMS token (don't share that with anyone!!): the string directly after the `X-Plex-Token=`, in the example above `alkjb84klafj83`
6. Using Plex Web, navigate into the very first playlist that is listed. The browser window's URL will be something like this:
```
https://82-123-96-251.7923ljfse892382.plex.direct:34698/playlists/682194?<potentially-more-stuff>
```
* Copy the playlist ID from the URL, in the example above `682194`


Here is a Python script that will automatically delete these playlists from the PMS. 