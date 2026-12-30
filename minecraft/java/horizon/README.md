# Horizon

[Horizon](https://playhorizon.dev) is Minecraft: Java Edition rewritten in Rust. This egg runs its dedicated server, a native program that does not need Java.

- [GitHub](https://github.com/horizon-rust/horizon)
- [Hosting documentation](https://playhorizon.dev/docs/hosting)

## Requirements

- An x86-64 node. Horizon has no Linux ARM64 server installer at the moment.
- Game files prepared from your own copy of Minecraft: Java Edition. The egg does not download anything from Mojang.

## Setup

1. Create the server with **Accept the Minecraft EULA** set to `true`. The install stops if it is `false`.
2. On your own computer, prepare the game files as described in the [hosting documentation](https://playhorizon.dev/docs/hosting).
3. Upload the contents of the prepared version folder to `resources/`.
4. Start the server.

The world, whitelist, operator and online mode variables are only used when `server.toml` is first created. Edit `server.toml` to change them later. The port always follows the primary allocation.

## Updating

Reinstall the server. This replaces the `horizon/` folder and keeps your worlds, `server.toml` and `resources/`.

## Server Ports

| Port  | default |
|-------|---------|
| Game  | 25565   |
