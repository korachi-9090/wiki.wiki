# Lab: Creating Virtual Machines

## Overview

This hands-on lab will guide you through the process of creating virtual machines (VMs) using a Type 2 hypervisor. You'll create both Windows and Linux virtual machines that will form the foundation of your cybersecurity lab environment.

## Learning Objectives

By the end of this lab, you will be able to:
1. Install a Type 2 hypervisor (VMware Workstation/Player or VirtualBox)
2. Create a Windows virtual machine
3. Create a Linux virtual machine
4. Configure basic VM settings
5. Take and restore VM snapshots

## Prerequisites

* [[Term-Hypervisor]] concepts
* [[Term-Operating-System]] basics
* Computer with virtualization capability enabled in BIOS/UEFI

## Required Materials

* Computer with at least 8GB RAM, 50GB free disk space, and multi-core processor
* [[Tool-VMware|VMware Workstation/Player]] or [[Tool-VirtualBox|VirtualBox]] installation files
* Windows 10/11 ISO file (provided)
* Ubuntu Linux ISO file (provided)

## Estimated Time

90-120 minutes

## Lab Setup

### Part 1: Installing the Hypervisor

#### For VMware Workstation/Player:
1. Download VMware Workstation Player (free for non-commercial use)
2. Run the installer and follow the prompts
3. Restart your computer after installation
4. Launch VMware and verify it runs correctly

#### For VirtualBox:
1. Download VirtualBox from the official website
2. Run the installer and follow the prompts
3. Install the VirtualBox Extension Pack
4. Restart your computer after installation
5. Launch VirtualBox and verify it runs correctly

### Part 2: Creating a Windows VM

1. Launch your hypervisor
2. Select "Create a New Virtual Machine" or equivalent
3. Select "Typical" configuration
4. Browse to your Windows ISO file
5. Enter personalization information (name, username, password)
6. Name your VM "Windows-Security-Lab"
7. Specify VM location (use SSD if available)
8. Allocate disk space (minimum 40GB, thin provisioning recommended)
9. Customize hardware:
   * Memory: 4GB (4096MB) minimum
   * Processors: 2 cores minimum
   * Network: NAT
10. Complete the wizard and start the VM
11. Follow Windows installation prompts
12. Install hypervisor tools/guest additions after Windows setup completes

### Part 3: Creating a Linux VM

1. Return to your hypervisor
2. Select "Create a New Virtual Machine" or equivalent
3. Select "Typical" configuration
4. Browse to your Ubuntu ISO file
5. Enter personalization information
6. Name your VM "Linux-Security-Lab"
7. Specify VM location
8. Allocate disk space (minimum 20GB)
9. Customize hardware:
   * Memory: 2GB (2048MB) minimum
   * Processors: 2 cores minimum
   * Network: NAT
10. Complete the wizard and start the VM
11. Follow Ubuntu installation prompts
12. Install hypervisor tools/guest additions after Ubuntu setup completes

### Part 4: Taking Snapshots

1. With your Windows VM powered off, take a snapshot named "Fresh Install"
2. Start your Windows VM and install a web browser of your choice
3. Take another snapshot named "Browser Installed"
4. Repeat the process for your Linux VM

## Verification Steps

Ensure your lab setup is correct by checking the following:

1. Both VMs can boot successfully
2. Both VMs have network connectivity (can access the internet)
3. Both VMs have hypervisor tools/guest additions installed
4. Snapshots are created and can be restored
5. VMs have the correct amount of RAM and disk space allocated

## Troubleshooting

* **VM won't start**: Check if virtualization is enabled in your BIOS/UEFI
* **Performance issues**: Ensure you've allocated appropriate resources
* **Network problems**: Verify network adapter settings
* **Screen resolution issues**: Install/reinstall guest additions/tools

## Conclusion

In this lab, you've successfully created the foundation for your cybersecurity testing environment by setting up Windows and Linux virtual machines. These VMs will be used throughout the program for various security exercises and scenarios.

## Next Steps

* [[Lab-Virtual-Network-Configuration]]
* [[Lab-Installing-Security-Tools]]

---

[[Module-Virtualization-Technologies]]