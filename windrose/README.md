# Windrose
Embark on a PvE survival adventure in the Age of Piracy. Fight on land and sea, solo or with friends. Build, craft and explore vast open world filled with dark secrets. Master soulslite combat and take on challenging bosses, command your ship and plunder unspoken treasures!

## Warning
- If running in a VM, set the CPU type to host/passthrough (or equivalent) to expose full CPU features and avoid crashes such as:
Unhandled illegal instruction at address 000000014147C7F8 (thread 0154), starting debugger...

## Server Requirements
| Players | RAM  | Storage |
|---------|------|---------|
| 2       | 8GB  | 32GB SSD   |
| 4       | 12GB | 32GB SSD   |
| 10      | 16GB | 32GB  SSD  |

# Connecting to the server
Players can connect by:
- Using the Direct Connect feature, allowing you to connect to the server using your servers allocated ip:port
- Using the Invite Code set by the Invite Code variable (and password if set) the Invite Code does not work when Direct Connect is enabled.
- The Invite Code can be found in /home/container/R5/ServerDescription.json and changed in your Invite Code variable.

## Server Ports
- With the Invite Code, ports are dynamically assigned via NAT punch-through. Ensure your router supports UPnP. Disable proxy/VPN temporarily if connections fail.
- With Direct Connect it will use your servers allocated Game Port instead.

### Invite code / ICE troubleshooting

If invite-code connections fail with errors similar to:

```text
Cannot resolve addresses for host <hostname>. Status message Host not found.
Error on getting local ICE candidates for BL.
```

set the P2P Proxy Address variable to the server public IP or allocation IP instead of 127.0.0.1.

Windrose uses P2pProxyAddress as the IP address for P2P/ICE listening sockets. 127.0.0.1 may work only when the P2P proxy is intentionally internal.
