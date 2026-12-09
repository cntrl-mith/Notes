---
aliases:
  - 
draft: true
tags:
  - SNA
  - computer-architecture
---
## Package Management
### Package Managers
- software designed to help install, uninstall, maintain & remove **pre-compiled** software from [[#Software Repositories|software repositories]].
- Convenient.
- Works on most hardware.

**RedHat Package Managers**:
- Red Hat Package Manager (RPM)
  Older with basic management features.
- Yellow Dog Update Manager (YUM)
  Includes [[#Software Dependencies|dependency]] management.
- Dandified YUM (DNF)
  Default for most RedHat-derived distros.

**Debian Package Managers:**
- dpkg
- Advanced Packaging Tool (APT)
### Software Repositories
Software repositories are storage locations hosting **pre-compiled code** with complete application and supporting files, including documentation. They're assembled for specific [[#Package Managers]], that retrieves and installs software applications & updates through repos.

They help ==maintain the software ecosystem== on your device, ensuring you have the latest features, bug fixes and patches. It's not dissimilar from the *app stores* on mobile devices, tailored for Linux.

![[Software Repositories.png|400]]
### Software Dependencies
Some software need other, supporting software to function i.e. they're *dependent* on other software. Package managers alert us to missing dependencies and may **automatically install** dependencies along with the requested software.
### Compiling SOurce Code
Compilers help translate human-readable source code into binary machine language.

Compiling from ==source code== allows for:
- **Transparency** of application features for security.
- The option to **enable or disable** features.
- **Modding** applications.

![[Compiling Source Code.png|400]]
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
- pronounced and sometimes called "*scuzzy*"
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
### Partitioning Definition
- Dividing a physical storage device into **logical sections** called partitions.
- Each **partition** becomes entirely independent, it's basically the same as having split your SSD into two smaller ones.
### Reasons to Partition
- **Better Organisation**
  Keep system files, applications, and personal data separate.
- **Multiple Operating Systems**
  Install Windows and Linux on the same drive.
- **Improved Performances**
  Reduce file fragmentation and improve read/write speeds.
- **Backup & Recovery**
  Isolate data to prevent loss in case of OS failure.
- **Security**
  A partition can be encrypted for sensitive data.
### Partition Types
- **Primary Partition**
  The main partition that can store an OS and boot files.
- **Extended Partition**
  Special type of partition that contains *multiple* logical partitions (since a disk can only have 4 primary partitions in MBR format).
- **Logical Partition**
  Created within an extended partition to store data separately.
### Partitioning Schemes
#### Master Boot Record (MBR)
Supports up to 4 primary partitions, max disk size 2TB.
#### GUID Partition Table (GPT)
SUpports **unlimited** partitions, max disk size 9.4 ZB (zettabytes), better for modern systems.
### Associated Commands
### Linux Partitioning
Before you can start using a filesystem, you need to mount it on the filesystem tree at a **mount point**. This is simply a directory (which may or may not be empty) where the filesystem is to be grafted on. Sometimes, you may need to create the directory if it does not already exist.

> [!Warning] Mounting on Non-Empty Directory
> If you mount a filesystem on a non-empty directory, the former contents of that directory are **covered up and inaccessible** until the filesystem is unmounted. Thus, mount points are usually empty.
## Boot Disk


![[Linux Boot Process.png|150x400]]
### BIOS

### Master Boot Record
### EFI Partition
### Boot Loader
### BIOS vs UEFI (Firmware Evolution)
### MBR vs GPT (Partitioning Evolution)