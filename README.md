# Table Imp – extensions and picture styles

The extensions [Table Imp](https://github.com/Ga-Re/Table-Imp) offers in **Marketplace → Extensions**.

| Extension | What it does |
|---|---|
| 3D dice | Rolls real dice over the map or in the dice tray; what lies on top is the result. |
| Light | LED strips on an ESP32 with WLED follow the game: moods, battle, weather, hits, and the seat of whoever's turn it is. Needs Table Imp 0.1.6. |

`index.json` lists them for the app. Every `.timp` is signed; Table Imp checks the signature when installing and before every start
and accepts nothing else. Install them in the app, or download a file and drop it into the window.

The files here are made by a script. They need a version of Table Imp with the area "Extensions" in the marketplace.

## Picture styles

`art/` holds the styles of **Marketplace → Picture styles**: pictures in one drawing style for campaigns, compendium, wiki and tokens, used wherever
you have no picture of your own.

| Style | Pictures so far |
|---|---|
| Painted | 16 theme pictures |
| Wood engraving | 16 theme pictures, 69 compendium pictures (classes, species, conditions, feats, backgrounds) |

More pictures follow with updates. `art/index.json` lists the styles with size and SHA-256; the app checks both after a download. Every style also
brings a description for picture AIs and a folder `references` with finished pictures to give along, so that you can make matching pictures yourself. The pictures were made with AI tools.
