+++
title = "Setting up a Starbound server on Windows"
requires_premium = true
tags = ["Starbound", "guide", "windows"]
description_file = "descriptions/starbound-dedicated-server-windows.txt"
+++

## Requirements

* 64-bit Windows and [Starbound installed through Steam](https://store.steampowered.com/app/211820/Starbound/).
* The playit agent on the server computer and a playit account.

## Find the server files

In the Steam Library, right-click **Starbound** and select **Manage → Browse local files**. Open `win64` and check for `starbound_server.exe`. Use the server and assets from the Starbound game installation. In our test, the separate **Starbound Dedicated Server** Steam tool shipped version 1.4.3, and the game client rejected it with an asset mismatch. The bundled 1.4.4 server worked with the installed client.

Create a folder named `StarboundServer` under Documents. Copy the game's `assets` and `win64` folders into it. The server will create its own `storage` folder there, separate from the game's saves.

## Configure and start the server

In your copy, open `StarboundServer\win64\sbinit.config` in a text editor. Under `defaultConfiguration`, change the `gameServerBind` value from `*` to `127.0.0.1`. Leave the other entries in place.

```text
"gameServerBind" : "127.0.0.1",
```

Create `StartStarboundServer.bat` in `StarboundServer`, next to the `win64` folder. Save it with the `.bat` extension.

```bat
@echo off
cd /d "%~dp0win64"
starbound_server.exe
```

Double-click the batch file. On the first run, the server creates `storage\starbound_server.config` and `storage\universe`. Leave the console open and wait for:

```text
UniverseServer: listening for incoming TCP connections on 127.0.0.1:21025
```

For later configuration changes, stop the server first and edit `StarboundServer\storage\starbound_server.config`. Keep `gameServerBind` set to `127.0.0.1` and `gameServerPort` set to `21025` for this setup. Leave the query and RCON servers disabled.

## Test the server locally

On the server computer, open Starbound and choose **Join Game**. Select a character, or create one if the list is empty. On the **Server Info** screen, enter:

```text
Server address: 127.0.0.1
Port: 21025
```

Leave **Server account** and **Server password** blank for the default configuration. Click **Join server** and wait for your character to load into the world.

## Create the playit tunnel

Keep the playit agent running on the same Windows computer. In [your tunnels](https://playit.gg/account/tunnels), choose **New Tunnel** and give it a name. Select **Starbound** as the tunnel type, choose **Playit Network → Global Anycast**, then select the Windows agent. The **Starbound** tunnel preset requires Playit Premium.

Set the origin as follows and create the tunnel. Starbound direct joins use TCP.

```text
Local IP: 127.0.0.1
Local Port: 21025
Proxy Protocol: None (if shown)
```

{{< image src="post-img/starbound-windows-tunnel.jpg" alt="Starbound tunnel overview showing the assigned public hostname, port, and Free Network label" >}}

## Join through playit

Open **Join Game**, select your character, and enter your tunnel's assigned public hostname in **Server address**. Enter its assigned public port in **Port**, then click **Join server** and wait for the world to load. Use the public hostname and port when sharing the server with friends. Use your own hostname and port in place of the screenshot values. Keep the tunnel's local port at `21025`.

{{< image src="post-img/starbound-windows-join.jpg" alt="Starbound Server Info with the playit hostname and public port in separate fields" >}}

{{< image src="post-img/starbound-windows-gameplay.jpg" alt="The test character fully loaded into its ship through the playit tunnel" >}}

## Save, stop, and restart

Have players return to the main menu. In the server console, press **Ctrl+C** and wait for **Server shutdown gracefully**. If Windows asks whether to terminate the batch job, answer after the server has shut down. Back up `StarboundServer\storage` while the server is stopped. Run the same batch file to start the server with the saved universe.

## Update the server

Stop the server and back up `StarboundServer\storage`. Update **Starbound** in Steam. Copy the updated `assets` and `win64` folders into the server folder, replacing the older copies. Reapply the loopback setting in `win64\sbinit.config` if Steam's copy overwrote it. Keep `storage` and the batch file in place. Start the server and repeat the local join with the updated client.

## Troubleshooting

* **Assets mismatch between client and server.** Refresh the server's `assets` and `win64` from the same updated Starbound installation. If you use mods, check that the client and server load matching assets.
* **Could not acquire lock for the universe directory.** Check whether another server process is already using that server folder. Close the duplicate before starting the batch file again.
* **Local joining works, but the playit address fails.** Check that the tunnel is enabled, the selected agent is online on the server computer, and the origin is `127.0.0.1:21025`. Check the assigned public hostname and port in the client.
