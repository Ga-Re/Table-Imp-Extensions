# Table Imp – extensions, picture styles and lists for the generators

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
| Painted | 16 theme pictures, 24 pictures for breaks, one for every kind of creature |
| Wood engraving | 16 theme pictures, 24 pictures for breaks, one for every kind of creature, 69 compendium pictures (classes, species, conditions, feats, backgrounds) |

More pictures follow with updates. `art/index.json` lists the styles with size and SHA-256; the app checks both after a download. Every style also
brings a description for picture AIs and a folder `references` with finished pictures to give along, so that you can make matching pictures yourself. The pictures were made with AI tools.

## Lists for the generators

`lists/` holds the packages of **Marketplace → Generator lists**: lists and whole generators for certain surroundings, in English and German. They need a
version of Table Imp with that area in the marketplace.

| Package | Generator | What is in it |
|---|---|---|
| Sea and harbour | Ship | sailors, ship names, cargo, secrets on board, harbour rumours |
| Underground and dungeons | Dungeon room | cave peoples, odd finds, sounds in the dark, traps |
| Court and intrigue | Noble house | houses, coats of arms, offices at court, secrets |
| Wilderness and travel | Place by the way | travellers, camps, weather signs, herbs |

They hold texts only. `lists/index.json` lists them with size and SHA-256; the app checks both after a download.
