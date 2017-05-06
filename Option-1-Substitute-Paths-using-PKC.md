# Option 1: Substitute Paths using PKC
## Setup of the Shares
This will work for about 90% of the users. If your media is accessible as follows, then this should work for you:
```
Local path to the media on your server (where the media lies):
    - Linux/Mac: `/volume/.../<movies, tv shows, music>`
    - Windows: `C:\...\<movies, tv shows, music>`

SMB path for the same folders to make media accessible via LAN:
    - Linux/Mac: `smb://myNAS/.../<movies, tv shows, music>`
    - Windows: `\\myNAS\...\<movies, tv shows, music>`
```

One working example setup:
* **Linux/Mac**: 
    * Plex movie categories: `/volume3/users/Patrick/media/movies` and `/volume3/data/media/kids`
        * `/volume3/users/Patrick/media`is shared as `smb://myNAS/plex-movies`. Thus these are both accessible under `smb://myNAS/plex-movies/movies` and `smb://myNAS/plex-movies/kids`
    * Plex tv shows categories: `/volume3/data/TV shows`
        * Directly shared as `smb://myNAS/shows`
    * Plex music categories: `/volume3/users/Patrick/My-Cool-Music/music`
        * Directly shared as `smb://myNAS/music`
* **Windows**:
    * Plex movie categories: `C:\users\Patrick\media\movies` and `C:\users\Patrick\media\kids`
        * `C:\users\Patrick\media` is shared as `\\myNAS\plex-movies`. Thus these are accessible under `\\myNAS\plex-movies\movies` and `\\myNAS\plex-movies\kids`
    * Plex tv shows categories: `E:\data\TV shows`
        * Directly shared as `\\myNAS\shows`
    * Plex music categories: `E:\My-Cool-Music\music`
        * Directly shared as `\\myNAS\music`

## Configure PKC
3. In the PKC Settings under `Customize Paths`, disable the first option `Plex UNC paths...` and enable the second option `Replace Plex paths...`. More settings will appear. 
4. Looking at the example above, enter the following:
    * **Linux/Mac**: 
        * Original Plex MOVIE path to replace: `/volume3/users/Patrick/media`
        * Replace Plex MOVIE with: `smb://myNAS/plex-movies`
        * Original Plex TV SHOWS path to replace: `/volume3/data/TV shows`
        * Replace Plex TV SHOWS with: `smb://myNAS/shows`
        * Original Plex MUSIC path to replace: `/volume3/users/Patrick/My-Cool-Music/music`
        * Replace Plex MUSIC with: `smb://myNAS/music`
    * **Windows**:
        * Original Plex MOVIE path to replace: `C:\users\Patrick\media`
        * Replace Plex MOVIE with: `smb://myNAS/plex-movies`
        * Original Plex TV SHOWS path to replace: `E:\data\TV shows`
        * Replace Plex TV SHOWS with: `smb://myNAS/shows`
        * Original Plex MUSIC path to replace: `E:\My-Cool-Music\music`
        * Replace Plex MUSIC with: `smb://myNAS/music`
5. In the PKC Settings under Sync Options, switch Playback Mode to `Native (Direct Paths)`
6. Under Advanced, trigger a resync with the yellow `Repair local database (force update all content)`. You're done!
