+++
title = "Setting up a Starbound server on Linux"
requires_premium = true
tags = ["Starbound", "guide", "linux"]
description_file = "descriptions/starbound-dedicated-server-linux.txt"
draft = true
+++

> Incomplete review draft. SteamCMD rejected anonymous installation of app 533830 with `No subscription`. Installation with a licensed account, startup, and gameplay through playit still need verification.

## Requirements

* A 64-bit Linux host with [SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD) and tmux.
* A Steam account with access to **Starbound Dedicated Server**, plus the [Starbound](https://store.steampowered.com/app/211820/Starbound/) game client to join.
* A playit agent on the Linux host and a plan that supports the Starbound tunnel.

## Install the dedicated server

Run SteamCMD as your regular Linux user. On Debian, start it with the install folder set before signing in:

```bash
mkdir -p "$HOME/starbound-server"
/usr/games/steamcmd +force_install_dir "$HOME/starbound-server"
```

At the SteamCMD prompt, replace `YOUR_STEAM_USERNAME` with your Steam account name. Enter credentials only when Steam prompts you.

```text
login YOUR_STEAM_USERNAME
app_update 533830 validate
quit
```

Wait for SteamCMD to report a successful install before entering `quit`. If anonymous login produces `No subscription`, sign in with an account that has access to the tool.

## Start the server in tmux

```bash
tmux new-session -s starbound
cd "$HOME/starbound-server/linux"
./run-server.sh
```

Wait for the `UniverseServer: listening for incoming TCP connections` line on port `21025`. Press **Ctrl+C** before editing the generated configuration.

When the server is running, press **Ctrl+B**, then **D** to detach. You can disconnect SSH and reconnect later. To return to the console, run:

```bash
tmux attach-session -t starbound
```

## Configure the server

Stop the server before editing `storage/starbound_server.config` in the installation folder. Keep the rest of the JSON file intact. For a playit agent on the same computer, set the game bind address to loopback and use the default game port:

```text
"gameServerBind" : "127.0.0.1",
"gameServerPort" : 21025,
"runQueryServer" : false,
"runRconServer" : false,
```

Keep the commas required by the surrounding JSON. Restart the server. If the server fails to start after an edit, check `storage/starbound_server.log` for a configuration error.

## Create the playit tunnel

Run the playit agent on the server computer. In [your tunnels](https://playit.gg/account/tunnels), select **New Tunnel**, choose **Starbound**, and select that computer's agent. The [playit game list](https://playit.gg/claim/ht) lists Starbound under **Requires Playit Premium**.

Set the tunnel origin to `127.0.0.1` and local port `21025`. The dedicated server listens on TCP for direct joins. Leave Proxy Protocol off if the option is shown.

## Join the game

In Starbound, select **Join Game**, then select a character. To test from the server computer, use `127.0.0.1` as the server address and `21025` as the port. Leave the account and password fields blank if the server allows anonymous connections.

To join through playit, enter the hostname assigned to your tunnel in the address field and the assigned public port in the port field. Click **Join** and wait for the character to load into the world. The tunnel's local port stays at `21025` even when the public port differs.

If a local join works and the public join fails, check that the tunnel is enabled, the selected agent is online on the server computer, and the origin still points to `127.0.0.1:21025`. Check the public hostname and port in the client.

## Save, stop, and restart

Press **Ctrl+C** in the server console and wait for it to exit. Back up the `storage` folder while the server is stopped. Start the server again from the same installation folder to continue the saved universe.

## Update the server

Stop the server and back up `storage`. Open SteamCMD with the same install folder, sign in, and rerun `app_update 533830 validate`. Exit SteamCMD after the update completes and start the server again in tmux.
