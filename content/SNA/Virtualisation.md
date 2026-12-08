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
pothole: true
---
## Virtualisation
Virtualization means sharing a single *physical* instance of a resource or an application among multiple customers and organizations at one time. 

 It does this by assigning a **logical name** to a physical storage and providing a **pointer** to that physical resource on demand.  
- Often synonymous with hardware virtualization,
- Provides a **virtual environment** for:
	-  executing applications
	- storage
	- memory
	- networking
- **Host Machine:** the physical machine on which the virtual machine is built
- **Guest Machine:** the virtual machine being built on the host machine
- Common vendors include: *VMware*, *Microsoft*, and *Citrix*
### Hypervisor
- aka *virtual machine monitor* or *VMM*
- Software that **creates & runs** virtual machines.
- Allows one host computer to support multiple guest VMs by sharing its hardware resources like memory and processing.

![[Hypervisor.png|350]]
### History
First appearing in IBM mainframes in 1972, virtualisation allowed users to share a **batch-oriented system**. 

Then we gave it a formal definition that helped it move beyond IBM:
> 1. a VMM provides an environment for programs that is essentially identical to the original machine. 
> 2. Programs running with that environment show only minor performance decrease.
> 3. The VMM is in complete control of system resources.

It was only in the late 1990s that Intel CPUs became fast enough for researchers to try virtualising on **general-purpose PCs**. *Xen* and *VMWare* created technologies that are still used today, and now Virtualisation has expanded to many OSes, CPUs, VMMs.
%%need to look into this more%%
#### IBM VM/370
Created by **Robert Jay Creasy (1939-2005)**, ==IBM CP-40== is the *first* full virtualisation hypervisor. And IBM VM/370 is the first VM system.

![[IBM VM 370.png|500]]
%%need to add more context after looking at the wiki%%

### Types
- **Desktop** Virtualisation
  ex: VMWare workstation (local), Citrix XenDesktop (Centralised)
- **Application** Virtualisation
- **Network** Virtualisation
- **Storage** Virtualisation
- **Server** Virtualisation
- **Data** Virtualisation
### Benefits
- more flexible & efficient **resource allocation**
- enhance **development productivity**
- lowers the **cost** of IT infrastructure
- remote access and rapid **scalability**
- high **availability** and disaster recovery
- **Pay per-use** of the IT infrastructure on demand
- Enables running **multiple operating systems**
### Common Uses
- Reduce costs by **consolidating services** onto the fewest number of physical machines.
- Rapid provision of **test and development** servers; store libraries of pre-configured test machines.
- **Business continuity** since it reduces cost & complexity by encapsulating entire systems into single files replicable on other servers.
- **Enterprise Desktop** — lets us **secure unmanaged PCs** while not compromising end-user autonomy by layering a security policy in software around the guest machine rather than the host machine.
## CHoosing the Best Linux Distribution for Virtual Machines
1. **System Requirements**
   Since virtual machines are effectively parasitising your device, they need a certain amount of resources like *CPU*, *RAM*, and *disk space*. Different Linux distros have different demands, so choose one your machine can handle.
2. **Performance**
   For optimal performance, choose a linux distro **optimised** for virtualisation. Some options are *Ubuntu Server*, *Debian*, *Alpine*, *Fedora* and *Lubuntu*.
3. **Security**
   To ensure the system is secure, use a distro that provides frequent updates.
4. **Support**
   Make sure the linux distro you choose has an *active* community that can help you solve any issues.
## Virtualisation Architecture
![[Virtualisation Architecture.png|400]]
### Hosted Architecture
![[Hosted Architecture.png|400]]
- Installed as **application** on the existing host OS
- small context-switching driver.
- Leverages host OS I/O stack and resource management.
- *ex:* VMWare Player/Workstation/Server, Microsoft Virtual PC/Server, Parallels Desktop
### Bare-Metal Architecture
![[Bare-Metal Architecture.png|400]]
- Installed **directly** on hardware.
- Preferred architecture for high-end servers.
- *ex:* VMWare ESX Server, Xen, Microsoft Viridian (2008)