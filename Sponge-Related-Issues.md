![Cosmos Logo](https://gist.githubusercontent.com/thibaulthenry/f3c1a4c2b89f4540677a9cf43b0e357f/raw/c7666f1ddf44f69b184adbf13889c9115d06778d/cosmos_banner_3.svg "Cosmos Logo")

In this section, you will find out the all the issues identified and linked to Sponge :

* Scoreboard module:
  * About 30 objectives criteria are missing compared to the Minecraft Vanilla catalog. [API#2187](https://github.com/SpongePowered/SpongeAPI/issues/2187 "Linked issue")
  * Locked field is not implemented, making impossible to develop the mirror of **[enable](https://minecraft.gamepedia.com/Scoreboard#Players_commands)** command from Minecraft Vanilla. [API#2230](https://github.com/SpongePowered/SpongeAPI/issues/2230 "Linked issue")
  * Tags are not implemented, making impossible to develop the mirror of **[tag](https://minecraft.gamepedia.com/Scoreboard#Players_commands)** command from Minecraft Vanilla. [Common#3214](https://github.com/SpongePowered/Sponge/pull/3214 "Linked PR")
  * Teams colors do not show up as it would in Minecraft Vanilla. [Common#3198](https://github.com/SpongePowered/SpongeCommon/issues/3198 "Linked issue")

* Time module:
  * It is possible to enable `doDaylightCycle` game rule even if real time feature is activated, which makes the sky glitching. [Common#3201](https://github.com/SpongePowered/SpongeCommon/pull/3201 "Linked PR")

* Miscellaneous:
  * It's not possible to manage portal agents so Nether/End portal management is still not possible. [Common#3212](https://github.com/SpongePowered/Sponge/pull/3212 "Linked PR")

<br><br>
_Last update: 16th December 2020_