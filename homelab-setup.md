# Home Lab Setup

## Environment
- Host: Windows 11
- Virtualization: Oracle VirtualBox 7.0
- Primary VM: Kali Linux 2025.4 (64-bit Debian)

## Setup Process (February 9, 2026)

### VirtualBox Installation
- Downloaded and installed VirtualBox
- Downloaded Kali Linux pre-built VirtualBox image
- Imported Kali VM successfully

### Network Configuration
- Initial setup: NAT (failed to route)
- Solution: Bridged Adapter using Realtek Gaming 2.5GbE Family Controller
- Network now functional

### Tools Verified
- Metasploit Framework v6.4.99-dev
  - 2,572 exploits available
  - 1,317 auxiliary modules
  - 1,680 payloads
- Nmap (pending first successful scan)

## Next Steps
- [ ] Complete first Nmap scan of scanme.nmap.org
- [ ] Document scan results
- [ ] Explore basic Metasploit modules
- [ ] Download practice VMs (DVWA, VulnHub)

## Resources Used
- Kali Linux documentation
- VirtualBox networking guides
- Nmap official documentation
