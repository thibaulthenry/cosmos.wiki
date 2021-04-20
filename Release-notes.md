![Cosmos Logo](https://gist.githubusercontent.com/thibaulthenry/f3c1a4c2b89f4540677a9cf43b0e357f/raw/c7666f1ddf44f69b184adbf13889c9115d06778d/cosmos_banner_3.svg "Cosmos Logo")

## Version 1.2.0 - API 7.3.0

Please welcome this major update of Cosmos designed for Minecraft `1.12.2` and Sponge API `7.3.0`.

###### For more information about plugin setup, commands and permissions, check out the **[official Wiki](https://github.com/thibaulthenry/cosmos/wiki)** which is full of details.

### /!\ Migration note /!\

Cosmos configuration file has been modified during this update.  
There is no breaking change but it appears that the file cannot be automatically updated without loosing contents like documentation.

Please follow these next steps to correctly update your configuration file:
* Make a copy of your current Cosmos configuration file.
* Delete the Cosmos configuration directory `/config/cosmos` with `cosmos.conf` file inside.
* Start your server to generate the new configuration directory and file.
* Shut down your server.
* Restore your configuration values from your previous copy **(make sure you are not updating while the server is running !)**.
* Restart your server one last time and check if your configuration file looks like **[this one in the Cosmos Wiki](https://github.com/thibaulthenry/cosmos/wiki/Configuration#-120)**.

### Bug Fixes

* Per-world feature did not use existing data from `playerdata` and `advancements` folder after activation. 

Now, when you toggle a feature on, Cosmos will look for existing data and copy them to the plugin's data folders.  
Data will be affected to the main world of your server, or to all worlds of the group your main world belongs to.  
This copy will only be effective if the player has no Cosmos data for the given feature and world. 

You can still decide to prevent this data recovery by setting the `<feature>-persist-on-activation` node to `false` in the configuration file.

### Bug Report

If you ever found a bug using the Cosmos plugin, feel free to report an issue on the appropriate section. 
**[[Issues]](https://github.com/thibaulthenry/cosmos/issues "Report a bug on the issues dashboard")**

### Support Cosmos

If you enjoy using Cosmos on your Minecraft server, do not hesitate to give a star on the **[Ore page](http://ore.spongepowered.org/Kazz96/Cosmos "Cosmos Ore Page")** and the **[Github repository](https://github.com/thibaulthenry/cosmos "Cosmos Github Repository")**, this will help the plugin to be better referenced. 

***

## Version 1.1.0 - API 7.3.0

Please welcome this major update of Cosmos designed for Minecraft `1.12.2` and Sponge API `7.3.0`.

###### For more information about plugin setup, commands and permissions, check out the **[official Wiki](https://github.com/thibaulthenry/cosmos/wiki)** which is full of details.

### /!\ Migration note /!\

Cosmos configuration file has been modified during this update.  
There is no breaking change but it appears that the file cannot be automatically updated without loosing contents like documentation.

Please follow these next steps to correctly update your configuration file:
* Make a copy of your current Cosmos configuration file.
* Delete the Cosmos configuration directory `/config/cosmos` with `cosmos.conf` file inside.
* Start your server to generate the new configuration directory and file.
* Shut down your server.
* Restore your configuration values from your previous copy **(make sure you are not updating while the server is running !)**.
* Restart your server one last time and check if your configuration file looks like **[this one in the Cosmos Wiki](https://github.com/thibaulthenry/cosmos/wiki/Configuration#-110)**.

### Features

* Per-world features can have groups of worlds that act for one.
* Per-world ender chests are supported.
* Players can bypass enabled per-world features _(recommended for admins)_.
* **(+)** Per World - Bypass command **[[Help]](https://github.com/thibaulthenry/cosmos/wiki/Commands#per-world-bypass "Command description on wiki")**
* **(+)** Per World - Group command **[[Help]](https://github.com/thibaulthenry/cosmos/wiki/Commands#per-world-group "Command description on wiki")**
* **(+)** Per World - Information command **[[Help]](https://github.com/thibaulthenry/cosmos/wiki/Commands#per-world-information "Command description on wiki")**
* **(+)** Per World - Toggle command **[[Help]](https://github.com/thibaulthenry/cosmos/wiki/Commands#per-world-toggle "Command description on wiki")**
* **(+)** Properties - Seed command **[[Help]](https://github.com/thibaulthenry/cosmos/wiki/Commands#properties-seed "Command description on wiki")**
* **(-)** Root - Per World command _(replaced by the toggle command)_ **[[Help]](https://github.com/thibaulthenry/cosmos/wiki/Commands#root-per-world "Command description on wiki")**

### Bug Fixes

* Per-world features failing to manage player deaths
* Some typos

### Bug Report

If you ever found a bug using the Cosmos plugin, feel free to report an issue on the appropriate section. 
**[[Issues]](https://github.com/thibaulthenry/cosmos/issues "Report a bug on the issues dashboard")**

### Support Cosmos

If you enjoy using Cosmos on your Minecraft server, do not hesitate to give a star on the **[Ore page](http://ore.spongepowered.org/Kazz96/Cosmos "Cosmos Ore Page")** and the **[Github repository](https://github.com/thibaulthenry/cosmos "Cosmos Github Repository")**, this will help the plugin to be better referenced. 

***


## Version 1.0.1 - API 7.3.0

Please welcome this minor update of Cosmos designed for Minecraft `1.12.2` and Sponge API `7.3.0`.

###### For more information about plugin setup, commands and permissions, check out the **[official Wiki](https://github.com/thibaulthenry/cosmos/wiki)** which is full of details.

### Features

* Properties - Enable structures command **[[Help]](https://github.com/thibaulthenry/cosmos/wiki/Commands#properties-enable-structures "Command description on wiki")**

### Bug Fixes

* Some typos

### Bug Report

If you ever found a bug using the Cosmos plugin, feel free to report an issue on the appropriate section. 
**[[Issues]](https://github.com/thibaulthenry/cosmos/issues "Report a bug on the issues dashboard")**

### Support Cosmos

If you enjoy using Cosmos on your Minecraft server, do not hesitate to give a star on the **[Ore page](http://ore.spongepowered.org/Kazz96/Cosmos "Cosmos Ore Page")** and the **[Github repository](https://github.com/thibaulthenry/cosmos "Cosmos Github Repository")**, this will help the plugin to be better referenced. 

***

## Version 1.0.0 - API 7.3.0

Please welcome the first version of Cosmos designed for Minecraft `1.12.2` and Sponge API `7.3.0`.  
To introduce the plugin, I will explore all the existing modules and also describe all the per-world features available.

###### For more information about plugin setup, commands and permissions, check out the **[official Wiki](https://github.com/thibaulthenry/cosmos/wiki)** which is full of details.

### Backup module

* Save backups for a world
* List all existing backups
* Restore a backup for a world
* Reset a world with a backup _(unload, restore, load in once)_
* Tag a backup to identify it easier
* Delete a backup  

### Border module

* Show the information about the border on a world
* Center the border on a world
* Set the diameter of the border on a world
* Set the damage amount of the border on a world _(damage per blocks per seconds)_
* Set the damage thresh of the border on a world _(distance outside the border before taking damage)_
* Set the warning distance of the border on a world _(causes the screen to be tinted red when the player is within the specified number of blocks from the world border)_
* Set the warning time of the border on a world _(causes the screen to be tinted red when a contracting world border reaches the player within the specified time)_
* Remove the border on a world 
* Operate the border on a world _(plus, minus, times and divide operators)_
* Transpose the border on a world _(from start diameter to end diameter during specified amount of time)_

### Properties module

* Allow command blocks on a world
* Set the difficulty on a world
* Set the game mode on a world _(**[see per-world features](https://github.com/thibaulthenry/cosmos/wiki/Configuration)**)_
* Set wether spawn generates on load on a world
* Set the generator type on a world
* Set hardcore mode on a world
* Set wether spawn keeps being loaded even without players on a world
* Set wether a world is automatically loaded on server start
* Toggle player versus player on a world
* Change world game rules on a world
* Set spawn position on a world

### Root module

* Show the help for all Cosmos commands `/cm help`
* Import an existing world folder
* Create a new world with custom settings
* Load / unload a world
* Enable / disable a world _(more information about **[world states](https://github.com/thibaulthenry/cosmos/wiki/World-States)**)_
* Show information about a world
* List all existing worlds _(including loaded, unloaded, disabled and exported worlds)_
* Copy a world
* Rename a world
* Delete a world
* Set the view distance on a world _(may drastically slow server with huge view distance)_
* Move one or many entities to specified coordinates
* Move one or many entities to another entity
* Send coordinate(s) of one or many entities to yourself or another player
* Toggle per-world functionnalities _(**[see per-world features](https://github.com/thibaulthenry/cosmos/wiki/Configuration)**)_
 
### Scoreboard module

Mostly a mirror of the vanilla scoreboard commands in Minecraft _1.12.2_.   
This module is only available if per-world scoreboards are enabled.  
Additionnal features like colors and json parsing can be used.

Vanilla scoreboard commands will be mapped to Cosmos ones if per-world scoreboards are enabled.

See more details in the **[scoreboard module section in the Wiki ](https://github.com/thibaulthenry/cosmos/wiki/Commands#scoreboard-objectives-module)**.

### Time module

* Show the time and the day number on a world
* Set the time to the nearest dawn, dusk, midday or midnight. _(may preserve the day number, -1, +0 or +1 at most)_
* Set the time on a world with a specified about of ticks. _(will not preserve the day number)_
* Set the time to the next day at dusk.
* Toggle realtime on a world _(day light cycle will be synchronized with local server time)_
* Ignore player sleeping on a world _(time will not skip to the next day when players sleep in bed)_

### Weather module

* Forecast the current weather on a world
* Set sunny weather on a world
* Set rainy weather on a world
* Set stormy weather on a world

### Per-world features

* Advancements
* Chats
* Command blocks
* Experiences
* Game modes
* Healths
* Hungers
* Inventories
* Scoreboards
* Tab lists

More information about **[per-world features](https://github.com/thibaulthenry/cosmos/wiki/Configuration)**