When first installing PKC, you are asked whether you would like to use **Addon (Default)** paths or **Native (Direct Paths)**. This option may be changed later in the [PKC settings](PKC-settings#sync-options).

* [**What are Direct Paths?**](Direct-Paths#what-are-direct-paths)
* [**Advantages and Disadvantages**](Direct-Paths#advantages-and-disadvantages)
* [**How-to set everything up**](Direct-Paths#how-to-set-everything-up)
* [**Troubleshooting**](Direct-Paths#troubleshooting)

### What are Direct Paths?

* If you choose to use **Direct Paths**, PKC will sync the Plex filename of a Plex item to Kodi, e.g. `smb://myNas/movies/myMovie.mkv`. If you play an item in Kodi, Kodi will instantly use that path.
* On the other hand, **Addon Paths** sync an URL to Kodi, e.g. `https://192.168.1.2:32400/library/metadata/1234`, where `1234` is the Plex id of your item.  
If you play an item in Kodi, PKC will first ask the Plex server for the item's metadata. It will then try to access the file directly using e.g. `smb://myNas/movies/myMovie.mkv` (Direct Play). If that does not work, PKC will fall back to Direct Streaming and will play your media from an URL like `https://192.168.1.2:32400/library/parts/9876.mkv`
* Direct Paths (and Direct Play) are independant of any Plex users you might be using
* Just to be clear - PKC **never** changes anything on your Plex Media Server!

### Advantages and Disadvantages

If you are unsure, choose Addon Paths!

|                        |                      Direct Paths                     |                Addon Paths (default)                 |
|------------------------|-------------------------------------------------------|------------------------------------------------------|
| Setup and installation | Complicated                                           | Easy, works out-of-the-box                           |
|------------------------|-------------------------------------------------------|------------------------------------------------------|
| Compatibility          | Maximum compatibility:hopefully all Kodi addons work  | Limited compatibility: chances are that a specific   |
|                        |                                                       | Kodi addon will not work                             |
|------------------------|-------------------------------------------------------|------------------------------------------------------|
| Speed                  | Kodi starts playing almost instantly                  | Kodi needs time to start the stream, **except** if   |
|                        |                                                       | you enabled Direct Play                              |
|------------------------|-------------------------------------------------------|------------------------------------------------------|
| Plex trailers          | No PlexPass trailers possible before a new movie      | PlexPass trailers can be played before a new movie   |
|------------------------|-------------------------------------------------------|------------------------------------------------------|
| Metadata               | More metadata available for 3rd party plugins because | The exact filename and path remains unknown to Kodi, |
|                        | Kodi knows filename and path                          | **except** if you enable Direct Play                 |
|------------------------|-------------------------------------------------------|------------------------------------------------------|
| Transcoding            | Transcoding is not possible                           | You can choose to transcode                          |
|------------------------|-------------------------------------------------------|------------------------------------------------------|
| Plex Server            | PMS needs a static IP                                 | PMS does not need a static, permanent IP             |


### How-to set everything up

* The Plex library paths all need to point to a directory that Kodi can access. It's best if you set-up an **smb shared directory** on the server where your media resides. See [here for Windows](http://kodi.wiki/view/SMB/Windows), [here for Mac](http://kodi.wiki/view/SMB/Mac) and [here for Linux](http://kodi.wiki/view/Samba)

* Move your Plex library from your old local path like `C:\Users\Dude\Documents\Movies` to the smb path that you just set-up. Follow [this Guide by Plex](https://support.plex.tv/hc/en-us/articles/201154537-Move-Media-Content-to-a-New-Location) to the letter and you won't have problems.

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

* You will probably need credentials to connect to your network share, a username and password. Go to Connection in the [settings](PKC-settings#connection), then **Enter network credentials**. Mind that everything is case sensitive!

* Once your Plex libraries point to smb paths, choose **Native (direct paths)** as playback method in the [settings](PKC-settings#sync-options) under Sync Options

* You will need to do a full resync by going to Advanced - **Partial or full reset of Database and PKC** in the [settings](PKC-settings#advanced). 
  * Choose Yes if asked to reset the database
  * Choose Yes if asked to delete the cached artwork
  * Choose No if asked whether you want to completely reset the PKC plugin.

### Troubleshooting

* Try to access your media from another PC in the same LAN using either `\\myNas\movies` or `smb://myNas/movies`. If that does not work, there is no way Kodi/PKC could access the media