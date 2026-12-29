+++
title = "Setting up ARK: Survival Ascended with playit"
tags = ["ARK: Survival Ascended", "guide"]
+++

This guide walks through a Windows dedicated server for ARK: Survival Ascended and a playit.gg game tunnel.


## Requirements
* [ARK: Survival Ascended](https://store.steampowered.com/app/2399830/)
* [ARK: Survival Ascended Dedicated Server](https://steamdb.info/app/2430930/)

## Install and configure the server
Install the server through Steam. In the Library, enable Tools to find it. Open the server's properties and browse its installed files. Back up existing configuration and saves before making changes.

With the server stopped, open `ShooterGame\Saved\Config\WindowsServer\GameUserSettings.ini`. Under `[ServerSettings]`, set `ServerAdminPassword` to a unique, strong value before exposing the server. Set `ServerPassword` if players should need a join password. If the file is missing, create the folders and a plain-text file with one [ServerSettings] section. Add missing keys as key=value. Save the file and keep both passwords private; give players only the join password.

## Start the server
In `ShooterGame\Binaries\Win64`, create a shortcut to `ArkAscendedServer.exe`. Open its Properties and append the following after the quoted executable path in Target:

`TheIsland_WP?listen?SessionName=ARKPlayitTest -AltSaveDirectoryName=PlayitTest -log`

Keep a space between the path and arguments, and set Start in to the `Win64` directory. Replace the session name and alternate save directory with your own simple names. The alternate directory separates the test world from the default world, but configuration is still shared.

Run the shortcut and wait for the log to finish loading the map and report that the server is ready and advertising for join. Keep the server running during the test. Startup can take several minutes and uses substantial memory.

## Create the tunnel
In playit.gg, connect the agent on the server PC, then create an Other software tunnel using UDP with a port count of 2 and local port `7777`. Point it at `127.0.0.1` on that PC. This forwards local UDP ports `7777` and `7778`; the first assigned public port corresponds to local `7777`. Wait until the tunnel and agent show online. Use the assigned public hostname and first port, not the local port, when testing the public endpoint.

Avoid port conflicts with other servers. Server-list discovery and query-port behavior have not been established by this test; do not assume this tunnel alone guarantees public browser discovery.

## Join and test
In ARK, open the Unofficial server list. Enable Show Player Servers and, for a protected server, Show Password Protected. Search for the session name and refresh. Select the server, choose Join, and enter the join password in the masked prompt. Create or load a survivor, spawn, and check that gameplay works.

{{< image src="post-img/ark-asa-gameplay.jpg" alt="Four thatch foundations on the shore" >}}

The browser join reached the playable world, but did not establish whether the route was local or through playit. For a passwordless direct test, the game's console can use `open HOST:PORT` with the assigned public hostname or IP and first public port. Do not put a password in a visible console or share it on screen.

Test from a separate network before inviting players. Confirm that the remote player can authenticate, spawn, and move in the world, not merely reach the password prompt. If the server is absent or the connection fails, check matching game and server versions, readiness, browser filters, agent and tunnel status, local ports, and firewall rules.

## Backups
Stop the server cleanly before editing configuration or copying the world. Keep backups of the configuration and relevant save directory, and verify the world loads after a restart.