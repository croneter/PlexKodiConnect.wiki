# Context:
Each time I try to enter an album, list, playlist… etc in the Music section of Kodi I got an error message

“Music Library needs to rescan tags from files. Would you like to scan now ? Yes / No”.

I tried to answer Yes or No. I tried reconfigure PKC with Add-on Path, Direct Path, reset config, restart install from scratch… nothing made this error message to disappear. Music plays fine but the error message is always present.

# Configuration:
* Kodi Beta 5 on macOS 10.12.6
* PKC 2.4.9
* Plex Media Server Version 1.13.9.5456-ecd600442 

# How to reproduce:
* delete ~/Library/Application Support/Kodi -> to be sure to run a fresh Kodi install
* Kodi: Install PKC repo from zip (1.0.2)
* Kodi: Install PKC (2.4.9)
* PKC: Register PKC with plex server
* PKC: Select Direct Path
* PKC: Transform UNC Library Path -> **Yes**
* PKC: Replace custom library path -> **No**
* PKC: Network Credential -> **No** (no need as using local direct path)
* PKC: Disable Plex Music Library -> **No**
* PKC: Fan art in background -> **Yes**
* PKC: Custom ratings -> **No**
* PKC: Fine tune PKC -> **No**
* PKC: Wait for Kodi restart
* PKC: Select Plex User
* PKC: Message: New Plex Music library detected, sorry but we need to restart -> **OK** (but sync already started)
* PKC: Wait sync to finish (Movies, TV Shows then music)
* Kodi: Exit Kodi Settings
* Kodi: Go to Kodi main menu (Movies: Ok, TV SHows: Ok)
* Kodi: Go to music -> Music or Music -> Albums -> Error message but title plays correctly.
* Kodi: Quit Kodi
* Kodi: Restart Kodi
* Kodi: Go to music -> Music or Music -> Albums -> Error message but title plays correctly.

# Attachments

[PKC Settings](https://discourse-cdn-sjc1.com/plex/uploads/default/original/3X/4/8/48cf1b146b5845aa653c4d7d5043bca3b3046098.zip)