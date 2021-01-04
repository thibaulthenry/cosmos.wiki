![Cosmos Logo](https://gist.githubusercontent.com/thibaulthenry/f3c1a4c2b89f4540677a9cf43b0e357f/raw/c7666f1ddf44f69b184adbf13889c9115d06778d/cosmos_banner_3.svg "Cosmos Logo")

As Cosmos is a Sponge plugin, you will have to install a Minecraft server running on Sponge Vanilla or Sponge Forge, depending on your needs.

I highly recommend you to check you the [**Sponge's documentation**](https://docs.spongepowered.org/stable/en/server/index.html) for further information.

## Step 1 - Download Sponge : 

Go to the [**Sponge's downloads page**](https://www.spongepowered.org/downloads/) and choose between Vanilla and Forge. 

With Sponge Forge, you also have to download the Forge installer on **compatible version** _(click on the red button "Forge XXXX")_

## Step 2 - Start Sponge Server for the first time : 

### Sponge Vanilla

Once you've downloaded Sponge Vanilla, create a directory anywhere you want and put the jar file inside.

Jump inside this new directory and double-click on the jar file. You should see some new files generating.

### Sponge Forge

Once you've downloaded Sponge Forge and the Forge installer, create a directory anywhere you want and put both jar files inside.

Jump inside this new directory and double-click on the Forge installer. 

Select "_Install server_" option and then target the path of your freshly created directory.

Click "_OK_" and it will automatically downloads Forge and Minecraft servers.

After the jar files are fully downloaded, double-click on the Forge server. You should see some new files generating.

Put the Sponge server jar file on the **mods** directory which has been generated.

## Step 3 - Accept EULA

But the Minecraft server is not running yet. Indeed, you have to agree to [**EULA**](https://account.mojang.com/documents/minecraft_eula) (Minecraft end user license agreement (EULA)).

In doing so, open the **eula.txt** file and replace `eula=false` to `eula=true`. Save the file.

## Step 4 - Download & install Cosmos

Here we are, Cosmos. Download the plugin **[right here](https://ore.spongepowered.org/Kazz96/Cosmos/versions)**.

Be careful to select compatible version with your Sponge server.

File name pattern : `cosmos-<cosmos-version>-<sponge-version>.jar`.

Put Cosmos jar file into the **mods** directory which has been generated earlier.

## Step 5 - Create a launch script

Please refer to the Sponge documentation for this part 

[Creating a Launch Script](https://docs.spongepowered.org/stable/en/server/getting-started/launch-script.html)

## Step 6 - Finally start the server

Once you have created a launch script corresponding to your operating system, double-click on it to run your Minecraft server.

After few seconds, you'll be able to connect on it. 

In Minecraft, type localhost in server address field if you are running your server locally.


You can now freely use the Cosmos plugin to manage worlds and use its per-world features. 

Type `cm help` for all commands !