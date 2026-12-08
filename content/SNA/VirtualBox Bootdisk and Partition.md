---
aliases:
  - 
draft: true
tags:
  - SNA
  - computer-architecture
---
## Package Management
### package Managers
- software designed to help install, uninstall, maintain & remove pre-compiled software.
- Convenient.
- Works on most hardware.
#### Red Hat Package Managers
- Red Hat Package Manager (RPM)
  Older with basic management features.
- Yellow Dog Update Manager (YUM)
  Includes [[#Software Dependencies|dependency]] management.
- Dandified YUM (DNF)
  Default for most RedHat-derived distros.
### Software Dependencies
Some software need other, supporting software to function i.e. they're dependent on other software. Package managers alert us to *missing* dependencies and may automatically install dependencies along with the requested software.
### Linux Repositories
### Compiling SOurce Code
## Storage Interfaces
We're all familiar with hardware devices like SSDs and HDDs and their differences. Storage interfaces are the **pathways** that connect the aforementioned storage device to other equipment. 

So a "SATA SSD" and a "SAS SSD" are the *same* type of storage — the difference is merely in how they connect.

![[Storage Interfaces.png|600]]
### Serial Advanced Technology Attachment (SATA)
- inexpensive
- slow
- commonly used
- ol'reliable, everyday use
### Small Computer System interface (SCSI)
- expensive
- very fast
- smaller capacity
- very scalable
### Serial Attached SCSI (SAS)
- improved version of [[#Serial Attached SCSI (SAS)]]
- very expensive
- faster transfer speed
- larger capacity
- increased flexibility
- heavy-duty tasks in enterprise environments
### Non-Volatile Memory Express (NVME)
- Unlike traditional interfaces ([[#Serial Attached SCSI (SAS)|SAS]], [[#Serial Advanced Technology Attachment (SATA)|SATA]]), takes a **direct route** to the CPU via the PCle bus.
- Minimises latency and maximises throughput by eliminating intermediary layers.
- latency-sensitive applications and high-performance computing tasks
## Partitioning
### What is Partitioning
- Dividing a physical storage device into **logical sections** called partitions.
- Each **partition** becomes entirely independent, it's basically the same as having split your SSD into two smaller SSDs.
### REasons to Partition
- **Better Organisation**
- **Multiple Operating Systems**
- **Improved Performances**
- **Backup & Recovery**
- **Security**
### partition Types
#### Primary Partition
#### Extended Partition
#### Logical Partition
### Partitioning Schemes
#### Master Boot Record (MBR)
#### GUID Partition Table (GPT)
### Linux Partitioning

## Boot Disk
### BIOS
### Master Boot Record
### EFI Partition
### Boot Loader
### BIOS vs UEFI (Firmware Evolution)
### MBR vs GPT (Partitioning Evolution)