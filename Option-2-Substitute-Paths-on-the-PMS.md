This will work for every setup, as you will change to media locations Plex points to to network paths. You will **not** have to physically move your media files!
```
Be aware that all paths are potentially case-sensitive, even when using Windows.
Make sure that all paths are exactly spelled as you created them.
```

## Set-up the Plex Media Server using Plex Web
3. Make tripple sure that all your [media is accessible to Kodi](Set-up-Direct-Paths)
    * **Windows Server**: Nothing special to consider
    * **Linux/Mac Server**:
        * All Plex libraries of a certain kind (movies [="Other Videos"], TV shows, music) need to be **accessible under the same network root path**
        * Simple example with **ONE** root path: `smb://myNas`:
            * Library _My Movies_ (Movie library) is accessible under `smb://myNas/movies`
            * Library _My Other Videos_ (Movie library) is accessible under `smb://myNas/videos`
            * Library _Kids Movies_ (Movie library) is accessible under `smb://myNas/kids`
            * Library _TV Shows_ (TV Shows library) is accessible under `smb://myNas/shows`
            * Library _Music_ (Music library) is accessible under `smb://myNas/music`
4. For each of your Plex libraries, note the new network path. Our example Plex library here:
    * **Windows Server**:
        * Library _My Movies_ is accessible under `\\myNas\movies`
        * Especially if you have a set-up with several Plex libraries per library kind (e.g. 2 movie libraries), use UNC Paths! Ex: `\\myNas\movies` instead of `C:\data\movies`!
    * **Linux/Mac Server**:
        * Library _My Movies_ (Movie library) is accessible under `smb://myNas/movies`
5. Unfortunately, Plex needs your network resources mounted on Linux and Mac:
    * **Windows Server**: skip this step
    * **Linux/Mac Server**:
        * Mount your SMB network resources above permanently. For Mac, [Plex offers a guide](https://support.plex.tv/hc/en-us/articles/201122318-Mounting-Network-Resources). For Ubuntu, [follow this tutorial](https://wiki.ubuntu.com/MountWindowsSharesPermanently).
            * Mount all Plex libraries of a certain kind to the **same** path!
            * In our example, simply mount `smb://myNas/` directly to e.g. `/media/myNas` and you're done
6. For each Plex library, start following the [_Moving Content to a new Location_ guide by Plex](https://support.plex.tv/hc/en-us/articles/201154537-Move-Media-Content-to-a-New-Location) to the letter. 
    * Skip the step _Copy Content to the New Location_
7. In step _Edit Your Libraries_, use the following new path for the library:
    * **Windows Server**:
        * `\\myNas\movies` 
    * **Linux/Mac Server**:
        * `/media/myNas/movies`
8. Do this for every Plex library accordingly

## Set-up PKC
9. In the PKC Settings under _Sync Options_, switch the _Playback Mode_ to _Native (Direct Paths)_
10. Under _Customize Paths_, set the following options:
    * **Windows Server**:
        * Enable _Plex UNC paths..._
        * Disable _Replace Plex paths..._

    * **Linux/Mac Server**:
        * Disable _Plex UNC paths..._
        * Enable _Replace Plex paths..._ and plug-in the original mount points to be replaced by the SMB paths. In our example:
            * _Original Plex MOVIE path to replace_: `/media/myNas/` (!!)
            * _Replace Plex MOVIE with_: `smb://myNas/` (!!)
        * Thus, `/media/myNas/<whatever>` will be turned into `smb://myNas/<whatever>` for ALL your libraries of a certain kind
    * **Windows Server / Linux clients (Shield TV etc.)**:
        * Double check your case sensitive paths **everywhere**
        * For scenarios where libraries are located on different servers/endpoints, please follow [This](https://kodi.wiki/view/Adding_video_sources) guide step 1-6 , to add credentials for each location.


11. Restart Kodi to enable the new settings!
12. Under _Advanced_, reset the Kodi databases with the red _Partial or full reset of Database and PKC_
13. Restart Kodi just to be on the safe side

You're done! If you messed up, Kodi playback will fail with an error message that is unfortunately unrelated to PKC.
