+++
title = "Setting up Icarus with playit"
tags = ["Icarus", "guide"]
description_file = "descriptions/icarus-windows.txt"
+++

This guide will walk you through how to host an Icarus Dedicated Server with playit.gg

## Requirements
* **Icarus** - [[steampowered.com]](https://store.steampowered.com/app/1149460/)
* **Icarus Dedicated Server** - [[steampowered.com]](https://store.steampowered.com/app/2089300)

## Resources
* **Server Setup - RocketWerkz** - [[github.com]](https://github.com/RocketWerkz/IcarusDedicatedServer/wiki/Server-Setup)

### Server
This server is available for download with [SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD).
To install with SteamCMD, open it in a command line. You can do this by navigating to your install location, and opening a command with your address bar (did you know you could do that?)

{{< image src="post-img/playit-steamcmd-opensteamcmd.png" alt="Open SteamCMD Console" >}}

Now that we're in the SteamCMD directory, we need to tell it where it should download the server files. To do this, we can use the `force_install_dir` command. For example, if you want this directly on your main drive, you can use `force_install_dir C:\IcarusServer\`

You can now log into SteamCMD using `login anonymous`, and to download the server use `app_update 2089300 validate` where `2089300` is the Steam App ID.

### Configuring the server
Choose a data directory, for example `C:\IcarusServerData`. Create `C:\IcarusServerData\Saved\Config\WindowsServer\ServerSettings.ini` (creating the folders if needed) and paste the following content. The launch command below uses this same directory via `-UserDir=`.

```ini
[/Script/Icarus.DedicatedServerSettings]
SessionName=
JoinPassword=
MaxPlayers=8
AdminPassword=
ShutdownIfNotJoinedFor=300.000000
ShutdownIfEmptyFor=300.000000
AllowNonAdminsToLaunchProspects=True
AllowNonAdminsToDeleteProspects=False
LoadProspect=
CreateProspect=
ResumeProspect=True
LastProspectName=
```
Set a unique `AdminPassword` before exposing the server: a blank value permits `/AdminLogin` without a password. Set `JoinPassword` to restrict access and adjust `MaxPlayers` as needed. `SessionName` currently has no effect; use `-SteamServerName` below. Logs can contain the join password, so redact it before sharing them.

### Starting the server
A batch file can be created. It can be called anything, but `StartServer.bat` works just fine - put this in the install directory of the server's files.
```bat
IcarusServer.exe -Log -UserDir=C:\IcarusServerData -SteamServerName="My Icarus Server"
```

Replace the example data path and server name with your own; quote a path containing spaces. Run the batch file from the server install directory. `-Log` opens the server log window. Keep the server and playit agent running, and wait for startup before adding the server to Steam Favorites.

### Creating a tunnel
> This tunnel forwards the server's Steam query port, UDP 27015, for discovery. Set its local address to `127.0.0.1:27015` on the machine running the server.
>
> The discovery tunnel does not carry gameplay. Icarus uses Steam networking, including Steam Relay, for game traffic. Test the complete connection from outside your network.

Set up the tunnel as follows:

```text
Tunnel Type: UDP (protocol)
Port Count: 1
Software Description: Steam Discovery (Icarus)
Local Port: 27015
```

{{< image src="post-img/playit-icarus-tunnelconfig.png" alt="Icarus Tunnel Configuration" >}}

{{< image src="post-img/playit-icarus-tunnelinfo.png" alt="Icarus Tunnel Information" >}}

### Joining the server

You will need to add the server to your favorites.
This can be done by going into `Steam > View > Game Servers` and then click the `+` button.
Enter the playit tunnel's public hostname or IP **with its public port** (for example, `hostname:port`), then click `OK`. The tunnel must be online and the server running for Steam to find it.

{{< image src="post-img/playit-icarus-view_menu.png" alt="Steam \"View\" Menu" >}}

{{< image src="post-img/playit-icarus-view_servers.png" alt="Steam \"Game Server\" Menu" >}}

{{< image src="post-img/playit-icarus-view_servers-added.png" alt="Steam \"Game Server\" Menu" >}}

Add the found server to Steam Favorites, then in Icarus choose Join > Dedicated Servers > Favorites. Enter the join password if configured. From the server lobby, a player can create or load a prospect.

{{< image src="post-img/playit-icarus-joinserver.png" alt="Icarus \"Favorites\" Menu" >}}

{{< image src="post-img/playit-icarus-joiningserver.png" alt="Icarus Joining Server" >}}

{{< image src="post-img/playit-icarus-joinedserver.png" alt="Icarus Joined Server" >}}
