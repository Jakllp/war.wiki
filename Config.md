## Team Config
| Config Value | Datatype | Description | Additional |
| ---- | ---- | ---- | ---- |
| flagmustbehome | Boolean | If true, enemy flag cannot be captured if your flag is out | none |
| flagreturn | FlagReturn | Defines where the flag must be returned to capture. Options: spawn, flag, or both | none |
| lifepool | Integer | Sets maximum team lives | none |
| maxscore | Integer | Sets the point limit for when a team will win | none |
| nohunger | Boolean | If true, player hunger will not decrease | none |
| playerloadoutasdefault | Boolean | If true, the default loadout will be the items the player brings into the zone | none |
| respawntimer | Integer | Time, in seconds, required to wait after each death | none |
| saturation | Integer | Set player saturation to this level after each death | none |
| spawnstyle | TeamSpawnStyle | Sets the type spawn point. Options: small, big, flat, invisible | none |
| teamsize | Integer | Maximum players that may play on a team | none |
| teamdifference | Integer | Maximum player difference between teams | none |
| permission | String | Only allow players with a certain permission to join a team | none |
| xpkillmeter | Boolean | Use the XP bar to count kills | none |
| killstreak | Boolean | Reward players for kills based on war.yml configuration | none |
| blockwhitelist | String | Comma-separated list of blocks players may break or place, 'all' removes this limit | none |
| placeblock | Boolean | If true, players can place blocks | none |
| applypotion | String | Give players a potion effect after each death, Format: EFFECT;DURATION;STRENGTH | none |
| ecoreward | Double | Give the winning team this much money, requires Vault plugin | none |
| inventorydrop | Boolean | If true, players will drop items on death | none |
| borderdro | Boolean | If true, players can drop items near the border. Usually enabled to prevent duping | none |


## War Config
| Config Value | Datatype | Description | Additional |
| ---- | ---- | ---- | ---- |
| buildinzonesonly | Boolean | Allow building in zones only | none |
| disablebuildmessage | Boolean | Silently prevent building outside zones | none |
| disablepvpmessage | Boolean | Silently prevent PVP | none |
| keepoldzoneversions | Boolean | If true, archive the warzone on each save | none |
| maxzones | Integer | Limit on number of zones that can be created | none |
| pvpinzonesonly | Boolean | If true, limits PVP to warzones | none |
| tntinzonesonly | Boolean | If true, limits TNT to warzones | none |
| resetspeed | Integer | Number of blocks to reset per tick | none |
| maxsize | Integer | Maximum volume of a warzone | none |
| language | String | Preferred server language | none |
| autojoin | String | Name of warzone to send players to upon join | none |
| tpwarmu | Integer | Amount of seconds a player must wait after requesting a teleport | none |


## Warzone Config
| Config Value | Datatype | Description | Additional |
| ---- | ---- | ---- | ---- |
| autoassign | Boolean | If true, distributes players across teams | none |
| blockheads | Boolean | If true, players are given a team-colored hat | none |
| deathmessages | Boolean | If true, notify the zone when players are killed | none |
| disabled | Boolean | If true, prevent players from joining the zone | none |
| friendlyfire | Boolean | If true, players are allowed to injure teammates | none |
| glasswalls | Boolean | If true, use magic glass walls to keep players in/out of zones | none |
| instabreak | Boolean | If true, players break blocks instantly. Useful for Spleef gamemodes | none |
| minteams | Integer | Minimum number of active teams required to start the battle | none |
| minplayers | Integer | Minimum number of players required per team to start the battle | none |
| monumentheal | Integer | Number of hearts given to players jumping on the monument | none |
| nocreatures | Boolean | If true, prevent mob spawning | none |
| nodrops | Boolean | If true, prevent players from dropping items | none |
| pvpinzone | Boolean | If true, PVP is enabled. Useful for Spleef gamemodes | none |
| realdeaths | Boolean | If true, send players to the real Minecraft death screen | none |
| resetonempty | Boolean | If true, reset the zone when all players leave | none |
| resetonconfigchange | Boolean | If true, reset every time the zone config is modified | none |
| resetonload | Boolean | If true, reset warzone when the server starts | none |
| resetonunload | Boolean | If true, reset warzone when the server stops | none |
| unbreakable | Boolean | If true, prevent block breaking | none |
| gamemod | String | The gamemode that is played in | none |
| joinmidbattle | Boolean | If true, players are allowed to join during a battle | none |
| autojoin | Boolean | If true, bypass the zone lobby and auto-assign the player a team | none |
| scoreboard | ScoreboardType | Type of scoreboard for this zone. Options: none, points, lifepool, top kills | none |
| souphealing | Boolean | If true, allow players to heal by consuming soup | none |
| allowender | Boolean | If true, ender chests are allowed. Ender chests are usually blocked to prevent item duplication | none |
| resetblocks | Boolean | If true, reset warzone blocks each battle | none |
| onlyresetchests | Boolean | If true, only chests will be reset | none |
| enemynames | Boolean | If true, players can see enemy names | none |
| cpradius | Integer | Defines the Capture-Point-Radius | none |
| capturepointtime | Integer | Time, in seconds, required to gain control of a capture point | none |
| preptim | Integer | Time, in seconds, before players are allowed to fight | none |