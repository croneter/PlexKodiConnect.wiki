This will work for every setup, as you will change to media locations Plex points to to network paths. You will **not** have to physically move your media files!

3. Make tripple sure that all your [media is accessible to Kodi](Set-up-Direct-Paths)
4. For each of your Plex libraries, note the new network path, e.g.
    * **Linux/Mac**:
        * Library _My Movies_ is accessible under `smb://myNas/movies`
    * **Windows**:
        * Library _My Movies_ is accessible under `\\myNas\movies` 
5. For each Plex library, follow the [_Moving Content to a new Location_ guide by Plex](https://support.plex.tv/hc/en-us/articles/201154537-Move-Media-Content-to-a-New-Location) to the letter

* You need to **change your Plex Media Server setup and "re-link" your Plex items** from an old local path like `C:\Users\Dude\Documents\Movies\MyMovie.mkv` to the smb path that you just set-up.  and you won't have problems.

* On Windows, you will end up with shares like `\\myNas\movies`. No worries, tick _Replace Plex UNC paths \\\\myNas with smb://myNas_ in the PKC Settings under [Customize Paths](PKC-settings#customize-paths). PKC will then replace all the backslashes with slashes and add the smb piece.
```
Paths used by Plex on Windows
\\myNas\movies
\\myNas\movies\Kids
\\myNas\movies\Kids\Cartoons

PKC paths after toggling Replace Plex UNC paths
smb://myNas/movies
smb://myNas/movies/Kids
smb://myNas/movies/Kids/Cartoons
```

* If you have a more complicated setup, you can choose to even _Replace Plex paths with custom SMB paths_ in the PKC Settings under [Customize Paths](PKC-settings#customize-paths). You can do this for movies, tv shows and music separately. PKC will then search for your original path in order to replace it with the path you specified. It will also **replace any backslashes** with slashes automatically. You could also use this option to skip moving your Plex library to another folder.  

This is how it looks like on a Linux system:

```
Paths used by Plex
/volume1/myData/media/movies
/volume1/myData/media/movies/Kids
/volume1/myData/media/movies/Kids/Cartoons

PKC Settings
Original Plex Movie path to replace: /volume1/myData/media/movies
Replace Plex Movie with: smb://myNas/movie

PKC paths after replacement
smb://myNas/movie
smb://myNas/movie/Kids
smb://myNas/movie/Kids/Cartoons
```
On Windows, it would look very similar:

```
Paths used by Plex
C:\Users\Dude\myData\media\movies
C:\Users\Dude\myData\media\movies\Kids
C:\Users\Dude\myData\media\movies\Cartoons

PKC Settings
Original Plex Movie path to replace: C:\Users\Dude\myData\media\movies
Replace Plex Movie with: smb://myNas/movie

PKC paths after replacement
smb://myNas/movie
smb://myNas/movie/Kids
smb://myNas/movie/Kids/Cartoons
```

* If you have several e.g. movie libraries, move them to the same smb path. E.g.
```
smb://myNas/movies/Kids
smb://myNas/movies/Action
smb://myNas/movies/Cartoons
```

* You will probably need **credentials to connect** to your network share, a username and password. Go to Connection in the [PKC settings](PKC-settings#connection), then `Enter network credentials`. Beware:
    * Mind that everything is case sensitive.
    * Use only your server's hostname or IP **without** any paths, so e.g. `MyNas` and **not** `MyNas/movies`
    * Alternatively, use Kodi to navigate directly to your new smb share. Kodi will automatically ask you for credentials and you will see immediately whether you can connect. 

* Once your Plex libraries point to smb paths, choose **Native (direct paths)** as playback method in the [settings](PKC-settings#sync-options) under Sync Options

* You will need to do a full resync by going to Advanced - **Partial or full reset of Database and PKC** in the [settings](PKC-settings#advanced). 
  * Choose Yes if asked to reset the database
  * Choose Yes if asked to delete the cached artwork
  * Choose No if asked whether you want to completely reset the PKC plugin.
