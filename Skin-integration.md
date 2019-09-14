##### Table of Contents  
* [Variables](#variables)
* [Home menu](#home)
  * [Example](#homeexample)
* [Widgets](#widget)
  * [Example](#widgetexample)
* [Categories](#index)
  * [Example](#indexexample)
* [Functions / Other](#functions)
  * [Switch user](#switchuser)
  * [Manual sync](#manualsync)
  * [Addon settings](#addonsettings)
  * [Total nodes](#totalnodes)
  * [Playlists](#playlists)
  * [Plugins](#plugins)

## Variables

| Variable | Type  | Meaning
| :-------------: | :-------------: | :-------------: | 
| Plex.nodes.total | window property, integer, 0-n | Total number of Plex sections |
| [ID]      | integer, 0-n | id of a certain Plex section. Sections are continuously numbered starting with zero. n corresponds to ```(Plex.nodes.total - 1)``` |
| [NODE] | string | Name of the widget / Plex node, e.g. `ondeck`. [See here for a complete list for both movies and tv shows](https://github.com/croneter/PlexKodiConnect/blob/master/resources/lib/library_sync/nodes.py) - use the `node_type`. |
| Plex.nodes.[ID].title | window property, string | Title / label of the node |
| Plex.nodes.[ID].path | window property, string | Path for Kodi to this node |
| Plex.nodes.[ID].type | window property, string | Type of items of this node, e.g. `movies`, `tvshows`, `seasons`, `episodes` |

You need to supply ```[ID]``` and ```[NODE]```, the rest will be supplied by PKC. Get a window property ```variable``` via 
```
Window(Home).Property(variable)
```


## Home menu <a name="home"></a>
```
<control type="list">
   ...

   <content>
      <item>
         <label>$INFO[Window(Home).Property(Plex.nodes.[ID].title)]</label>
         <onclick>$INFO[Window(Home).Property(Plex.nodes.[ID].path)]</onclick>
         <property name="type">INFO[Window(Home).Property(Plex.nodes.[ID].type)]</property>
      </item>
   </content>

</control>
```
```ID: 0-20```

Example: <a name="homeexample"></a>
```
      <item>
         <label>$INFO[Window(Home).Property(Plex.nodes.0.title)]</label>
         <onclick>$INFO[Window(Home).Property(Plex.nodes.0.path)]</onclick>
         <property name="type">INFO[Window(Home).Property(Plex.nodes.0.type)]</property>
      </item>
```


## Widgets <a name="widget"></a>
```
<control type="list">
   ...

   <content target="videos" limit="30">$INFO[Window(Home).Property(Plex.nodes.[ID].[NODE].content)]</content>
</control>
```
```ID: 0-20, NODE: ondeck, recent, recommended, genres, lastplayed, random, sets, all```

Example: <a name="widgetexample"></a>
```
<control type="list">
   ...

   <content target="videos" limit="30">$INFO[Window(Home).Property(Plex.nodes.0.recent.content)]</content>
</control>
```
## Categories / Index<a name="index"></a>
```
<control type="list">
   ...

   <content>$INFO[Window(Home).Property(Plex.nodes.[ID].index)]</content>
</control>
```
```ID: 0-20```

Example: <a name="indexexample"></a>
```
<control type="list">
   ...

   <content>$INFO[Window(Home).Property(Plex.nodes.0.index)]</content>
</control>
```

## Functions / Other <a name="functions"></a>
Switch user: <a name="switchuser"></a>
```
<onclick>RunPlugin(plugin://plugin.video.plexkodiconnect/?mode=switchuser)</onclick>
```

Manual sync: <a name="manualsync"></a>
```
<onclick>RunPlugin(plugin://plugin.video.plexkodiconnect/?mode=manualsync)</onclick>
```

Addon settings: <a name="addonsettings"></a>
```
<onclick>Addon.OpenSettings(plugin.video.plexkodiconnect)</onclick>
```

Total nodes: <a name="totalnodes"></a>
```
$INFO[Window(Home).Property(Plex.nodes.total)]
```

Playlists: <a name="playlists"></a>
```
<item>
   <label>Playlists</label>
   <onclick>ActivateWindow(Videos,&quot;plugin://plugin.video.plexkodiconnect/?key=%2fplaylists%2fall%3ftype%3d15%26sort%3dlastViewedAt%3adesc&amp;mode=browseplex&amp;plex_type=playlist&quot;,return)</onclick>
</item>

Widget:
<content>plugin://plugin.video.plexkodiconnect/?key=%2fplaylists%2fall%3ftype%3d15%26sort%3dlastViewedAt%3adesc&amp;mode=browseplex&amp;plex_type=playlist</content>
```

Plugins: <a name="plugins"></a>
```
<item>
   <label>Plugins</label>
   <onclick>ActivateWindow(Videos,&quot;plugin://plugin.video.plexkodiconnect/?mode=channels&quot;,return)</onclick>
</item>

Widget:
<content>plugin://plugin.video.plexkodiconnect/?mode=channels</content>
```
