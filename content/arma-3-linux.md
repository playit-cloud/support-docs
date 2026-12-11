+++
title = "Setting up an Arma 3 server on Linux"
tags = ["Arma", "Arma 3", "guide"]
description_file = "descriptions/arma-3-linux.txt"
+++

## Documentation

* **Dedicated Server – Arma 3 - Bohemia Interactive Community** - [[community.bistudio.com]](https://community.bistudio.com/wiki/Arma_3:_Dedicated_Server)
* **Server Config File – Arma 3 - Bohemia Interactive Community** - [[community.bistudio.com]](https://community.bistudio.com/wiki/Arma_3:_Server_Config_File)

## Setting Everything Up

### Server
For this to work, we will be using [SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD) - here's how to set it up.
We will be using Ubuntu Server 26.04 for this portion of the guide.
From your terminal, enter these commands - to install SteamCMD, the multiverse repository and x86 packages must be enabled.

**Ubuntu**
```bash
sudo add-apt-repository multiverse; sudo dpkg --add-architecture i386; sudo apt update
sudo apt install steamcmd
```

For other distributions, please refer to the instructions for your specific setup

### Setup
You need a place to store the server - create a new directory, for example `armathree`
```bash
mkdir ~/armathree
```

> **You will need to sign into Steam for this server download.**

Start installing the server from [SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD) using this command:

```bash
/usr/games/steamcmd +force_install_dir ~/armathree +login <username> +app_update 233780 validate +quit
```
This will tell SteamCMD to start installing the armathree server inside of `~/armathree`.

> If you get `ERROR! Failed to install app '233780' (Missing configuration)`, you should try adding `+@sSteamCmdForcePlatformType linux` to the command:

```bash
/usr/games/steamcmd +@sSteamCmdForcePlatformType linux +force_install_dir ~/armathree +login <username> +app_update 233780 validate +quit
```

## Creating the config file

Before we can even start the server, a configuration file is required in order to open the server. Inside of the server's root directory, create a new file `server.cfg`. Here's a sample configuration file:

```cfg
// GLOBAL SETTINGS
hostname = "Arma 3 via playit.gg";    // Name of server in the server browser
password = "";                              // Password needed to join the server (leave empty "" for public)
passwordAdmin = "supersecretadminpassword";    // Password to log in as admin in-game (#login password)
maxPlayers = 8;                            // Maximum number of slots on the server

// WELCOME MESSAGES (Message of the Day)
motd[] = {
    "Arma 3 via playit.gg"
};
motdInterval = 5;                           // Time (seconds) between message lines

// JOIN / LEAVE / SECURITY CONFIGURATION
kickDuplicate = 1;                          // Kick duplicate player IDs (1 = yes, 0 = no)
verifySignatures = 2;                       // 2 = strict signature check (forces players to use identical mod versions)
allowedFilePatching = 0;                    // 0 = no file patching allowed (prevents basic scripting cheats)
battleye = 0;                               // 1 = enable BattlEye anti-cheat, 0 = disable
battleyeLicense = 1

// VOTING & ADMIN PRIVILEGES
voteMissionPlayers = 1;                     // Number of players required to start voting for a mission (1 means always allowed)
voteThreshold = 0.33;                       // Percentage of votes needed to pass a vote (0.33 = 33%)
allowedVoteCmds[] = {                       // Commands players are allowed to vote on
    {"admin", false, false},                // {command, target, log}
    {"kick", false, true},
    {"missions", true, false},
    {"restart", true, false},
    {"reassign", true, false}
};

// IN-GAME CHAT / CHANNELS (0 = Global, 1 = Side, 2 = Command, 3 = Group, 4 = Vehicle, 5 = Direct)
disableVoN = 0;                             // 0 = enable Voice over Network, 1 = disable
vonCodecQuality = 10;                       // Voice quality (0-10, 10 is highest)
forcedVoiceChannels[] = {};                 // Channels forced to use voice only
mutedChannels[] = {0};                      // Channels muted globally (e.g., 0 blocks global chat spam)

// GAMEPLAY & ENVIRONMENT
persistent = 1;                             // 1 = server stays active and keeps running mission when everyone leaves
forceRotorLibSimulation = 0;                // 0 = players choose flight model, 1 = forces advanced helicopter flight model

// MISSION ROTATION
class Missions {
    class Mission_1 {
        template = "";     // Exported .pbo file from editor
        difficulty = "Regular";             
    };
};
```

We'll come back to this to change `template`.

## Setting up a game

In order to choose a map and scenario, you must first open a map in the in-game editor.

-- **map editor image**

To export this for a server, go to `Scenario > Save As`, and choose a file name. Go to `Scenario > Export as Multiplayer`. Doing this will export a `.pbo` file that you can then drop inside of your server. This is saved in `Steam\steamapps\common\Arma 3\MPMissions`. Copy this to `Steam\steamapps\common\Arma 3 Server\mpmissions`.

Since this file was named Altis, our file name is `Altis.Altis.pbo`. Go back to `server.cfg`, find `template` and set this to `Altis.Altis`. If your file name is different, that is okay. It is just the file name without the extension. Example:

```cfg
// MISSION ROTATION
class Missions {
    class Mission_1 {
        template = "Altis.Altis";     // Exported .pbo file from editor
        difficulty = "Regular";             
    };
};
```

## Starting the server
We're going to test this locally, before we create a tunnel

Go into `Steam\steamapps\common\Arma 3 Server\`

## Creating a tunnel

## Steam Workshop

## Troubleshooting
### BattlEye