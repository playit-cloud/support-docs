+++
title = "Setting up a tModLoader server on Windows"
tags = ["Terraria", "tModLoader", "guide", "windows"]
description_file = "descriptions/tmodloader-dedicated-server-windows.txt"
+++

## Install tModLoader

Install Terraria and keep Steam running for the client. Download **tModLoader.zip** from the [official tModLoader release](https://github.com/tModLoader/tModLoader/releases/tag/v2026.10.3.1). In File Explorer, right-click the ZIP, choose **Extract All**, and extract it to `D:\Servers\tModLoader`. Substitute your own folder in the paths below.

The client and server must use the same tModLoader release and matching mod versions. The tested example uses **tModLoader v2026.10.3.1**, based on **Terraria 1.4.4.9**, with **Magic Storage v0.7.0.11** and its required library, **absoluteAquarian Utilities (SerousCommonLib) v1.0.7**. Launch the tModLoader client when joining. Keep your existing Terraria worlds backed up before using them with mods.

The extracted folder contains `start-tModLoaderServer.bat` and `start-tModLoader.bat`. Launch the server with its included launcher so it can find its libraries and .NET runtime.

Run `start-tModLoaderServer.bat` once. When asked **Use steam server (y/n)**, enter `n`. Wait for **Choose World**, then close this initial server console before configuring it. The launcher may download .NET during its first start.

## Configure the server

Inside `D:\Servers\tModLoader`, create a `data` folder with `Mods` and `Worlds` folders inside it. Create `serverconfig-playit.txt` beside the launchers with:

```text
world=D:\Servers\tModLoader\data\Worlds\World.wld
autocreate=1
worldname=tModLoader via playit.gg
difficulty=0
maxplayers=8
port=7777
upnp=0
motd=Welcome to tModLoader via playit.gg
modpath=D:\Servers\tModLoader\data\Mods
```

Change both absolute paths if you installed elsewhere. For a private server, add `password=YourUniqueServerPassword` on its own line and choose a unique password.

In Notepad, choose **File → Save As**, set **Save as type** to **All files**, and save the file as `serverconfig-playit.txt` inside `D:\Servers\tModLoader`. In File Explorer, enable **View → Show → File name extensions** and check that the name ends in `.txt` once.

## Add mods

**Magic Storage** and **absoluteAquarian Utilities** are example mods for this guide. You can choose other mods for your server; see [Use other mods](#use-other-mods) below. Install your chosen mods and their required dependencies, and keep matching versions on the client and server.

To follow this example, install both mods below. Magic Storage adds a connected storage and crafting system and requires absoluteAquarian Utilities.

Download these two `.tmod` files from their authors' release pages:

* [MagicStorage.tmod — Magic Storage v0.7.0.11](https://github.com/blushiemagic/MagicStorage/releases/tag/v0.7.0.11)
* [SerousCommonLib.tmod — absoluteAquarian Utilities v1.0.7](https://github.com/absoluteAquarian/SerousCommonLib/releases/tag/v1.0.7)

On each release page, expand **Assets** and click the `.tmod` file. Keep the downloaded files as they are; do not extract them.

Copy both `.tmod` files into `D:\Servers\tModLoader\data\Mods`. In the same folder, create `enabled.json` with:

```json
[
  "MagicStorage",
  "SerousCommonLib"
]
```

In Notepad, choose **Save as type → All files** and name the file `enabled.json`. Check that it is not named `enabled.json.txt`.

Stop the server before changing its mods. For another mod pack, install its `.tmod` files and required dependencies, then update `enabled.json` with their internal names. Keep matching versions on the client and server.

## Start the server

Create `start-playit-server.bat` beside the included launchers:

```bat
@echo off
start-tModLoaderServer.bat -nosteam -config serverconfig-playit.txt -tmlsavedirectory data
```

In Notepad, choose **File → Save As**, set **Save as type** to **All files**, and save it as `start-playit-server.bat` inside `D:\Servers\tModLoader`. Check that it is not named `start-playit-server.bat.txt`.

Double-click `start-playit-server.bat`. The included launcher opens the dedicated server console. `-nosteam` selects direct-IP joining, and `-tmlsavedirectory data` keeps the server's data in the folder you created.

The first start creates a small Classic world. Wait for these messages before joining:

```text
Listening on port 7777
Type 'help' for a list of commands.
Server started
```

With the example pack, the loading messages should include **Magic Storage v0.7.0.11** and **absoluteAquarian Utilities (SerousCommonLib) v1.0.7**. If the server only loads tModLoader, check `modpath` and `Mods/enabled.json`.

## Prepare the client

Open `start-tModLoader.bat` from your extracted installation to launch the client. Keep Steam running. Use the same two `.tmod` files you downloaded for the server.

Choose **Workshop → Manage Mods → Open Mods Folders**. Open the folder for manually installed mods and copy `MagicStorage.tmod` and `SerousCommonLib.tmod` into it. The client has its own Mods folder, separate from the server's.

Restart the client and return to **Workshop → Manage Mods**. Enable **absoluteAquarian Utilities (SerousCommonLib)** and **Magic Storage**. If they already say **Enabled**, leave them enabled. Check that the versions are **1.0.7** and **0.7.0.11**, then click **Back** and let any mod reload finish.

{{< image src="post-img/tmodloader-client-mods.jpg" alt="Magic Storage and its required absoluteAquarian Utilities library enabled in the tModLoader client" >}}

## Test joining locally

Choose **Multiplayer → Join via IP**, select a Classic character, enter `127.0.0.1`, and accept. On the next screen enter `7777`. Wait until your character appears in the world.

## Create the playit tunnel

Install and claim the playit agent on the **same computer as the server**. Download the Windows agent from [playit.gg](https://playit.gg/download) and follow its setup prompts.

Open [your tunnels](https://playit.gg/account/tunnels) and choose **New Tunnel**. Work through the sections:

1. **Where is your server running?** Select the online agent on your Windows server and click **Continue**. Our example uses **Windows PC**.
2. **What are you hosting?** Choose **Terraria** and click **Continue**.
3. **What should this tunnel be called?** Enter **tModLoader Windows** and click **Continue**.
4. **How does playit reach your server?** Keep **This computer, port 7777**. Use **Change** if needed. Set **Computer address** to `127.0.0.1` and **Port** to `7777`. Under **More options**, keep **Proxy Protocol** set to **None**, then click **Continue**.
5. **What address will people connect to?** Choose **Playit address** and **Automatic**. If prompted, click **Use Automatic anyway**. Click **Create tunnel** and wait for the public address to appear.

tModLoader uses Terraria's TCP port. If you also run another Terraria server on this computer, give each server a different local port and match each tunnel to its server.

{{< image src="post-img/tmodloader-windows-tunnel.jpg" alt="New Tunnel setup for tModLoader Windows, showing Windows PC, the Terraria preset, address 127.0.0.1, port 7777, and Proxy Protocol None" >}}

Check the agent's name carefully. An agent online on another computer sends `127.0.0.1` traffic to that computer.

## Join through playit

Open the matching **tModLoader client**, choose **Multiplayer → Join via IP**, and select a Classic character for this Classic world. Our screenshots use the character **playit**; you can use your own Classic character.

{{< image src="post-img/tmodloader-join-menu.jpg" alt="Join via IP in tModLoader's Multiplayer menu" >}}

Enter your tunnel's hostname without the port, then click **Accept**. Enter its assigned public port on the next screen and click **Accept** again. For the Windows example:

```text
Server IP Address: stalling-clifford.tun.ply.gg
Server Port: 42343
```

Use the values from your own tunnel. Keep the server and tunnel's local port at `7777`.

Wait for mod synchronization and the complete world load. Continue when your character appears in the world. **Found server** alone doesn't confirm a successful join.

{{< image src="post-img/tmodloader-windows-gameplay.jpg" alt="The playit character in the Windows server world through playit with Magic Storage enabled" >}}

Share the hostname, public port, and optional password with friends. Leave both the server and playit agent running while playing.

## Save, stop, and update

In the server console, enter `save` to save while running. Enter `exit` to save and stop. Wait for saving to finish before closing the console. Start it again with `start-playit-server.bat`.

While stopped, back up the entire `data` folder, including `.wld`, `.twld`, their backups, Mods and mod configuration files. Also back up `serverconfig-playit.txt` and your startup batch file.

To update, stop the server and extract the matching official `tModLoader.zip` release into the installation folder. Keep your config, startup file, and data backup. Update the client and mods to matching versions, then start the server again. For a Steam-installed client, keep its selected branch and version in sync with the server.

## Use other mods

For another example, search for **Recipe Browser** and **Boss Checklist** in the mod browser. These were also tested on a new Windows server and a new Linux server. Follow the steps below to export your chosen mods and use them on the server.

Stop the server with `exit` and back up its worlds before changing mods.

On your gaming PC, open **Workshop → Download Mods** in tModLoader. Find the mods you want and download them with their required dependencies. Under **Workshop → Manage Mods**, disable any mods you do not want in this server, then enable your chosen mods and their required dependencies. Click **Back** and finish reloading them.

Save the selection so you do not have to type each mod's internal name:

1. Open **Workshop → Mod Packs**.
2. Click **Save Enabled as New Mod Pack**, enter `PlayitServer`, and click **Submit**.
3. Click **Open Mod Pack Folder**, then open `PlayitServer` and its `Mods` folder.

This folder contains the enabled `.tmod` files and `enabled.json`. Keep the dependencies too. `enabled.json` uses internal names such as `MagicStorage`, rather than the display name **Magic Storage** or a Workshop number.

{{< image src="post-img/tmodloader-mod-pack.jpg" alt="PlayitServer mod pack saved in tModLoader with its enabled mods" >}}

Copy every `.tmod` file and `enabled.json` from this mod pack's `Mods` folder into `D:\Servers\tModLoader\data\Mods`. Replace the old copies when asked. Keep `enabled.json` from the pack so the server enables the same selection as your client.

Start `start-playit-server.bat` again. Check that the console lists the mods you selected, then join the world through playit. If a mod reports a missing dependency, install and enable that dependency in the client, save the pack again, and copy its updated files to the server.

Some mods add content during world creation. Check the mod's instructions before adding it to an existing world. Keep backups before adding, removing, or updating a mod pack.

## Troubleshooting

### Items show Unloaded Item

The character or world contains items from a mod that is not enabled in this pack. Restore the matching mod and version to use those items again. Back up the character and world before switching packs, or create a separate Classic character for a different pack.


### The server asks you to choose a world

Check the `-config` path, create the parent world folder, and use your actual absolute path in the `world` line. Keep the same world path on restart.

### Found server appears, then the client disconnects

Check the server console and `tModLoader-Logs` for the error. Match the exact tModLoader release and mod versions, include all mod dependencies, and use a Classic character for this Classic world. A Journey character cannot join it.

If local joining works, check that the tunnel selects the agent on the actual server computer. Its origin must match the server's TCP port with Proxy Protocol **None**. Enter the assigned public port in the client.

### Mods disappear after a restart

Check the `Mods` path and `enabled.json`. Keep each world's `.wld` and `.twld` files together. The `.twld` file holds modded world data. Back up the whole data folder before changing mods.

### The launcher closes or .NET fails to download

Run the included server launcher from its extracted folder and inspect `tModLoader-Logs/Launch.log` and `Natives.log`. Allow its runtime download to finish. Use the complete release ZIP with its `LaunchUtils`, `Libraries`, and `Content` folders.
