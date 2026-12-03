# Barotrauma

## From their [Steam Description](https://store.steampowered.com/app/602960/Barotrauma/)

Barotrauma is a 2D co-op survival horror submarine simulator, inspired by games like FTL: Faster Than Light, Rimworld, Dwarf Fortress and Space Station 13. It’s a Sci-Fi game that combines ragdoll physics and alien sea monsters with teamwork and existential fear.

## Server Ports

Ports required to run the server:

| Port       | Default |
| ---------- | ------- |
| Game Port  | 27015   |
| Query Port | 27016   |

> **WARNING:** You must edit the port and server settings in `serversettings.xml` or your server will not work properly.

## Admin Permissions

To give yourself admin permissions, either join the server and run `giveperm yourusername all` in the server console or edit `Data/clientpermissions.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<ClientPermissions>
  <Client
    name="YOUR INGAME NAME HERE"
    steamid="YOUR STEAM64ID HERE"
    preset="Admin" />
</ClientPermissions>
```

## Home & Harbor Expansion DLC

The dedicated server does **not** include the Home & Harbor DLC. To install it manually:

1. Upload the `DLC` folder from your local Barotrauma install directory to the server root.
2. Add `<package path="DLC/Home &amp; Harbor/filelist.xml" />` to `config_player.xml` (see below) and restart the server.

## Mods

Upload mods to `LocalMods/` and enable DLC or mod packages inside `<regularpackages>` in `config_player.xml`:

```xml
<config>
  <contentpackages>
    <corepackage path="Content/ContentPackages/Vanilla.xml" />
    <regularpackages>
      <!--Home & Harbor Expansion-->
      <package path="DLC/Home &amp; Harbor/filelist.xml" />
      <!--Lua For Barotrauma-->
      <package path="LocalMods/2559634234/filelist.xml" />
    </regularpackages>
  </contentpackages>
</config>
```

