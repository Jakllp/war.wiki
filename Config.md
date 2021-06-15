##Team Config##
| Config Value | Datatype | Description | Usage |
| ---- | ---- | ---- | ---- |
| Flag Must Be Home | Boolean | If true, enemy flag cannot be captured if your flag is out | example |
| Flag Return Destination | FlagReturn | Defines where the flag must be returned to capture\nOptions: spawn, flag, or both | example |
| Lifepool | Integer | Sets maximum team lives | example |
| Max Score | Integer | Sets the point limit for when a team will win | example |
| No Hunger | Boolean | If true, player hunger will not decrease | example |
| Player Loadout As Default | Boolean | If true, the default loadout will be the items the player brings into the zone | example |
| Respawn Time | Integer | Time, in seconds, required to wait after each death | example |
| Saturation | Integer | Set player saturation to this level after each death | example |
| Spawn Style | TeamSpawnStyle | Sets the type spawn point\nOptions: small, big, flat, invisible | example |
| Team Size | Integer | Maximum players that may play on a team | example |
| Team Difference | Integer | Maximum player difference between teams | example |
| Required Permission | String | Only allow players with a certain permission to join a team | example |
| XP Kill Meter | Boolean | Use the XP bar to count kills | example |
| Killstreak Rewards | Boolean | Reward players for kills based on war.yml configuration | example |
| Block Whitelist | String | Comma-separated list of blocks players may break or place, 'all' removes this limit | example |
| Place Blocks | Boolean | If true, players can place blocks | example |
| Apply Potion Effect | String | Give players a potion effect after each death, Format: EFFECT;DURATION;STRENGTH | example |
| Economy Reward | Double | Give the winning team this much money, requires Vault plugin | example |
| Drop Inventory | Boolean | If true, players will drop items on death | example |
| Drop Near Border | Boolean | If true, players can drop items near the border\nUsually enabled to prevent duping | example |

##War Config##
| Config Value | Datatype | Description | Usage |
| ---- | ---- | ---- | ---- |
| Build in zones only | Boolean | Allow building in zones only | example |
| Disable build message | Boolean | Silently prevent building outside zones | example |
| Disable PVP message | Boolean | Silently prevent PVP | example |
| Keep old zone versions | Boolean | If true, archive the warzone on each save | example |
| Max zones | Integer | Limit on number of zones that can be created | example |
| PVP in zones only | Boolean | If true, limits PVP to warzones | example |
| TNT in zones only | Boolean | If true, limits TNT to warzones | example |
| Reset speed | Integer | Number of blocks to reset per tick | example |
| Max size | Integer | Maximum volume of a warzone | example |
| Language | String | Preferred server language | example |
| Auto-join | String | Name of warzone to send players to upon join | example |
| TP warmup | Integer | Amount of seconds a player must wait after requesting a teleport | example |


##Warzone Config##
| Config Value | Datatype | Description | Usage |
| ---- | ---- | ---- | ---- |
| Auto-Assign | Boolean | If true, distributes players across teams | example |
| Team Helmets | Boolean | If true, players are given a team-colored hat | example |
| Death Notification | Boolean | If true, notify the zone when players are killed | example |
| Disable Zone | Boolean | If true, prevent players from joining the zone | example |
| Friendly Fire | Boolean | If true, players are allowed to injure teammates | example |
| Glass Walls | Boolean | If true, use magic glass walls to keep players in/out of zones | example |
| Insta-Break | Boolean | If true, players break blocks instantly\nUseful for Spleef gamemodes | example |
| Minimum Teams | Integer | Minimum number of active teams required to start the battle | example |
| Minimum Players | Integer | Minimum number of players required per team to start the battle | example |
| Monument Heal | Integer | Number of hearts given to players jumping on the monument | example |
| No Mobs | Boolean | If true, prevent mob spawning | example |
| No Drops | Boolean | If true, prevent players from dropping items | example |
| PVP | Boolean | If true, PVP is enabled\nUseful for Spleef gamemodes | example |
| Real Deaths | Boolean | If true, send players to the real Minecraft death screen | example |
| Reset on Empty | Boolean | If true, reset the zone when all players leave | example |
| Reset on Config Change | Boolean | If true, reset every time the zone config is modified | example |
| Reset on Load | Boolean | If true, reset warzone when the server starts | example |
| Reset on Unload | Boolean | If true, reset warzone when the server stops | example |
| Unbreakable Blocks | Boolean | If true, prevent block breaking | example |
| Gamemode | String | The gamemode that is played in | example |
| Join Mid-Battle | Boolean | If true, players are allowed to join during a battle | example |
| Auto-Join | Boolean | If true, bypass the zone lobby and auto-assign the player a team | example |
| Scoreboard Type | ScoreboardType | Type of scoreboard for this zone\nOptions: none, points, lifepool, top kills | example |
| Soup Healing | Boolean | If true, allow players to heal by consuming soup | example |
| Allow Ender Chests | Boolean | If true, ender chests are allowed\nEnder chests are usually blocked to prevent item duplication | example |
| Reset Blocks | Boolean | If true, reset warzone blocks each battle | example |
| Reset Blocks | Boolean | If true, only chests will be reset | example |
| Seeing Enemy Names | Boolean | If true, players can see enemy names | example |
| CapturePoint-Radius | Integer | Defines the Capture-Point-Radius | example |
| Capture Control Time | Integer | Time, in seconds, required to gain control of a capture point | example |
| Preparation Time | Integer | Time, in seconds, before players are allowed to fight | example |