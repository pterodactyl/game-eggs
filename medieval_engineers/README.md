# Medieval Engineers

Medieval Engineers is a sandbox game about engineering, construction and maintenance of architecture and mechanisms built with medieval technology.

Based on the Space Engineers egg from parkervcp/eggs. The server runs through Wine with .NET Framework 4.8.

**NOTE** Because of the winetricks installation (.NET 4.8), the first start of the server can take several minutes. The installer may look stuck with no console output for a while. This is normal, do not stop the server.

**NOTE** The server does not print its log to the panel console. All logs are written to `/config/*.log`. The panel marks the server as running as soon as the process starts, not when the world is fully loaded.

**SPECIAL NOTE** On install, a default config is created at `/config/MedievalEngineers-Dedicated.cfg`. On the first start the server generates a new world from the `RandomStart` scenario and keeps loading the last session on every restart after that. Everything not defined in a variable can be edited directly in the config file.

To start a fresh world, set `<IgnoreLastSession>true</IgnoreLastSession>` for one start, then set it back to `false`.

## Community Edition

The volunteer-maintained Community Edition is supported. Set the **Beta Branch** variable to `communityedition` and reinstall the server. Players must also switch the game to the Community Edition beta in Steam (Properties → Betas).

## Server Ports

Default server ports are listed below. The Game and Steam ports can be any port, but **the Steam port must be added to the server as an additional allocation**.

| Port  | default |
|-------|---------|
| Game  | 27016   |
| Steam | 8766    |

The Remote API is disabled by default.

## Minimum server settings

### RAM
This server requires about 4GB (around 2.5GB with a freshly generated world and no players).

### Disk
This server uses about 5GB of disk space.

Based on the information provided by the developer: [See here](https://www.medievalengineers.com/dedicated-servers/)
