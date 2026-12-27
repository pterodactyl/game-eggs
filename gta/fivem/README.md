# FiveM

## Supported architecture

FiveM **ONLY** supports **amd64**. **arm64** is **NOT** supported (like Oracle free cloud)


## Note on FiveM support from Pteroadactyl

Pterodactyl will not be providing support for FiveM. You are free to run a FiveM server but no support will be provided in the Pterodactyl Discord, check the discord annoucement below for details.

Worth a read if you plan on running a FiveM server
[Pterodactyl Discord Announcement](https://discord.com/channels/122900397965705216/124919575534895105/869733533495746560)

## From the [FiveM](https://fivem.net/) Site

FiveM is a modification for Grand Theft Auto V enabling you to play multiplayer on customized dedicated servers.

## Notice

The `FIVEM_EDITION` variable picks the server to install. Reinstall the server after changing it.

* `legacy` (default): FXServer, for FiveM and RedM.
* `enhanced`: cfx-server, for FiveM on GTA V Enhanced (early access, no RedM). Cfx.re only offers its current build, so `FIVEM_VERSION` is ignored.

Players on one edition can not join a server running the other.

The `FIVEM_VERSION` variable.

* Defaults to `recommended`. `latest` is also accepted.
* Can be set to a specific build that Cfx.re still offers Ex. `38435`. Other builds fall back to `recommended`.

The `DOWNLOAD_URL` only needs to be used if they turn on ddos protection. The variable needs to point to a `fx.tar.xz` (legacy) or `cfx-server_linux_x64.tar.xz` (enhanced) file as I am too lazy to update the entire script.

## txAdmin

txAdmin is now supported and disabled by default. You set `TXADMIN_ENABLED` to `1` to enable it.

The last update to the egg changes the server to use txadmin to run. On first startup it will print a key to use to sign into the txadmin panel.
> [!WARNING]
> ### Your server will not go online until it's started from txadmin

With latest update see [txAdmin Github](https://github.com/citizenfx/txAdmin/blob/master/docs/env-config.md) some things changed.
For now this is added:
- TXHOST_TXA_PORT (Value can be changed by Admin)
- TXHOST_GAME_NAME (Value can be changed by Admin)
- TXHOST_DATA_PATH (hardcoded to /home/container/txData)
> [!NOTE]
> This Egg can also be used for REDM (Same Framework/Artifact builds/TxAdmin).
>  
> When using this egg for REDM change value of Game name : to redm.
> [!WARNING]
> Reinstall is needed to write the correct values to files for correct functioning
> 
> (if you change Game Name, fivem <-> redm after first install ! )

## Startup command

Two parts of the startup command are workarounds:

* `if ... exec < <(...)` makes Stop work. txAdmin does not read the console, so `quit` is turned into a SIGINT for txAdmin, which then stops the game server. Enhanced without txAdmin ignores commands sent to a terminal by Wings, so it reads them from a pipe.
* `4</dev/null` keeps txAdmin from hanging at startup on Enhanced when Docker blocks `io_uring`, which it does by default ([citizenfx/rfc#662](https://github.com/citizenfx/rfc/discussions/662)).

> [!NOTE]
> Servers created before this change keep their old startup command. Update it from the admin area.

## Server Ports

Ports required to run the server in a table format.

| Port    | default |
|---------|---------|
| Game    | 30110   |
| Game+1  | 30120   |
| txAdmin | 40120   |
