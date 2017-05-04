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

|                        |                                    Direct Paths                                    |                                   Addon Paths (default)                                   |
|------------------------|------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| Setup and installation | Complicated                                                                        | Easy, works out-of-the-box                                                                |
| Compatibility          | Maximum compatibility:hopefully all Kodi addons work                               | Limited compatibility: chances are that a specific Kodi addon will not work               |
| Speed                  | Kodi starts playing almost instantly                                               | Kodi needs time to start the stream, **except** if you enabled Direct Play                |
| Plex trailers          | No PlexPass trailers possible before a new movie                                   | PlexPass trailers can be played before a new movie                                        |
| Metadata               | More metadata available for 3rd party plugins because Kodi knows filename and path | The exact filename and path remains unknown to Kodi, **except** if you enable Direct Play |
| Transcoding            | Transcoding is not possible                                                        | You can choose to transcode                                                               |
| Plex Server            | PMS needs a static IP                                                              | PMS does not need a static, permanent IP                                                  |


### Troubleshooting

* Try to access your media from another PC in the same LAN using either `\\myNas\movies` or `smb://myNas/movies`. If that does not work, there is no way Kodi/PKC could access the media