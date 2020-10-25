## What are permissions ?

Permissions are used to determine whether a player can or cannot do a specific action on your server. A permission is structured as case-insensitive string key which is separated in parts using the dot character : 

`<PluginID>.<MainGroup>.<Subgroup1>...`

Sponge provides a complete permission structure for Minecraft that you can use to allow player to use **[vanilla commands](https://docs.spongepowered.org/stable/en/server/spongineer/commands.html)**.

## Recommanded permissions plugin

Cosmos permission system has been fully tested and approved with **[Luckperms plugin](https://ore.spongepowered.org/Luck/LuckPerms])** which is the most used Sponge permission plugin.

However, Cosmos should be working fine with any permission plugins designed for Sponge.

## Sponge permissions behavior

Sponge has a quite different behavior for permissions than have Spigot, Paper... Indeed it provides implicit inheritance between differents parts that compose a single permission. 

For example, as `cosmos` permission contains every sub permissions in Cosmos structure (see [next section](https://github.com/thibaulthenry/cosmos/wiki/Permissions#cosmos-permissions-structure)), like `cosmos.commands` or `cosmos.modules`, giving this permission to a player will grant him full access to Cosmos plugin without having to use a wildcard like `cosmos.*`.

With Minecraft example, giving `minecraft.command` permission will allow player to use every vanilla commands because they all have this root part in permission.

## Cosmos permissions structure

_Click onto to extend_

<a href="https://gist.githubusercontent.com/thibaulthenry/88f1939129a858d496411bf3e1b4eee2/raw/c2dcf6e0370a2d49639536b4f8b485d3c89f7dca/CosmosPermissions.svg" target="_blank" title="Cosmos Permissions Graph">![Cosmos Permissions Graph](https://gist.githubusercontent.com/thibaulthenry/88f1939129a858d496411bf3e1b4eee2/raw/c2dcf6e0370a2d49639536b4f8b485d3c89f7dca/CosmosPermissions.svg "Cosmos Permissions Graph")</a>


## Permissions list

The following table contains all the permissions available in Cosmos

|     Module     |                    Permission                    | Suggested role |                           Description                           |
|:--------------:|:------------------------------------------------:|:--------------:|:---------------------------------------------------------------:|
| border         | cosmos.commands.border.center                    | admin          | Allow user to run the command border-center                     |
| border         | cosmos.commands.border.damageamount              | admin          | Allow user to run the command border-damage-amount              |
| border         | cosmos.commands.border.damagethreshold           | admin          | Allow user to run the command border-damage-threshold           |
| border         | cosmos.commands.border.information               | admin          | Allow user to run the command border-information                |
| border         | cosmos.commands.border.operate                   | admin          | Allow user to run the command border-operate                    |
| border         | cosmos.commands.border.remove                    | admin          | Allow user to run the command border-remove                     |
| border         | cosmos.commands.border.size                      | admin          | Allow user to run the command border-size                       |
| border         | cosmos.commands.border.transpose                 | admin          | Allow user to run the command border-transpose                  |
| border         | cosmos.commands.border.warningdistance           | admin          | Allow user to run the command border-warning-distance           |
| border         | cosmos.commands.border.warningtime               | admin          | Allow user to run the command border-warning-time               |
| help           | cosmos.commands.help.help                        | user           | Allow user to run the command help                              |
| management     | cosmos.commands.management.delete                | admin          | Allow user to run the command delete                            |
| management     | cosmos.commands.management.disable               | admin          | Allow user to run the command disable                           |
| management     | cosmos.commands.management.duplicate             | admin          | Allow user to run the command duplicate                         |
| management     | cosmos.commands.management.enable                | admin          | Allow user to run the command enable                            |
| management     | cosmos.commands.management.import                | admin          | Allow user to run the command import                            |
| management     | cosmos.commands.management.list                  | user           | Allow user to run the command list                              |
| management     | cosmos.commands.management.load                  | admin          | Allow user to run the command load                              |
| management     | cosmos.commands.management.new                   | admin          | Allow user to run the command new                               |
| management     | cosmos.commands.management.rename                | admin          | Allow user to run the command rename                            |
| management     | cosmos.commands.management.unload                | admin          | Allow user to run the command unload                            |
| management     | cosmos.commands.management.viewdistance          | admin          | Allow user to run the command view-distance                     |
| perworld       | cosmos.commands.perworld.perworld                | admin          | Allow user to run the command perworld                          |
| properties     | cosmos.commands.properties.allowcommandblocks    | admin          | Allow user to run the command properties-allow-command-blocks   |
| properties     | cosmos.commands.properties.difficulty            | admin          | Allow user to run the command properties-difficulty             |
| properties     | cosmos.commands.properties.gamemode              | admin          | Allow user to run the command properties-game-mode              |
| properties     | cosmos.commands.properties.generatespawnonload   | admin          | Allow user to run the command properties-generate-spawn-on-load |
| properties     | cosmos.commands.properties.generatortype         | admin          | Allow user to run the command properties-generator-type         |
| properties     | cosmos.commands.properties.hardcore              | admin          | Allow user to run the command properties-hardcore               |
| properties     | cosmos.commands.properties.keepspawnloaded       | admin          | Allow user to run the command properties-keep-spawn-loaded      |
| properties     | cosmos.commands.properties.loadonstartup         | admin          | Allow user to run the command properties-load-on-startup        |
| properties     | cosmos.commands.properties.pvp                   | admin          | Allow user to run the command properties-pvp                    |
| properties     | cosmos.commands.properties.rules                 | admin          | Allow user to run the command properties-rules                  |
| properties     | cosmos.commands.properties.spawnposition         | admin          | Allow user to run the command properties-spawn-position         |
| restoration    | cosmos.commands.restoration.backup               | admin          | Allow user to run the command backup                            |
| restoration    | cosmos.commands.restoration.reset                | admin          | Allow user to run the command reset                             |
| restoration    | cosmos.commands.restoration.restore              | admin          | Allow user to run the command restore                           |
| scoreboard     | cosmos.commands.scoreboard.objectives.add        | admin          | Allow user to run the command scoreboard-objectives-add         |
| scoreboard     | cosmos.commands.scoreboard.objectives.list       | admin          | Allow user to run the command scoreboard-objectives-list        |
| scoreboard     | cosmos.commands.scoreboard.objectives.modify     | admin          | Allow user to run the command scoreboard-objectives-modify      |
| scoreboard     | cosmos.commands.scoreboard.objectives.remove     | admin          | Allow user to run the command scoreboard-objectives-remove      |
| scoreboard     | cosmos.commands.scoreboard.objectives.setdisplay | admin          | Allow user to run the command scoreboard-objectives-set-display |
| scoreboard     | cosmos.commands.scoreboard.players.add           | admin          | Allow user to run the command scoreboard-players-add            |
| scoreboard     | cosmos.commands.scoreboard.players.get           | admin          | Allow user to run the command scoreboard-players-get            |
| scoreboard     | cosmos.commands.scoreboard.players.list          | admin          | Allow user to run the command scoreboard-players-list           |
| scoreboard     | cosmos.commands.scoreboard.players.operation     | admin          | Allow user to run the command scoreboard-players-operation      |
| scoreboard     | cosmos.commands.scoreboard.players.random        | admin          | Allow user to run the command scoreboard-players-random         |
| scoreboard     | cosmos.commands.scoreboard.players.remove        | admin          | Allow user to run the command scoreboard-players-remove         |
| scoreboard     | cosmos.commands.scoreboard.players.reset         | admin          | Allow user to run the command scoreboard-players-reset          |
| scoreboard     | cosmos.commands.scoreboard.players.set           | admin          | Allow user to run the command scoreboard-players-set            |
| scoreboard     | cosmos.commands.scoreboard.players.test          | admin          | Allow user to run the command scoreboard-players-test           |
| scoreboard     | cosmos.commands.scoreboard.teams.add             | admin          | Allow user to run the command scoreboard-teams-add              |
| scoreboard     | cosmos.commands.scoreboard.teams.empty           | admin          | Allow user to run the command scoreboard-teams-empty            |
| scoreboard     | cosmos.commands.scoreboard.teams.join            | admin          | Allow user to run the command scoreboard-teams-join             |
| scoreboard     | cosmos.commands.scoreboard.teams.leave           | admin          | Allow user to run the command scoreboard-teams-leave            |
| scoreboard     | cosmos.commands.scoreboard.teams.list            | admin          | Allow user to run the command scoreboard-teams-list             |
| scoreboard     | cosmos.commands.scoreboard.teams.option          | admin          | Allow user to run the command scoreboard-teams-option           |
| scoreboard     | cosmos.commands.scoreboard.teams.remove          | admin          | Allow user to run the command scoreboard-teams-remove           |
| time           | cosmos.commands.time.calendar                    | user           | Allow user to run the command time-calendar                     |
| time           | cosmos.commands.time.day                         | admin          | Allow user to run the command time-day                          |
| time           | cosmos.commands.time.ignoreplayerssleeping       | admin          | Allow user to run the command time-ignore-players-sleeping      |
| time           | cosmos.commands.time.midday                      | admin          | Allow user to run the command time-midday                       |
| time           | cosmos.commands.time.midnight                    | admin          | Allow user to run the command time-midnight                     |
| time           | cosmos.commands.time.night                       | admin          | Allow user to run the command time-night                        |
| time           | cosmos.commands.time.realtime                    | admin          | Allow user to run the command time-real-time                    |
| time           | cosmos.commands.time.set                         | admin          | Allow user to run the command time-set                          |
| time           | cosmos.commands.time.tomorrow                    | admin          | Allow user to run the command time-tomorrow                     |
| transportation | cosmos.commands.transportation.move              | admin          | Allow user to run the command move                              |
| transportation | cosmos.commands.transportation.moveto            | admin          | Allow user to run the command move-to                           |
| transportation | cosmos.commands.transportation.position          | admin          | Allow user to run the command position                          |
| weather        | cosmos.commands.weather.forecast                 | admin          | Allow user to run the command weather-forecast                  |
| weather        | cosmos.commands.weather.rain                     | admin          | Allow user to run the command weather-rain                      |
| weather        | cosmos.commands.weather.sun                      | admin          | Allow user to run the command weather-sun                       |
| weather        | cosmos.commands.weather.thunder                  | admin          | Allow user to run the command weather-thunder                   |