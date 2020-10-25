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

+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
|                       | Permission                                       | Suggested role | Description                                 |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| border                | cosmos.commands.border.center                    | admin          | Allow center command usage                  |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| border                | cosmos.commands.border.damageamount              | admin          | Allow damage-amount command usage           |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| border                | cosmos.commands.border.damagethreshold           | admin          | Allow damage-threshold command usage        |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| border                | cosmos.commands.border.information               | admin          | Allow information command usage             |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| border                | cosmos.commands.border.operate                   | admin          | Allow operate command usage                 |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| border                | cosmos.commands.border.remove                    | admin          | Allow remove command usage                  |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| border                | cosmos.commands.border.size                      | admin          | Allow size command usage                    |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| border                | cosmos.commands.border.transpose                 | admin          | Allow transpose command usage               |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| border                | cosmos.commands.border.warningdistance           | admin          | Allow warning-distance command usage        |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| border                | cosmos.commands.border.warningtime               | admin          | Allow warning-time command usage            |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| properties            | cosmos.commands.properties.allowcommandblocks    | admin          | Allow allow-command-blocks command usage    |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| properties            | cosmos.commands.properties.difficulty            | admin          | Allow difficulty command usage              |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| properties            | cosmos.commands.properties.gamemode              | admin          | Allow game-mode command usage               |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| properties            | cosmos.commands.properties.generatespawnonload   | admin          | Allow generate-spawn-on-load command usage  |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| properties            | cosmos.commands.properties.generatortype         | admin          | Allow generator-type command usage          |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| properties            | cosmos.commands.properties.hardcore              | admin          | Allow hardcore command usage                |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| properties            | cosmos.commands.properties.keepspawnloaded       | admin          | Allow keep-spawn-loaded command usage       |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| properties            | cosmos.commands.properties.loadonstartup         | admin          | Allow load-on-startup command usage         |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| properties            | cosmos.commands.properties.pvp                   | admin          | Allow pvp command usage                     |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| properties            | cosmos.commands.properties.rules                 | admin          | Allow rules command usage                   |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| properties            | cosmos.commands.properties.spawnposition         | admin          | Allow spawn-position command usage          |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.backup                      | admin          | Allow backup command usage                  |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.delete                      | admin          | Allow delete command usage                  |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.disable                     | admin          | Allow disable command usage                 |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.duplicate                   | admin          | Allow duplicate command usage               |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.enable                      | admin          | Allow enable command usage                  |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.help                        | user           | Allow help command usage                    |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.import                      | admin          | Allow import command usage                  |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.list                        | admin          | Allow list command usage                    |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.load                        | admin          | Allow load command usage                    |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.move                        | admin          | Allow move command usage                    |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.moveto                      | admin          | Allow move-to command usage                 |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.new                         | admin          | Allow new command usage                     |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.perworld                    | admin          | Allow perworld command usage                |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.position                    | admin          | Allow position command usage                |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.rename                      | admin          | Allow rename command usage                  |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.reset                       | admin          | Allow reset command usage                   |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.restore                     | admin          | Allow restore command usage                 |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.unload                      | admin          | Allow unload command usage                  |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| root                  | cosmos.commands.root.viewdistance                | admin          | Allow view-distance command usage           |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.objectives | cosmos.commands.scoreboard.objectives.add        | admin          | Allow add command usage                     |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.objectives | cosmos.commands.scoreboard.objectives.list       | admin          | Allow list command usage                    |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.objectives | cosmos.commands.scoreboard.objectives.modify     | admin          | Allow modify command usage                  |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.objectives | cosmos.commands.scoreboard.objectives.remove     | admin          | Allow remove command usage                  |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.objectives | cosmos.commands.scoreboard.objectives.setdisplay | admin          | Allow set-display command usage             |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.players    | cosmos.commands.scoreboard.players.add           | admin          | Allow add command usage                     |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.players    | cosmos.commands.scoreboard.players.get           | admin          | Allow get command usage                     |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.players    | cosmos.commands.scoreboard.players.list          | admin          | Allow list command usage                    |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.players    | cosmos.commands.scoreboard.players.operation     | admin          | Allow operation command usage               |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.players    | cosmos.commands.scoreboard.players.random        | admin          | Allow random command usage                  |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.players    | cosmos.commands.scoreboard.players.remove        | admin          | Allow remove command usage                  |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.players    | cosmos.commands.scoreboard.players.reset         | admin          | Allow reset command usage                   |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.players    | cosmos.commands.scoreboard.players.set           | admin          | Allow set command usage                     |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.players    | cosmos.commands.scoreboard.players.test          | admin          | Allow test command usage                    |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.teams      | cosmos.commands.scoreboard.teams.add             | admin          | Allow add command usage                     |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.teams      | cosmos.commands.scoreboard.teams.empty           | admin          | Allow empty command usage                   |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.teams      | cosmos.commands.scoreboard.teams.join            | admin          | Allow join command usage                    |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.teams      | cosmos.commands.scoreboard.teams.leave           | admin          | Allow leave command usage                   |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.teams      | cosmos.commands.scoreboard.teams.list            | admin          | Allow list command usage                    |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.teams      | cosmos.commands.scoreboard.teams.option          | admin          | Allow option command usage                  |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| scoreboard.teams      | cosmos.commands.scoreboard.teams.remove          | admin          | Allow remove command usage                  |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| time                  | cosmos.commands.time.calendar                    | user           | Allow calendar command usage                |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| time                  | cosmos.commands.time.day                         | admin          | Allow day command usage                     |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| time                  | cosmos.commands.time.ignoreplayerssleeping       | admin          | Allow ignore-players-sleeping command usage |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| time                  | cosmos.commands.time.midday                      | admin          | Allow midday command usage                  |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| time                  | cosmos.commands.time.midnight                    | admin          | Allow midnight command usage                |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| time                  | cosmos.commands.time.night                       | admin          | Allow night command usage                   |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| time                  | cosmos.commands.time.realtime                    | admin          | Allow real-time command usage               |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| time                  | cosmos.commands.time.set                         | admin          | Allow set command usage                     |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| time                  | cosmos.commands.time.tomorrow                    | admin          | Allow tomorrow command usage                |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| weather               | cosmos.commands.weather.forecast                 | admin          | Allow forecast command usage                |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| weather               | cosmos.commands.weather.rain                     | admin          | Allow rain command usage                    |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| weather               | cosmos.commands.weather.sun                      | admin          | Allow sun command usage                     |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+
| weather               | cosmos.commands.weather.thunder                  | admin          | Allow thunder command usage                 |
+-----------------------+--------------------------------------------------+----------------+---------------------------------------------+