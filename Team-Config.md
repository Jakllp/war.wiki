## Team Config
| Config Value | Datatype | Description | Notes |
| ---- | ---- | ---- | ---- |
| flagmustbehome | Boolean | If true, enemy flag cannot be captured if your flag is out | none |
| flagreturn | [FlagReturn](https://github.com/Jakllp/war/wiki/Enums#flagreturn) | Defines where the flag must be returned to capture. Options: spawn, flag, or both | none |
| lifepool | Integer | Sets maximum team lives | none |
| maxscore | Integer | Sets the point limit for when a team will win | none |
| nohunger | Boolean | If true, player hunger will not decrease | none |
| playerloadoutasdefault | Boolean | If true, the default loadout will be the items the player brings into the zone | none |
| respawntimer | Integer | Time, in seconds, required to wait after each death | none |
| saturation | Integer | Set player saturation to this level after each death | none |
| spawnstyle | [TeamSpawnStyle](https://github.com/Jakllp/war/wiki/Enums#teamspawnstyle) | Sets the type spawn point. Options: small, big, flat, invisible | none |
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
| borderdrop | Boolean | If true, players can drop items near the border. Usually enabled to prevent duping | none |