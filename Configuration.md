![Cosmos Logo](https://gist.githubusercontent.com/thibaulthenry/f3c1a4c2b89f4540677a9cf43b0e357f/raw/c7666f1ddf44f69b184adbf13889c9115d06778d/cosmos_banner_3.svg "Cosmos Logo")

Cosmos is a lightweight plugin as its configuration, made up of a single file.
 
To configure Cosmos, open the config folder of your Sponge server and edit the `cosmos.conf` file inside.

```java
perworld {
    advancements=false
    chats=false
    commandblocks=false
    experiences=false
    gamemodes=false
    healths=false
    hungers=false
    inventories=false
    scoreboards=false
    tablists=false
}

time {
    realtime=true
    realtimesmoothupdate=true
    realtimeworlds=[]
    ignoreplayerssleeping=true
    ignoreplayerssleepingworlds=[]
}
```

___

### Per world

#### Advancements 

By setting this field to `true`, players advancements will be different on each world.

#### Chats 

By setting this field to `true`, players will only see messages from players on the same world

#### Command blocks 

By setting this field to `true`, you will be able to enable or disable command blocks on each world.

#### Experiences

By setting this field to `true`, players experience bars will be different on each world.

#### Game modes 

By setting this field to `true`, you will be able to set a specific game mode on each world.

#### Healths

By setting this field to `true`, players health bars will be different on each world.

#### Hungers 

By setting this field to `true`, players hunger bars will be different on each world.

#### Inventories 

By setting this field to `true`, players inventories will be different on each world.

#### Scoreboards 

By setting this field to `true`, you will have access to a different scoreboard on each world.

#### Tab lists 

By setting this field to `true`, players will only see a tab list with players currently on the same world.

___

### Time

#### Real time 

By setting this field to `true`, you will be able to set real time management on selected worlds.

#### Real time smooth update 

By setting this field to `true`, sky position will be updated 24000 times a day (24 hours) on real time worlds. Otherwise, sky position is updated every minute (1440 times a day).

#### Real time worlds

List of the real time worlds saved in config, which means real time will stay enabled on server restarts. 

#### Ignore players sleeping

By setting this field to `true`, you will be able to ignore players sleeping on selected worlds

#### Ignore players sleeping worlds

List of the worlds saved in config and ignoring players sleeping. It means that players sleeping will remain ignored on server restarts. 




