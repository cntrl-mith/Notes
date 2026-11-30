---
aliases:
  - Hypervisor
  - bare-metal
  - hosted
draft: true
tags:
  - SNA
  - computer-architecture
  - Linux
---
## Virtualisation
### Hypervisor
### History
#### IBM VM/370
### Types
- **Desktop** Virtualisation
  ex: VMWare workstation (local), Citrix XenDesktop (Centralised)
- **Application** Virtualisation
- **Network** Virtualisation
- **Storage** Virtualisation
- **Server** Virtualisation
- **Data** Virtualisation
### Benefits
- more flexible & efficient allocation of resources
- enhance development productivity
- lowers the cost of IT infrastructure
- remote access and rapid scalability
- high availability and disaster recovery
- Pay per-use of the IT infrastructure on demand.
- Enables running multiple operating systems.
### Common Uses
## CHoosing the Best Linux Distribution for Virtual Machines
1. **System Requirements**
2. **Performance**
3. **Security**
4. **Support**
## Virtualisation Architecture Types
### Hosted Architecture
- installed as **application** on the existing host OS
- small context-switching driver
- leverages host OS I/O stack and resource management
- *ex:* VMWare Player/Workstation/Server, Microsoft Virtual PC/Server, Parallels Desktop
### Bare-Metal Architecture
- installed **directly** on hardware
- preferred architecture for high-end servers
- *ex:* VMWare ESX Server, Xen, Microsoft Viridian (2008)