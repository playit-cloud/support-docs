+++
title = "Setting up a tModLoader server on Linux"
tags = ["Terraria", "tModLoader", "guide", "linux"]
description_file = "descriptions/tmodloader-dedicated-server-linux.txt"
+++

## Install the server

This guide uses **Debian 13 on x86-64** and the [official management script](https://github.com/tModLoader/tModLoader/blob/stable/patches/tModLoader/Terraria/release_extras/DedicatedServerUtils/README.md). Connect to your Linux server over SSH. Run the Linux commands below in that SSH terminal, using your normal account. You only need `sudo` for installing packages. You will use the tModLoader client on your gaming PC to join.

The client and server must use the same tModLoader release and matching mod versions. The tested example uses **tModLoader v2026.10.3.1**, based on **Terraria 1.4.4.9**, with **Magic Storage v0.7.0.11** and its required library, **absoluteAquarian Utilities (SerousCommonLib) v1.0.7**. Launch the tModLoader client when joining. Keep your existing Terraria worlds backed up before using them with mods.

Install the tools and runtime dependencies:

```bash
sudo apt update
sudo apt install curl unzip tmux nano libicu76 libgssapi-krb5-2 libssl3t64 zlib1g
```

Create the server's folders and download the official script:

```bash
mkdir -p ~/tmodloader/Mods ~/tmodloader/Worlds
cd ~/tmodloader
curl -fL https://raw.githubusercontent.com/tModLoader/tModLoader/stable/patches/tModLoader/Terraria/release_extras/DedicatedServerUtils/manage-tModLoaderServer.sh -o manage-tModLoaderServer.sh
chmod +x manage-tModLoaderServer.sh
```

Download and install the server:

```bash
TMLVERSION=v2026.10.3.1 ./manage-tModLoaderServer.sh install-tml --github
chmod +x server/start-tModLoaderServer.sh
```

The script extracts tModLoader into `~/tmodloader/server` and downloads its .NET runtime. Wait until the installation finishes. The `chmod` command makes the downloaded server launcher executable; without it, the next step can fail with **Permission denied**.

## Run the server once

Run the included launcher once:

```bash
CLR_ICU_VERSION_OVERRIDE=76 ./server/start-tModLoaderServer.sh -nosteam -tmlsavedirectory "$HOME/tmodloader"
```

For this release's bundled .NET runtime on Debian 13, the ICU setting selects the installed `libicu76` library. Wait for **Choose World**, then press **Ctrl+C** before adding your configuration. `-nosteam` selects direct-IP joining.

## Configure the server

Open the configuration:

```bash
nano ~/tmodloader/serverconfig.txt
```

Add:

```text
world=/home/server/tmodloader/Worlds/World.wld
autocreate=1
worldname=tModLoader via playit.gg
difficulty=0
maxplayers=8
port=7777
upnp=0
motd=Welcome to tModLoader via playit.gg
modpath=/home/server/tmodloader/Mods
```

Replace `/home/server` in both paths with your actual home directory. Run `echo "$HOME"` to check it. Use the absolute path in the configuration. Folder names are case sensitive.

Save with **Ctrl+O**, press **Enter**, then exit with **Ctrl+X**. For a private server, add `password=YourUniqueServerPassword` on its own line and choose a unique password.

## Add mods

**Magic Storage** and **absoluteAquarian Utilities** are example mods for this guide. You can choose other mods for your server; see [Use other mods](#use-other-mods) below. Install your chosen mods and their required dependencies, and keep matching versions on the client and server.

To follow this example, install both mods below. Magic Storage adds a connected storage and crafting system and requires absoluteAquarian Utilities.

Run these commands in your Linux SSH terminal. They download the two `.tmod` files directly from their authors and enable them:

```bash
cd ~/tmodloader
curl -fL https://github.com/blushiemagic/MagicStorage/releases/download/v0.7.0.11/MagicStorage.tmod -o Mods/MagicStorage.tmod
curl -fL https://github.com/absoluteAquarian/SerousCommonLib/releases/download/v1.0.7/SerousCommonLib.tmod -o Mods/SerousCommonLib.tmod
printf '%s\n' '["MagicStorage", "SerousCommonLib"]' > Mods/enabled.json
```

Check the folder:

```bash
ls ~/tmodloader/Mods
```

You should see `MagicStorage.tmod`, `SerousCommonLib.tmod`, and `enabled.json`. The `.tmod` files contain the mods; `enabled.json` tells the server which ones to load. There is no need to transfer files from your PC.

This example enables only these two mods. Stop the server before changing its mods. For another mod pack, install its `.tmod` files and required dependencies, then update `enabled.json` with their internal names. Keep matching versions on the client and server.

## Keep the server running

The next command starts the server inside **tmux**, which keeps it running when you disconnect from SSH. Copy the whole line:

```bash
tmux -L tmodloader new-session -s tmodloader -c "$HOME/tmodloader/server" env CLR_ICU_VERSION_OVERRIDE=76 ./start-tModLoaderServer.sh -nosteam -config "$HOME/tmodloader/serverconfig.txt" -tmlsavedirectory "$HOME/tmodloader"
```

The first start creates a small Classic world. Wait for these messages before joining:

```text
Listening on port 7777
Type 'help' for a list of commands.
Server started
```

With the example pack, the loading messages should include **Magic Storage v0.7.0.11** and **absoluteAquarian Utilities (SerousCommonLib) v1.0.7**. If the server only loads tModLoader, check `modpath` and `Mods/enabled.json`.

Press **Ctrl+B**, release both keys, then press **D** to detach. Disconnect from SSH, reconnect, and attach with:

```bash
tmux -L tmodloader attach -t tmodloader
```

The server should still be running. Detach again with **Ctrl+B**, then **D** while creating the tunnel.

## Create the playit tunnel

Install and claim the playit agent on the **same computer as the server**. See {{< link "run-on-linux" >}} and {{< link "host-247-with-playit" >}} for agent setup and keeping it running.

Open [your tunnels](https://playit.gg/account/tunnels) and choose **New Tunnel**. Work through the sections:

1. **Where is your server running?** Select the online agent on your Linux server and click **Continue**. Our example uses **Debian 13 Server**.
2. **What are you hosting?** Choose **Terraria** and click **Continue**.
3. **What should this tunnel be called?** Enter **tModLoader Linux** and click **Continue**.
4. **How does playit reach your server?** Keep **This computer, port 7777**. Use **Change** if needed. Set **Computer address** to `127.0.0.1` and **Port** to `7777`. Under **More options**, keep **Proxy Protocol** set to **None**, then click **Continue**.
5. **What address will people connect to?** Choose **Playit address** and **Automatic**. If prompted, click **Use Automatic anyway**. Click **Create tunnel** and wait for the public address to appear.

tModLoader uses Terraria's TCP port. If you also run another Terraria server on this computer, give each server a different local port and match each tunnel to its server.

{{< image src="post-img/tmodloader-linux-tunnel.jpg" alt="New Tunnel setup for tModLoader Linux, showing Debian 13 Server, the Terraria preset, address 127.0.0.1, port 7777, and Proxy Protocol None" >}}

Check the agent's name carefully. An agent online on another computer sends `127.0.0.1` traffic to that computer.

## Prepare the client

Now switch to your Windows gaming PC. Keep Terraria installed and Steam running. Download **tModLoader.zip** from the [same official release](https://github.com/tModLoader/tModLoader/releases/tag/v2026.10.3.1), extract it, and double-click `start-tModLoader.bat`.

Download these two `.tmod` files from their authors' release pages:

* [MagicStorage.tmod — Magic Storage v0.7.0.11](https://github.com/blushiemagic/MagicStorage/releases/tag/v0.7.0.11)
* [SerousCommonLib.tmod — absoluteAquarian Utilities v1.0.7](https://github.com/absoluteAquarian/SerousCommonLib/releases/tag/v1.0.7)

On each release page, expand **Assets** and click the `.tmod` file. Keep the downloaded files as they are; do not extract them.

Choose **Workshop → Manage Mods → Open Mods Folders**. Open the folder for manually installed mods and copy `MagicStorage.tmod` and `SerousCommonLib.tmod` into it. The client has its own Mods folder, separate from the server's.

Restart the client and return to **Workshop → Manage Mods**. Enable **absoluteAquarian Utilities (SerousCommonLib)** and **Magic Storage**. If they already say **Enabled**, leave them enabled. Check that the versions are **1.0.7** and **0.7.0.11**, then click **Back** and let any mod reload finish.

{{< image src="post-img/tmodloader-client-mods.jpg" alt="Magic Storage and its required absoluteAquarian Utilities library enabled in the tModLoader client" >}}

## Join through playit

Open the matching **tModLoader client**, choose **Multiplayer → Join via IP**, and select a Classic character for this Classic world. Our screenshots use the character **playit**; you can use your own Classic character.

{{< image src="post-img/tmodloader-join-menu.jpg" alt="Join via IP in tModLoader's Multiplayer menu" >}}

Enter your tunnel's hostname without the port, then click **Accept**. Enter its assigned public port on the next screen and click **Accept** again. For the Linux example:

```text
Server IP Address: stalling-ignoring.tun.ply.gg
Server Port: 56997
```

Use the values from your own tunnel. Keep the server and tunnel's local port at `7777`.

Wait for mod synchronization and the complete world load. Continue when your character appears in the world. **Found server** alone doesn't confirm a successful join.

{{< image src="post-img/tmodloader-linux-gameplay.jpg" alt="The playit character in the Linux server world through playit with Magic Storage enabled" >}}

Share the hostname, public port, and optional password with friends. Leave both the server and playit agent running while playing.

## Save, stop, and update

Attach to the console:

```bash
tmux -L tmodloader attach -t tmodloader
```

Enter `save` to save while running. Enter `exit` to save and stop. Wait for saving to finish. The session closes when the server exits. Avoid `exit-nosave` when you want to keep your changes.

Back up `~/tmodloader/serverconfig.txt`, `Mods`, `ModConfigs`, and `Worlds` while stopped. Keep each world's `.wld` and `.twld` files and their backups together.

To reinstall the tested release or update the server files, run:

```bash
cd ~/tmodloader
TMLVERSION=v2026.10.3.1 ./manage-tModLoaderServer.sh install-tml --github
chmod +x server/start-tModLoaderServer.sh
```

For a newer release, replace the version with the release matching your client. Update your mods to matching versions, then repeat the tmux startup command. The server files live in `server`, and your configuration, worlds, and manually copied mods live beside it.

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

### Mods with a direct download

If the author provides a `.tmod` download, use the same method as the Magic Storage example. Replace the URL and filename below with the mod's actual download link and internal name:

```bash
cd ~/tmodloader
curl -fL 'PASTE_DIRECT_TMOD_DOWNLOAD_URL' -o Mods/ModName.tmod
```

Repeat for required dependencies. In your SSH terminal, open the enabled list:

```bash
nano ~/tmodloader/Mods/enabled.json
```

Replace its contents with the `enabled.json` from your saved client mod pack. Save with **Ctrl+O**, **Enter**, then **Ctrl+X**. This avoids guessing internal names. Restart using the usual tmux command above.

### Mods from Steam Workshop

For Workshop downloads, install [SteamCMD for Linux](https://developer.valvesoftware.com/wiki/SteamCMD#Linux) first. The commands below use `/usr/games/steamcmd`; replace that path if yours differs. SteamCMD downloads the mods directly on the server.

In the client mod pack's `Mods` folder, open `install.txt` in Notepad. It lists the Workshop numbers, one per line. In your Linux SSH terminal, create the matching file:

```bash
nano ~/tmodloader/Mods/install.txt
```

Paste the contents of `install.txt`, then save and exit. Also copy the contents of the pack's `enabled.json` into `~/tmodloader/Mods/enabled.json` using nano as above. You only need to paste the text; no file-transfer command is needed.

If `install.txt` is empty, those mods were installed manually rather than from Workshop. Use their authors' direct downloads as described above. A mixed pack needs both its manual downloads and its Workshop entries.

Download the Workshop entries:

```bash
cd ~/tmodloader
STEAMCMDPATH=/usr/games/steamcmd ./manage-tModLoaderServer.sh install-mods
```

Wait for **Success. Downloaded item** for each entry. These downloads go into `~/tmodloader/steamapps/workshop`, so use this startup command instead of the earlier one:

```bash
tmux -L tmodloader new-session -s tmodloader -c "$HOME/tmodloader/server" env CLR_ICU_VERSION_OVERRIDE=76 ./start-tModLoaderServer.sh -nosteam -config "$HOME/tmodloader/serverconfig.txt" -tmlsavedirectory "$HOME/tmodloader" -steamworkshopfolder "$HOME/tmodloader/steamapps/workshop"
```

Keep the added `-steamworkshopfolder` argument on future starts. The usual tmux detach and attach steps still apply. Check that the console loads your chosen mods, then join through playit. When updating Workshop mods, stop the server, repeat `install-mods`, and update the client to matching versions.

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

### Couldn't find a valid ICU package

On Debian 13, install `libicu76` and include `CLR_ICU_VERSION_OVERRIDE=76` in the startup command above. The version tested here bundles .NET 8.0.0. Other distributions use different ICU packages and versions.

### The tmux session name already exists

Attach with `tmux -L tmodloader attach -t tmodloader` and check its console before starting another copy. Only one server can listen on local port `7777` on the same computer.
