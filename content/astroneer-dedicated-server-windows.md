+++
title = "Setting up an Astroneer server on Windows"
tags = ["Astroneer", "guide", "windows"]
description_file = "descriptions/astroneer-dedicated-server-windows.txt"
+++

Host an Astroneer Dedicated Server on the same Windows PC as your playit agent. You'll use the Steam version of [Astroneer](https://store.steampowered.com/app/361420/ASTRONEER/) to test the connection.

## Install the dedicated server

1. In your Steam Library, open the filter above the game list and enable **Tools**. Search for **Astroneer Dedicated Server** and install it.
2. Right-click **Astroneer Dedicated Server** and choose **Manage > Browse local files**. You should see `AstroServer.exe`. If you see `Astro.exe`, you've opened the game folder.
3. For a new server, run `AstroServer.exe` once. Wait for `Engine.ini` and `AstroServerSettings.ini` to appear in `Astro\Saved\Config\WindowsServer`. Keep this folder open.
4. Stop the server before editing. If you launched it through Steam, use **Stop** in the server's Library entry. Check **Task Manager > Details** and wait until the AstroServer processes are gone. For an existing world, save and shut down normally, then back up the entire `Astro\Saved` folder.

## Create a UDP tunnel

1. [Download playit](https://playit.gg/download) on the server PC. Run the agent and follow its link to connect it to your account.
2. Open [Tunnels](https://playit.gg/account/tunnels), select **New Tunnel**, choose the online agent on that PC and click **Continue**.
3. Under **What are you hosting?**, choose **Other software**. Enter `Astroneer`, select **UDP** and use one port. If you need an initial local port, enter `8777`. You'll update it after playit assigns the public port.
4. Review any restrictions shown. Continue back to the hosting selection and check that **Astroneer** shows **UDP**. Your port may differ from the screenshot.

{{< image src="post-img/astroneer-windows-playit-selected-udp.png" alt="Astroneer selected as Other software with UDP and an example port" >}}

5. Continue, name the tunnel `Astroneer` and choose **This computer** for the server location. Choose an automatic playit address and create the tunnel.
6. Open the tunnel. Under **Public Address**, look below the hostname for the numeric IPv4 address and port. Write down both numbers. In the screenshot, the address is `147.185.221.221:10454`.
7. Open **Origin Configuration**. Check the agent, set **Local IP** to `127.0.0.1` and change **Local Port** to the public port you just wrote down. Leave **Proxy Protocol** at **None** and save.

{{< image src="post-img/astroneer-windows-playit-origin.png" alt="Astroneer tunnel origin set to loopback, an example port, and no proxy protocol" >}}

## Configure Astroneer

Use your own tunnel values throughout. For the example above, the settings go in these places.

| Where | Setting | Example |
| --- | --- | --- |
| Origin Configuration (playit) | Local IP and port | `127.0.0.1:10454` |
| Engine.ini | Port | `10454` |
| AstroServerSettings.ini | PublicIP | `147.185.221.221` |
| Astroneer game | Server URL | `147.185.221.221:10454` |

With the server stopped, open both files in `Astro\Saved\Config\WindowsServer` with Notepad. Edit existing lines in place. If a heading is missing, add the whole example at the end of the file. If the heading already exists, add only the missing settings beneath it. Leave other settings alone.

### Engine.ini

Set `Port` to the tunnel's public port. If you see `Port=8777` and playit assigned `10454`, replace `8777` with `10454`.

```ini
[URL]
Port=10454
```

### AstroServerSettings.ini

Use just the numeric public IPv4 address for `PublicIP`. Leave out the colon and port. Choose a server name you'll recognize.

```ini
[/Script/Astro.AstroServerSettings]
PublicIP=147.185.221.221
ServerName=Astroneer
```

For a private server, set `ServerPassword` under the same heading before starting it. Save both files with **Ctrl+S**.

## Start and join

1. Return to the dedicated server folder and run `AstroServer.exe`. Keep it and the playit agent running. Check that the tunnel shows **Online**.
2. Open Astroneer from Steam. Go to **Server List > Add Dedicated Server**.
3. In **Server URL**, enter your tunnel's numeric IPv4 address and public port together, for example `147.185.221.221:10454`. Give it a nickname and click **Add Server**.
4. Select the saved entry and click **Join**. Enter the server password if prompted. If you're back at the menu, go to **CO-OP** and choose **Join Game** or **Launch** to enter the world.
5. Once you can move around in the world, give friends the same **Server URL** and any join password. Keep the server and agent running.

## If the server shows offline

- **Check the address.** Even on the host PC, use the public address in the game. In our host-PC test, the loopback entry showed offline. The public entry let us enter the world and rejoin with a marker still in place. We haven't verified a join from a second PC.
- **Check the ports.** Compare the tunnel's public port, its **Local Port** and `Port` under `[URL]`. Use the same number in all three places for this setup. Check `PublicIP` against the numeric address below the hostname.
- **Check the server process.** Open PowerShell on the server PC and run the following command while the server is running.

```powershell
Get-Process -Name 'AstroServer*' | ForEach-Object {
    Get-NetUDPEndpoint -OwningProcess $_.Id -ErrorAction SilentlyContinue |
        Select-Object LocalAddress, LocalPort, OwningProcess
}
```

Look for your assigned port in **LocalPort**. If it's missing, wait for startup to finish and check again. If you see another port, stop the server, check that you edited the dedicated server's files, then restart it. A listening port confirms the local server is ready to receive UDP traffic. Join the world to verify the tunnel.
