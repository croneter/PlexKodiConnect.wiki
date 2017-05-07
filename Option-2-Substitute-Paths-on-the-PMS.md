This will work for every setup, as you will change to media locations Plex points to to network paths. You will **not** have to physically move your media files!

## Set-up the Plex Media Server using Plex Web
3. Make tripple sure that all your [media is accessible to Kodi](Set-up-Direct-Paths)
4. For each of your Plex libraries, note the new network path. Our example Plex library here:
    * **Linux/Mac Server**:
        * Library _My Movies_ is accessible under `smb://myNas/movies`
    * **Windows Server**:
        * Library _My Movies_ is accessible under `\\myNas\movies` 
5. For each Plex library, start following the [_Moving Content to a new Location_ guide by Plex](https://support.plex.tv/hc/en-us/articles/201154537-Move-Media-Content-to-a-New-Location) to the letter. You do **not** have to physically move your files, just point Plex to the network path!
6. In step _Edit Your Libraries_, use the following new path for the library:
    * **Linux/Mac Server**:
        * `smb://myNas/movies`
    * **Windows Server**:
        * `\\myNas\movies` 
7. Do this for every Plex library accordingly

## Set-up PKC
8. In the PKC Settings under _Sync Options_, switch the _Playback Mode_to _Native (Direct Paths)_
9. Under _Customize Paths_, set the following options:
    * **Linux/Mac Server**:
        * Disable _Plex UNC paths..._
        * Disable _Replace Plex paths..._
    * **Windows Server**:
        * Enable _Plex UNC paths..._
        * Disable _Replace Plex paths..._
10. Restart Kodi to enable the new settings!
11. Under _Advanced_, trigger a resync with the yellow _Repair local database (force update all content)_
12. Restart Kodi just to be on the safe side

You're done! If you messed up, Kodi playback will fail with an error message that is unfortunately unrelated to PKC.
