+++
title = "Setting up ARK: Survival Evolved with playit"
tags = ["ARK: Survival Evolved", "guide"]
+++

This guide walks through a Windows dedicated server for ARK: Survival Evolved and a playit.gg tunnel.

## Requirements
* [ARK: Survival Evolved](https://store.steampowered.com/app/346110/)
* [ARK: Survival Evolved Dedicated Server](https://steamdb.info/app/376030/)

## Install and configure the server
Install the dedicated server through Steam. In the Library, enable Tools to find it, then open its properties and browse the installed files. Back up any existing configuration and saves before making changes.

With the server stopped, open `ShooterGame\Saved\Config\WindowsServer\GameUserSettings.ini`. Under `[ServerSettings]`, set `ServerAdminPassword` to a unique, strong value before exposing the server. Set a separate `ServerPassword` if players should need a join password. Keep both private and give players only the join password.

If the file does not exist on a fresh install, create the `ShooterGame\Saved\Config\WindowsServer` folders and a plain-text `GameUserSettings.ini` with one `[ServerSettings]` section and the two keys. If the section already exists, add missing keys under it instead of duplicating the section. Save before starting the server.
For a new file, the relevant section looks like this; replace the placeholders privately before saving:

```ini
[ServerSettings]
ServerAdminPassword=<unique-admin-password>
ServerPassword=<separate-join-password>
```


## Start the server
First create the tunnel described below to obtain its public port range, but leave it disabled until the server is ready.


In `ShooterGame\Binaries\Win64`, create a shortcut to `ShooterGameServer.exe` and open the shortcut's Properties. Keep Start in set to the Win64 directory. Append launch arguments after the quoted executable path, separated by a space.
For the example port range, the arguments are:

```text
TheIsland?listen?SessionName=ARKEvolvedPlayitTest?Port=15745?QueryPort=15747?MaxPlayers=10 -AltSaveDirectoryName=PlayitTest -log
```

Replace the two ports with the allocated range's base and base+2, and choose your own session and save names. Do not put passwords in the shortcut.


Choose ports that do not conflict with other services. The game, its peer port and the Steam query port use UDP. A separate `-AltSaveDirectoryName` keeps the test world apart, but does not isolate the shared configuration. Keep the server running while testing.

Startup can take several minutes and use substantial memory. Wait for it to finish loading before trying to connect.

## Create the tunnel
In playit.gg, create a new tunnel for the agent on the server machine. Choose Other software and UDP with three ports. Enter an unused local base temporarily. After the public range is assigned, note its base port P. Use P for the server's game port, P+1 for its peer port, and P+2 for QueryPort. Set the tunnel's local address to 127.0.0.1 and local base to P, with proxy protocol None. Check that all three local ports are free before starting. Leave other tunnels unchanged.

For example, if playit assigns UDP 15745-15747, use 15745 as the game port and 15747 as the query port, with local base 15745. Your allocation may differ. Keep the agent connected, start the server, and enable the tunnel when it is ready.




## Join and test
In Steam, open View > Game Servers > Favorites and use + to add the server's IP and query port. In ARK, open Join ARK, set the session filter to Favorites, refresh, select the server, and join. Enter the join password if prompted.

Once connected, move around to check the server. Have a player on another network join using the same public favorite to verify the full route.

![ARK: Survival Evolved Windows test world](/post-img/ark-ase-gameplay.jpg)

## Troubleshooting
Check that the server has finished starting, the agent and tunnel are online, and the configured local ports match the tunnel. Test the local query endpoint first, then test the public endpoint from another network. Check game and server versions and look for port conflicts if the server is missing.