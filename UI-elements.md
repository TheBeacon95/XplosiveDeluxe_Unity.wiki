# Game setup screen
The game setup screen is the first screen shown when the game is started. It allows the players to chose their game mode and set it up. Each game mode has their own set of settings. The settings are described in [[Game Modes]].
The setup screen also allows the players to setup the number of participating players. Each participating player may chose their character and change their input keys.

## Game mode selection
## Player selection
The setup screen displays four sprite selection panels. These can be used to select the character of each player. The characters only differ in appearance. If no character was chosen, this player does not participate. Each game mode defines the minimum and maximum number of players. These players do not need to be in order (player one does not need to participate).

After chosing a character, the player may change their input keys. Each player has a set of default input keys. These cannot be overridden. However, a player may set and save a new one. This set of input keys is not bound to that player and can be used for any other player.

# Game screen
The game screen is made up of 2 parts. The [arena](#Arena) and the [HUD](#HUD).
The arena is where the actual game takes place and the HUD displays information useful to the players. 

## Arena
The Arena is a 17 x 13 blocks rectangle whithin which the game is nested. Each player, monster, block and item within this space can be interacted with.

## HUD
The HUD (Head Up Display) is constantly visible on the right side of the screen. It does not obstruct part of the level. It is made up of four equally sized segments for each of the four possible players. 

### Segments
The HUD displays all players within a segment. Each segment is made up of a border a field for the character and a field for the status. (Insert Markup "Segment" here). The segments may show more than what is described here depending on the [[game mode|Game Modes]]

#### Border
The border is coloured in the color of the corresponding player. The color of inactive players is gray. Dead players retain their color.

#### Character field
The character field shows the icon of the character the player chose. If the player died the field shows the death symbol.

#### Status field
The status field displays the bomb count, the bomb strength and a logo of the current status effect of the player (e.g fire-power, nausea, shield, etc.). This portion of the status field is empty if the player has no current status effect.