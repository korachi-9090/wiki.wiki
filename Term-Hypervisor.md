# Term: Hypervisor

## Definition

A hypervisor is software, firmware, or hardware that creates and runs virtual machines. It allows one host computer to support multiple guest virtual machines by virtually sharing its resources, such as memory and processing.

## Detailed Explanation

Hypervisors create a virtualization layer that separates CPU, memory, and other resources from the physical hardware. This separation allows multiple operating systems to run simultaneously on the same physical machine without interfering with each other.

The hypervisor manages the system's resources, allocating what each guest operating system requires and ensuring that the guest operating systems (virtual machines) cannot disrupt each other.

## Types of Hypervisors

There are two main types of hypervisors:

1. **Type 1 (Bare Metal)**: Runs directly on the host's hardware to control the hardware and manage guest operating systems. Examples include VMware ESXi and Microsoft Hyper-V.

2. **Type 2 (Hosted)**: Runs on a conventional operating system as an application. Examples include VMware Workstation/Player and Oracle VirtualBox.

For more information, see [[Topic-Hypervisor-Types]].

## Importance in Cybersecurity

Hypervisors are crucial in cybersecurity for several reasons:

* **Isolation**: They provide isolated environments for testing malware or suspicious programs without risking the host system.
* **Snapshot Capabilities**: Allow for system state capture before testing, enabling easy system restoration after testing.
* **Lab Environments**: Enable the creation of complex networks and scenarios for training and testing without requiring extensive hardware.
* **Sandboxing**: Provide contained environments for analyzing potential threats.

## Common Hypervisor Technologies Used in This Program

* [[Tool-VMware|VMware Workstation/Player]]
* [[Tool-VirtualBox|Oracle VirtualBox]]
* [[Tool-Hyper-V|Microsoft Hyper-V]]
* [[Tool-KVM|KVM (Kernel-based Virtual Machine)]]

## Related Terms

* [[Term-Virtual-Machine]]
* [[Term-Virtualization]]
* [[Term-Hardware-Virtualization]]
* [[Term-Containerization]] (an alternative to traditional virtualization)

## Where This Term Is Used

* [[Course-Foundations-of-IT-and-Networking]]
* [[Module-Virtualization-Technologies]]
* [[Topic-Hypervisor-Types]]
* [[Lab-Creating-Virtual-Machines]]

---

[[Glossary]]