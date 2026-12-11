+++
title = "Setting up a FiveM server on Windows"
requires_premium = true
tags = ["FiveM", "guide", "windows"]
description_file = "descriptions/fivem-dedicated-server-windows.txt"
+++

Use File Explorer and txAdmin to set up a FiveM server for GTA V Legacy on Windows. To host on a different computer, [choose another platform](/support/fivem-dedicated-server/#choose-platform).

## Requirements

* A 64-bit Windows computer to run FXServer and the playit agent.
* [FiveM](https://fivem.net/) and GTA V Legacy on the Windows computer you will play from.
* A Cfx.re account and a [server registration key](https://portal.cfx.re/servers/registration-keys).
* An archive tool such as [7-Zip](https://www.7-zip.org/).
* A playit account with Premium for the custom TCP + UDP tunnel.

## 1. Download and extract FXServer

Open [Cfx.re Server Download](https://docs.fivem.net/docs/server-download/?os=windows&platform=legacy). Select **FiveM / RedM**, **Windows**, and **Recommended**. Click **Download** to save `server.7z`. The build number changes as Cfx.re releases updates.

{{< image src="post-img/fivem-windows-download.jpg" alt="Cfx.re download page with FiveM / RedM, Windows, and Recommended selected above the server.7z download" >}}

In File Explorer, create `C:\FiveM\server`. Open `server.7z` in 7-Zip and extract its contents into that folder. If you install somewhere else, use your folder in the remaining steps.

Open `C:\FiveM\server` and double-click **FXServer.exe**. This opens the server console and txAdmin in your browser. If the browser stays closed, open `http://127.0.0.1:40120` on the server PC. Leave the FXServer window open.

{{< image src="post-img/playit-fivem-txadmin-serverfiles.png" alt="FXServer.exe selected in File Explorer next to the citizen folder from the extracted Windows artifact" >}}

## 2. Set up txAdmin and deploy the server

### Link your account

In txAdmin, check that the setup PIN matches the one in the FXServer window. If the PIN field is empty, enter the PIN. Click **Link Account**, sign in to Cfx.re, and approve the connection. Set a txAdmin backup password, review the license agreements, and click **Register** if you agree.

### Choose the basic recipe

1. Enter **FiveM via playit.gg** as the server name, or use your own. Click **Next**.
2. Select **Popular Recipes**.

{{< image src="post-img/playit-fivem-txadmin-console-newserver-deployment_type-web.png" alt="txAdmin Deployment Type screen with Popular Recipes at the top" >}}

3. Select **FiveM Basic Server (CFX Default)**. The basic recipe runs without a database.

{{< image src="post-img/playit-fivem-txadmin-console-newserver-template-web.png" alt="txAdmin template picker with FiveM Basic Server (CFX Default) at the top" >}}

4. For **Data Location**, use the folder suggested by txAdmin. Note that path so you can find `server.cfg` later. Click **Save**, then **Go to Recipe Deployer**.
5. Review the recipe and click **Next**.

{{< image src="post-img/playit-fivem-txadmin-console-newserver-deployer-1-web.png" alt="txAdmin Review Recipe step with the Next button below the FiveM recipe" >}}

6. In **Input Parameters**, open the [Cfx.re Portal](https://portal.cfx.re/servers/registration-keys). If this server already has a registration key, open its entry and click **Copy Key**. To create a key, click the **+** tile under **Active**. Enter the server name, tagline, description, and language. Scroll down and click **Generate Key**. Open the new server entry and click **Copy Key**.

{{< image src="post-img/fivem-setup-registration-key.png" alt="Cfx Portal registration form with the required name, tagline, description, and language fields" >}}

   Return to txAdmin and paste the key into **Server Registration Key**, then click **Run Recipe**. When it finishes, click **Next**.
7. On the `server.cfg` screen, check that both endpoints use local port `30120`. Use these lines for the basic setup.

```text
endpoint_add_tcp "0.0.0.0:30120"
endpoint_add_udp "0.0.0.0:30120"
```

8. Click **Save & Run Server**. Open **Live Console**. Wait for license authentication to succeed and the default resources to start. Look for these messages, which may appear in a different order.

```text
Server license key authentication succeeded. Welcome!
Started resource basic-gamemode
```

Your configuration is `server.cfg` inside the **Data Location** folder you chose. Keep the registration key private and use a separate key for each concurrently running server.

If FiveM is installed on the server PC, open **Browse Servers**, enter `>127.0.0.1:30120` in the search box, and click **Connect**. Disconnect after your character spawns, then continue with playit.

## 3. Create the playit tunnel

1. Download the [Windows playit agent](https://playit.gg/download) on the server PC. Open it and follow its claim link. Open the playit dashboard and confirm your agent is online.
2. Open [Tunnels](https://playit.gg/account/tunnels), click **New Tunnel**, and choose **Other software**.
3. Enter **FiveM** as the game, select **TCP + UDP**, and enter `30120` in **Port your program uses**. Leave it at one port. Acknowledge the usage notice and click **Continue** in the dialog, then **Continue** in the wizard.

{{< image src="post-img/fivem-tunnel-wizard-full.png" alt="playit Other software dialog with FiveM, TCP + UDP, and local port 30120" >}}

4. Name the tunnel. Under **Computer running playit**, select the agent on your Windows server. Choose a public endpoint and click **Create tunnel**.
5. Open **Origin Configuration** on the new tunnel and check these values.

```text
Local IP: 127.0.0.1
Local Port: 30120
Proxy Protocol: None
```

The origin is where the agent sends traffic on your server computer. If you set a custom game port in `server.cfg`, use that same local port in playit for both protocols. Keep the txAdmin panel on port `40120` private.

{{< image src="post-img/fivem-windows-origin.jpg" alt="Windows FiveM tunnel with public port 10716, local port 30120, and the Windows agent" >}}

## 4. Join from FiveM

1. Copy the public hostname or IPv4 address and port from the tunnel page.
2. Open FiveM and click **Browse Servers**. If the client asks where GTA V Legacy is installed, select its `GTA5.exe` and let FiveM finish updating first. In the search box, enter `>` followed by your tunnel address and public port.

```text
>stallion-executive.tun.ply.gg:10716
```

Use your own hostname and public port. The screenshot's public port is `10716`, while the Windows server listens locally on `30120`.

{{< image src="post-img/fivem-windows-join-native.png" alt="FiveM Browse Servers with the Windows playit address entered and the matching server's Connect button visible" >}}

3. Confirm that the result shows your server, then click **Connect** or press **Enter** with the search box focused. If FiveM asks to switch game builds, let it restart and continue. Wait until your character spawns and you can move around.

{{< image src="post-img/fivem-windows-basic-gameplay.png" alt="A player spawned in Windows FiveM freeroam after joining through playit" >}}

The screenshot shows a character spawned in FiveM freeroam using the basic recipe. Share the public address and port with your players and keep FXServer and the playit agent running.

## Using Qbox or another database-backed recipe

The **FiveM Basic Server (CFX Default)** recipe works without a separate database. Frameworks like Qbox use a database to load and save characters, inventories, and other player progress. The game server connects to the database during startup and player login.

1. Before deploying Qbox, install and start a supported MariaDB release. Qbox requires MariaDB 10.9 or newer. Follow the framework's setup instructions for any other recipe. [Qbox installation guide](https://docs.qbox.re/installation)
2. In txAdmin, choose **Popular Recipes → Qbox**. In **Input Parameters**, enter the database host, port, username, password, and a new database name. Use host `127.0.0.1` if MariaDB runs on the same server. Use port `3306` if you kept MariaDB's default. Give Qbox its own database and a user with access to that database.
3. Run the recipe and check **Live Console** for database connection errors before joining. The generated `server.cfg` uses `mysql_connection_string` for the connection. Keep that setting private.

Keep MariaDB running whenever FXServer runs. Playit forwards the FiveM game port. Keep the database port private. If Qbox reports a database timeout even though FiveM finds the server, check that MariaDB is running and that the host, port, and credentials in txAdmin match your database. Back up the database before updating a framework.

### Check an existing XAMPP database

For an existing server already configured to use XAMPP, open **XAMPP Control Panel**. In the **MySQL** row, click **Start** if the database is stopped. The row turns green and shows the database port when it is running. The example uses port `3306`. XAMPP labels the module **MySQL** and bundles MariaDB. [Apache Friends Windows FAQ](https://www.apachefriends.org/faq_windows.html)

{{< image src="post-img/fivem-setup-xampp.png" alt="XAMPP Control Panel showing the MySQL module running on port 3306" >}}

Use standalone MariaDB for a new Qbox installation. Qbox does not support XAMPP.

## 5. Stop, restart, and update

In txAdmin, click **Stop** and wait for the game server to stop. Click **Start** to run it again. To shut down txAdmin too, close the FXServer window after stopping the game server. Double-click `C:\FiveM\server\FXServer.exe` to open it again.

The basic freeroam recipe starts a fresh game session on restart. If you add a framework that saves progress, follow its save procedure before stopping and back up its files and database.

1. Stop the server and close FXServer. Back up `C:\FiveM\txData` and the **Data Location** folder if it is stored separately.
2. Download the current **Recommended** Windows Legacy artifact from Cfx.re.
3. In File Explorer, rename `C:\FiveM\server` to `server-previous` or another unused backup name. Create a fresh `server` folder and extract the new archive into it.
4. Double-click `C:\FiveM\server\FXServer.exe`. Check **Live Console**, then join through the same playit address. If the new build fails, stop it before restoring the old artifact folder.

## Troubleshooting

* **txAdmin doesn't open.** In the browser on your server PC, open `http://127.0.0.1:40120`. Check that the FXServer window stayed open and look for any startup errors.
* **License authentication fails.** Open `server.cfg` in txAdmin and check `sv_licenseKey` against the registration key in your Cfx.re Portal. Save and restart after correcting it.
* **The server is missing from Browse Servers.** Start the search with `>`, then use the assigned public hostname and port. Check that the playit agent is online and the tunnel forwards both TCP and UDP to the Windows game port.
* **FiveM failed to fetch server variables.** Wait for FXServer to finish starting before connecting. If the error continues, try the local address `>127.0.0.1:30120` on the server PC and check the tunnel's origin against `server.cfg`.
* **FiveM reports an outdated server or mismatched edition.** Update the artifact and check that both the client and server use GTA V Legacy.
