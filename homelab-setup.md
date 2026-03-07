# Home Lab Setup

My actual home network, not a hypothetical diagram. Everything here is stuff I've set up, broken, fixed, and learned from.

## Network

- Private subnet with static IPs assigned to all lab machines
- Standard consumer gateway/router

## Machines

### MUDKAT (primary workstation)
- **IP:** DHCP
- **OS:** Windows 11 Pro
- **Hardware:** Ryzen 9 7900X, NVIDIA RTX 5070, 64GB DDR5-6000
- **Role:** Main workstation. Runs VMs, Claude Code, development tools, everything.
- **VMs:**
  - Kali Linux (VirtualBox) -- pentesting, CTF work, tool practice
  - Ubuntu (VirtualBox) -- Linux practice, scripting

### Raspberry Pi 5 8GB
- **IP:** Static
- **OS:** Raspberry Pi OS (64-bit, Bookworm)
- **Hardware:** Pi 5 8GB + 7" DSI touchscreen (800x480)
- **Role:** NOC dashboard kiosk. Runs Grafana, Uptime Kuma, and Pi-hole in a custom Electron app ([mudkat-kiosk](https://github.com/Brave-Tip691/mudkat-kiosk)). Always on, mounted next to the desk.
- **Services:**
  - Grafana (port 3000) -- node exporter metrics
  - Uptime Kuma (port 3001) -- service uptime monitoring
  - Pi-hole (port 80) -- DNS filtering (currently on Pi, planned migration to Spiker)

### Spiker T4 Pro mini PC
- **IP:** Static
- **OS:** Ubuntu Server (headless)
- **Role:** Planned dedicated server. This is where Pi-hole + Unbound recursive DNS will live permanently. Set up headless with static IP, SSH-only access.
- **Planned services:**
  - Pi-hole + Unbound (recursive DNS, no upstream forwarding)
  - Possibly more as the lab grows

### jeff-linux-lab
- **IP:** Static
- **OS:** Linux (desktop)
- **Role:** General Linux practice machine. Command line work, scripting, breaking things and fixing them. Where I run Claude Code for most projects.

## What I've Actually Done So Far

1. **Feb 2026** -- Started with VirtualBox + Kali on MUDKAT. Got bridged networking working after NAT refused to route. First Metasploit and Nmap practice.
2. **Feb-Mar 2026** -- Set up the Pi 5 as a dashboard kiosk. Grafana + Uptime Kuma + Pi-hole all running on it. Built a custom Electron app to rotate between them on the touchscreen.
3. **Mar 2026** -- Spiker T4 Pro set up with Ubuntu Server, static IP, headless SSH. Pi-hole + Unbound migration planned.
4. **Ongoing** -- TryHackMe rooms, Python scripting, cert studying.

## Lessons Learned

- Bridged adapter > NAT for lab VMs if you want them on the real network
- Pi DSI touchscreen + Electron + disabled GPU = pointer events, not touch events. Cost me three rounds of debugging.
- Static IPs on everything or you'll lose track of what's where
- Headless server setup is worth learning early -- not everything needs a monitor
