# Lab: Memory Acquisition Techniques

This hands-on lab provides practical experience with different methods and tools for acquiring memory from Windows and Linux systems. Students will learn to capture memory dumps using various techniques while maintaining forensic integrity.

## Lab Overview

Memory acquisition is a critical first step in memory forensics. This lab introduces students to both software and hardware-based memory acquisition methods across different operating systems. Students will compare the advantages and limitations of each approach and learn best practices for memory capture in various scenarios.

## Learning Objectives

By completing this lab, students will be able to:

1. Execute memory acquisition using multiple tools and techniques
2. Understand the benefits and limitations of different acquisition methods
3. Validate the integrity of memory captures
4. Document the acquisition process according to forensic standards
5. Troubleshoot common memory acquisition issues

## Required Tools

* **Virtual Machines:**
  * Windows 10/11 (target system)
  * Windows Server 2019 (target system)
  * Ubuntu 22.04 LTS (target system)
  * Kali Linux (forensic workstation)

* **Acquisition Tools:**
  * FTK Imager
  * DumpIt
  * Magnet RAM Capture
  * WinPmem
  * LiME (Linux Memory Extractor)
  * Volatility Framework (for validation)
  * F-Response (for remote acquisition)

## Pre-Lab Setup

1. Create snapshots of all virtual machines in a clean state
2. Prepare a USB drive with acquisition tools (minimum 64GB)
3. Configure networking between VMs
4. Review memory acquisition theory and methodology

## Lab Tasks

### Part 1: Windows Memory Acquisition

#### Task 1.1: FTK Imager Memory Capture
1. Launch FTK Imager on the Windows 10 VM
2. Navigate to "File" > "Capture Memory"
3. Configure capture options and select destination
4. Execute memory capture and document the process
5. Verify the captured memory file

#### Task 1.2: DumpIt Memory Capture
1. Copy DumpIt to the Windows Server 2019 VM
2. Run DumpIt with administrative privileges
3. Allow the tool to complete the memory acquisition
4. Document the process and resulting files
5. Compare with the FTK Imager output

#### Task 1.3: WinPmem Command Line Acquisition
1. Copy WinPmem to the Windows 10 VM
2. Open Command Prompt with administrative privileges
3. Execute the WinPmem command with appropriate parameters
4. Add metadata to the capture using command-line flags
5. Validate the capture using Volatility

### Part 2: Linux Memory Acquisition

#### Task 2.1: LiME Kernel Module Compilation
1. Clone the LiME repository on the Ubuntu VM
2. Install necessary development packages
3. Compile the LiME kernel module
4. Document compilation options and considerations

#### Task 2.2: LiME Memory Acquisition
1. Load the LiME kernel module with appropriate parameters
2. Capture memory to a remote location over the network
3. Verify file integrity using hash values
4. Document the acquisition process

#### Task 2.3: AVML Acquisition Tool
1. Download and prepare the AVML tool
2. Execute memory acquisition with AVML
3. Compare the results with LiME acquisition
4. Document advantages and limitations

### Part 3: Remote Memory Acquisition

#### Task 3.1: F-Response Setup
1. Configure F-Response on the forensic workstation
2. Connect to the target Windows system
3. Establish a secure acquisition connection
4. Document the connection process

#### Task 3.2: Remote Memory Capture
1. Use FTK Imager to connect to the F-Response session
2. Perform remote memory acquisition
3. Document chain of custody considerations
4. Validate the captured memory image

### Part 4: Validation and Analysis

#### Task 4.1: Memory Capture Validation
1. Use Volatility to perform initial analysis of all memory captures
2. Verify that the images contain valid memory structures
3. Document any issues or anomalies discovered
4. Compare the different acquisition methods based on data quality

#### Task 4.2: Memory Capture Comparison
1. Analyze differences between capture methods
2. Document advantages and disadvantages of each method
3. Identify which method would be optimal in different scenarios
4. Create a decision flowchart for memory acquisition methods

## Deliverables

1. **Lab Report** including:
   * Detailed documentation of all acquisition procedures
   * Screenshots of key steps in the process
   * Hash values of all acquired memory dumps
   * Comparison of different acquisition methods
   * Analysis of advantages and limitations

2. **Memory Acquisition Checklist** for future investigations

3. **Troubleshooting Guide** addressing common acquisition problems

## Additional Challenges

1. Attempt memory acquisition on a system with limited resources
2. Perform acquisition on a system with anti-forensic tools installed
3. Script a complete acquisition process for automated deployment
4. Research and test a hardware-based acquisition method (if available)

## References

* SANS: Memory Forensics Cheat Sheet
* "The Art of Memory Forensics" by Michael Hale Ligh et al.
* Volatility Documentation
* "Digital Forensics and Incident Response" by Gerard Johansen

---

[[Back to Memory Forensics Fundamentals|Module-Memory-Forensics-Fundamentals]]