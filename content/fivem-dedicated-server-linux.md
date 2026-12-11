+++
title = "Setting up a FiveM server on Linux"
requires_premium = true
tags = ["FiveM", "guide", "linux"]
description_file = "descriptions/fivem-dedicated-server-linux.txt"
+++

This guide sets up a FiveM server for GTA V Legacy on Debian 13 x86-64 and shares it through playit.gg. Use SSH to install and start FXServer, then finish setup in the txAdmin browser panel. Cfx.re publishes Linux builds as a courtesy port. To host on a different computer, [choose another platform](/support/fivem-dedicated-server/#choose-platform).

## Requirements

* A Debian 13 x86-64 server with a regular user account and SSH access.
* A Windows PC with [FiveM](https://fivem.net/) and a working copy of GTA V Legacy to join the server.
* A Cfx.re account and a free [server registration key](https://portal.cfx.re/servers/registration-keys).
* A playit account. The custom TCP+UDP tunnel requires Premium.

## 1. Download and extract FXServer

Install the required tools from the Debian terminal.

```bash
sudo apt update
sudo apt install ca-certificates curl gnupg tar xz-utils tmux
```

`apt update` refreshes Debian's package list. `apt install` installs the TLS certificates, download and extraction tools, GPG for the playit package signing key, and tmux to keep FXServer running after SSH disconnects. `sudo` gives the package manager administrator access.

Open the [Cfx.re server downloads](https://docs.fivem.net/docs/server-download/?os=linux&platform=legacy). Select **FiveM / RedM**, **Linux**, and **Recommended**. On a Linux desktop, you can click **Download** and extract `fx.tar.xz` into `~/fivem/server` with your archive manager. For an SSH-only server, copy the download link and use the commands below.

{{< image src="post-img/fivem-linux-download.jpg" alt="Cfx.re download page with FiveM / RedM, Linux, and Recommended selected above the fx.tar.xz download" >}}

From your SSH shell, change `PASTE_LINUX_ARTIFACT_URL_HERE` to that link and run:

```bash
mkdir -p "$HOME/fivem/server"
curl --fail --location 'PASTE_LINUX_ARTIFACT_URL_HERE' -o "$HOME/fivem/fx.tar.xz" &&
  tar -xJf "$HOME/fivem/fx.tar.xz" -C "$HOME/fivem/server"
```

`mkdir -p` creates the server directory and any missing parent directories. `curl` follows redirects and saves the archive in your home directory. `&&` runs `tar` only if the download succeeds. `tar -xJf` extracts the XZ-compressed archive into the directory given by `-C`.

After extraction, `~/fivem/server/run.sh` and `~/fivem/server/alpine` should exist. Keep those files together.

## 2. Start FXServer and open txAdmin

Keep inbound TCP port `40120` private with your host or provider firewall. You'll open txAdmin through an SSH forward. Start FXServer in tmux on the Linux server.

```bash
tmux new-session -s fivem -c "$HOME/fivem/server" \
  'TXHOST_DATA_PATH="$HOME/fivem/txData" bash ./run.sh'
```

`tmux new-session -s fivem` creates a session named `fivem`. `-c` starts it in the extracted server folder. `TXHOST_DATA_PATH` keeps txAdmin settings outside the files you replace during an update. `bash ./run.sh` starts FXServer.

Wait for txAdmin to show its setup PIN and listen on port `40120`. Leave the tmux session running.

On your own computer, open a second terminal and forward the private txAdmin port over SSH:

```bash
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:40121:127.0.0.1:40120 -p SSH_PORT SSH_USER@SSH_HOST
```

`-N` keeps the SSH connection open for forwarding. `-L` connects port `40121` on your computer to txAdmin port `40120` on the server. `ExitOnForwardFailure=yes` stops SSH if it cannot set up the local listener. `-p` selects the SSH port.

Replace `SSH_PORT`, `SSH_USER`, and `SSH_HOST` with the values you use to sign in. For a server using the default SSH port, use `22`. Leave the command running and open `http://127.0.0.1:40121` in your local browser. Port `40121` here is just the browser end of the SSH forward.


## 3. Set up txAdmin and deploy the server

### Link your account

In txAdmin, check that the PIN matches the one in the server terminal. If the PIN field is empty, enter the PIN. Click **Link Account**, sign in to Cfx.re, and approve the connection. Set a txAdmin backup password, review the license agreements, and click **Register** if you agree.

### Choose the basic recipe

1. Enter **FiveM via playit.gg** as the server name, or use your own. Click **Next**.
2. Select **Popular Recipes**.

{{< image src="post-img/playit-fivem-txadmin-console-newserver-deployment_type-web.png" alt="txAdmin Deployment Type screen with Popular Recipes at the top" >}}

3. Select **FiveM Basic Server (CFX Default)**. The basic recipe runs without a database.

{{< image src="post-img/playit-fivem-txadmin-console-newserver-template-web.png" alt="FiveM Basic Server (CFX Default) in the txAdmin recipe picker" >}}

4. For **Data Location**, use the folder suggested by txAdmin under `~/fivem/txData`. Note the suggested path so you can find `server.cfg` later. To choose a different folder, keep it under the same `txData` directory. Click **Save**, then **Go to Recipe Deployer**.
5. Review the recipe and click **Next**.

{{< image src="post-img/playit-fivem-txadmin-console-newserver-deployer-1-web.png" alt="txAdmin Review Recipe step with the Next button below the FiveM recipe" >}}

6. In **Input Parameters**, open the [Cfx.re Portal](https://portal.cfx.re/servers/registration-keys). If this server already has a registration key, open its entry and click **Copy Key**. To create a key, click the **+** tile under **Active**. Enter the server name, tagline, description, and language. Scroll down and click **Generate Key**. Open the new server entry and click **Copy Key**.

{{< image src="post-img/fivem-setup-registration-key.png" alt="Cfx Portal registration form with the required name, tagline, description, and language fields" >}}

   Return to txAdmin and paste the key into **Server Registration Key**, then click **Run Recipe**. When it finishes, click **Next**.
7. On the `server.cfg` screen, check that both endpoints use local port `30120`. The standard recipe listens on all local IPv4 interfaces, so the playit agent on the same machine can reach it through `127.0.0.1`.

```text
endpoint_add_tcp "0.0.0.0:30120"
endpoint_add_udp "0.0.0.0:30120"
```

8. Click **Save & Run Server**. Open **Live Console**. Wait for license authentication to succeed and the default resources to start. Look for these messages, which may appear in a different order.

```text
Server license key authentication succeeded. Welcome!
Started resource basic-gamemode
```

Your configuration is `server.cfg` inside the **Data Location** folder you chose. Keep the registration key in that file private. Register a separate key for each server you run concurrently.


### Keep the server running after disconnecting

In tmux, press **Ctrl+B**, release both keys, then press **D**. Disconnect from SSH. Reconnect in a new terminal and attach to the session:

```bash
tmux attach -t fivem
```

`tmux attach -t fivem` reopens the existing console for the `fivem` session. If the game server stayed up, you should see the same console. Detach again to leave it running. Reopen the SSH port forward whenever you need txAdmin in your browser.

You can confirm that FXServer is listening locally on both protocols:

```bash
ss -lntup | grep -E ':30120([[:space:]]|$)'
```

`ss -lntup` lists listening TCP and UDP sockets with numeric ports and process details where available. `grep` keeps the rows for port `30120`. Look for a TCP listener and a UDP socket. Both sockets must accept connections on `127.0.0.1`. A wildcard address such as `0.0.0.0` includes loopback.


## 4. Create the playit tunnel

Install the playit agent on the same Linux server using the Debian package steps in {{< link "run-on-linux.md" >}}. If it is already installed and linked to your account, use that agent.

If you installed playit from the package repository, start the agent and run the claim setup:

```bash
sudo systemctl start playit
playit setup
```

`systemctl start playit` starts the background agent. `playit setup` opens the claim flow that links the agent to your account.

Open the claim link when it appears and sign in to playit. In the dashboard, open **Agents** and check that this server's agent is **Online**. Then open [your playit tunnels](https://playit.gg/account/tunnels) and choose **New Tunnel**.

Choose **Other software**. Enter **FiveM** as the game, select **TCP + UDP**, and enter `30120` in **Port your program uses**. Leave it set to one port. Acknowledge the usage notice and click **Continue** in the dialog. Click **Continue** again to move to the next step. Custom TCP + UDP tunnels require [playit Premium](https://playit.gg/pricing).

{{< image src="post-img/fivem-tunnel-wizard-full.png" alt="playit Other software dialog with FiveM, TCP + UDP, and local port 30120" >}}

Enter a tunnel name, then select the Linux server's agent under **Computer running playit**. Choose a public endpoint and click **Create tunnel**. In the new tunnel's **Origin Configuration** tab, confirm these settings.

```text
Local IP: 127.0.0.1
Local Port: 30120
Proxy Protocol: None
```

For **Local IP**, enter `127.0.0.1`. This tells the playit agent to connect to FXServer on the same machine. Click **Save** if you changed the settings. FiveM uses TCP and UDP on the same local port. If your server already uses a custom game port, enter that port in playit and confirm both `endpoint_add` lines use it. Keep the txAdmin panel on port `40120` private.

The screenshot shows an existing Linux server with custom local port `44280`. Use `30120` for the basic setup above.

{{< image src="post-img/fivem-linux-loopback-origin.png" alt="The Debian tunnel origin showing Local IP 127.0.0.1, custom local port 44280, and public port 36632" >}}

## 5. Join from FiveM

1. Copy the public hostname or IPv4 address and port from the tunnel page.
2. Open FiveM on your Windows PC and click **Browse Servers**. If the client asks where GTA V Legacy is installed, select its `GTA5.exe` and let FiveM finish updating first. In the search box, enter `>` followed by your tunnel address and public port.

```text
>stallion-chicago.tun.ply.gg:36632
```

Use your own hostname and public port. The screenshot uses public port `36632`. The playit dashboard assigns the public port when you create your tunnel.

{{< image src="post-img/fivem-linux-join-native.png" alt="FiveM Browse Servers with the Linux playit address entered and the matching server's Connect button visible" >}}

3. Confirm that the result shows your server, then click **Connect** or press **Enter** with the search box focused. If FiveM asks to switch game builds, let it restart and continue. Wait until your character spawns and you can move around.

{{< image src="post-img/fivem-linux-gameplay.jpg" alt="A player spawned inside an apartment after joining the Linux FiveM server through playit" >}}

The screenshot shows a Qbox session. The basic recipe spawns your character directly into freeroam.

Share your public address and port with your players. Keep FXServer and the playit agent running while anyone is playing.


## Using Qbox or another database-backed recipe

The **FiveM Basic Server (CFX Default)** recipe works without a separate database. Frameworks like Qbox use a database to load and save characters, inventories, and other player progress. The game server connects to the database during startup and player login.

1. Before deploying Qbox, install and start a supported MariaDB release. Qbox requires MariaDB 10.9 or newer. Follow the framework's setup instructions for any other recipe. [Qbox installation guide](https://docs.qbox.re/installation)
2. In txAdmin, choose **Popular Recipes → Qbox**. In **Input Parameters**, enter the database host, port, username, password, and a new database name. Use host `127.0.0.1` if MariaDB runs on the same server. Use port `3306` if you kept MariaDB's default. Give Qbox its own database and a user with access to that database.
3. Run the recipe and check **Live Console** for database connection errors before joining. The generated `server.cfg` uses `mysql_connection_string` for the connection. Keep that setting private.

Keep MariaDB running whenever FXServer runs. Playit forwards the FiveM game port. Keep the database port private. If Qbox reports a database timeout even though FiveM finds the server, check that MariaDB is running and that the host, port, and credentials in txAdmin match your database. Back up the database before updating a framework.

## 6. Stop, restart, and update

The basic freeroam recipe starts a new game session on restart. It has no general save command for player position or world progress. If you add a framework or resource that persists progress, use its save procedure and back up its files and database.

In txAdmin, click **Stop** and wait for the game server to stop. You can click **Start** while txAdmin is still open. To close txAdmin, run `tmux attach -t fivem` and press **Ctrl+C** after the game server has stopped. The tmux session closes when the launcher exits.

Back up `~/fivem/txData` while the server is stopped. This includes the recipe data saved under `txData`. Download the current recommended Linux Legacy artifact, extract it into an empty staging directory, then swap the artifact folders:

```bash
(
  set -e
  cd "$HOME/fivem"
  curl --fail --location 'PASTE_LINUX_ARTIFACT_URL_HERE' -o fx-next.tar.xz
  staging=$(mktemp -d "$PWD/server-next.XXXXXX")
  tar -xJf fx-next.tar.xz -C "$staging"
  test -f "$staging/run.sh"
  test -d "$staging/alpine"
  mv -- server "server-previous.$(date +%Y%m%d-%H%M%S)"
  mv -- "$staging" server
)
```

The parentheses keep the directory change and `set -e` in a separate shell. `mktemp -d` creates a staging folder. The two `test` commands check for the launcher and runtime directory before the first `mv` renames the current installation. The second `mv` puts the staged build in its place.

Replace the URL with the link for the updated artifact. Repeat the [tmux startup command](#2-start-fxserver-and-open-txadmin), check **Live Console**, and join again through the same public address. If the new build fails, stop it before restoring the old artifact directory.

## Troubleshooting

* **tmux reports a duplicate session.** Run `tmux attach -t fivem` and check what's running before starting another copy.
* **The txAdmin browser page doesn't load.** Confirm that FXServer is running inside tmux and the SSH forwarding command is still open on your own computer. Open local port `40121` in your browser.
* **The recipe download fails with `connect EINVAL`.** If you set `TXHOST_INTERFACE=127.0.0.1` in your launcher, remove that override and restart the tmux session before retrying. The setting can also affect txAdmin's outbound downloads. Keep `127.0.0.1` in the playit tunnel's **Local IP** field.
* **txAdmin says port `40120` is already in use.** Check whether a process is listening with `ss -lntp 'sport = :40120'`. If your old panel has stopped and the port remains unavailable, add `TXHOST_TXA_PORT=40124` to the tmux launch command. In the SSH forwarding command, change the remote port after the second `127.0.0.1` to `40124`. Keep the local browser address and the game tunnel settings the same.
* **The game server doesn't start.** Check **Live Console** for license or resource errors. Run `uname -m` to check for `x86_64`, and confirm that you extracted both `run.sh` and `alpine`.
* **The tunnel connects to the wrong server or times out.** Check that the Linux agent is online and selected, the origin uses `127.0.0.1` and the game port in `server.cfg`, and the tunnel carries both TCP and UDP with Proxy Protocol set to **None**. Use the public port shown on the tunnel details page in FiveM.
* **FiveM reports an outdated server or an edition mismatch.** Update the artifact and confirm both the server artifact and the client's game installation are for GTA V Legacy.
