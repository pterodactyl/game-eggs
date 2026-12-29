# Crystal Playerbots

[Crystal Playerbots](https://github.com/1LineAtaTime/crystal-bots-with-cast) is a fork of the Tibia server [Crystal Server](https://github.com/zimbadev/crystalserver) with bots that play like people: they hunt, trade, chat, form parties and fight. The egg installs the server, its world map and a database with 997 bots.

## Authors / Contributors

<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
    <tr>
        <td align="center">
            <a href="https://github.com/1LineAtaTime">
                <img src="https://avatars.githubusercontent.com/u/3859050" width="50px;" alt=""/><br /><sub><b>1LineAtaTime</b></sub>
            </a>
            <br />
            <a href="https://github.com/pterodactyl/game-eggs/commits?author=1LineAtaTime" title="Codes">💻</a>
            <a href="https://github.com/pterodactyl/game-eggs/commits?author=1LineAtaTime" title="Maintains">🔨</a>
        </td>
    </tr>
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

## Server Requirements

| Resource | Recommended |
|----------|-------------|
| RAM | 3GB for 200 bots |
| Disk | 2GB, plus the database |
| CPU | x86-64 |
| Database | MariaDB (recommended) or MySQL 8 |

There is no ARM build.

## Installation

The server needs a database, and Pterodactyl can only create one after the server exists. That is why the installation has two steps.

1. The panel administrator creates the server with **two allocations** (an allocation is an IP address and a port): the primary one for the game and a second one for the login. The server also needs a database limit of at least 1. Set **Server Address** to the public IP address of the server, **Login Port** to the port of the second allocation, and choose an **Admin Password**. The installation ends with `NO DATABASE YET`.
2. Open the **Databases** tab and click **New Database**. Type any name and leave "Connections From" empty.
3. Open the **Startup** tab and fill in the five **Database** variables. In the Databases tab, the title of the row is the **Database Name** (such as `s1_tibia`). Click the eye button to see the rest: **Endpoint** is `host:port`, then the user name and password.
4. Open the **Settings** tab and click **Reinstall Server**. The installation now imports the database.
5. Start the server. It takes about 40 seconds.

The panel shows the installation as finished even if it failed. The output of the installation is only visible to administrators: live in the console, and later on the node in `/var/log/pterodactyl/install/<server uuid>.log`. See [Troubleshooting](#troubleshooting) for what you see without it.

### MySQL 8

MySQL 8 does not let a normal user import the triggers of this server and stops with `ERROR 1419`. The administrator of the database host has to allow it once:

```sql
SET PERSIST log_bin_trust_function_creators = 1;
```

Then delete the database, which is half filled, create a new one, update the **Database** variables and reinstall. MariaDB does not need this unless its binary log is on.

## Server Ports

| Port | Default | Protocol | Purpose |
|------|---------|----------|---------|
| Game | primary allocation | TCP | Game world |
| Login | 8080 | TCP | Web login (HTTP). Needs its own allocation |
| Status | 7171 | TCP | Optional. Lets server lists show your server. Needs its own allocation only for that |

## Connecting

The server accepts client version **15.30**, for example with [CrystalOTC](https://github.com/zimbadev/CrystalOTC). A normal Tibia client can not connect. CrystalOTC does not include the game graphics: download them as described in its [README](https://github.com/zimbadev/CrystalOTC#game-assets-datathings).

In the login window of the client, enter:

| Field | Value |
|-------|-------|
| Server | `http://<Server Address>/login` |
| Port | your **Login Port** |
| Client Version | `1530` |
| Enable HTTP login | on |

Log in with the account `@god` and your **Admin Password**. Players need their own accounts. The server has no registration, so create them with a website such as [MyAAC](https://github.com/slawkens/myaac) on the same database.

The login uses the [OpenTibiaBR login server](https://github.com/opentibiabr/login-server), which runs next to the game server and writes to `login-server.log`. It uses plain HTTP, so passwords are not encrypted on the way. To use HTTPS, put it behind your own reverse proxy.

## Variables

| Variable | Description |
|----------|-------------|
| Server Name | Name of the server and of its world. |
| Server Address | Public IP address that players connect to. The client receives it after the login, so a wrong address shows the character list but fails to enter the game. |
| Login Port, Status Port | See [Server Ports](#server-ports). |
| Max Players | 0 = no limit. |
| Bots Online | How many bots play at the same time, 0 to 997. More bots need more memory and CPU. |
| Admin Password | Password of the `@god` account, 8 to 64 characters. Only used when the database is imported. Changing it later has no effect. |
| Database Host, Port, Name, User, Password | From the Databases tab. |

These values are written to `config.lua` at every start. Change everything else in `config.lua` itself: it is kept when you reinstall.

## Updating

Make a backup in the **Backups** tab first. It holds the files but not the database, so ask your administrator for a copy of that. Then stop the server and click **Reinstall Server** in the **Settings** tab. It downloads the latest build and runs only the database updates that are new. Before it changes the database it saves a copy as `database-before-update-<date>.sql.gz`.

The `data` folders are replaced, so your own changes to scripts and maps are lost. `config.lua`, `key.pem` and the database are kept. New settings are listed in `config.lua.dist`.

## Beta builds

This egg installs the `ci-beta` release, which is built automatically from the `beta` branch. It has the newest features and fixes, but it is not tested like a normal release. The checksums of the download are verified.

## Troubleshooting

* **`Failed to connect to database`** in the console, or `NO DATABASE YET` in the installation log: steps 2 to 4 of the [installation](#installation) are missing.
* **`./crystalserver: No such file or directory`** in the console: the last installation failed. The installation log ends with the reason, usually a wrong database value or `ERROR 1419` (see [MySQL 8](#mysql-8)). Fix it and reinstall.
* **`This database is from an unfinished import or from another egg`** in the installation log: usually an earlier import failed. Fix the cause, delete the database, create a new one, update the **Database** variables and reinstall.
* **The server stays on "Starting" after an error**: it waits for a key. Read the error in the console, then stop the server.
* **No character list appears**: **Login Port** must be the port of the second allocation (see the **Network** tab). Restart the server after you change it. `login-server.log` in the **Files** tab shows the reason.
* **The character list appears, but entering the game fails**: check **Server Address**, and that the port of the primary allocation is open.
