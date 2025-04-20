# Lab: Network Scanning with Nmap

## Overview

This hands-on lab will guide you through the process of network reconnaissance and scanning using Nmap (Network Mapper). You'll learn how to identify hosts, open ports, running services, and operating systems on a target network in a controlled environment.

## Learning Objectives

By the end of this lab, you will be able to:
1. Install and configure Nmap
2. Conduct host discovery on a network
3. Perform port scanning using various techniques
4. Identify network services and versions
5. Conduct OS fingerprinting
6. Implement NSE (Nmap Scripting Engine) scripts
7. Document and interpret scan results

## Prerequisites

* [[Reconnaissance Fundamentals|Topic-Reconnaissance-Fundamentals]]
* [[Network Fundamentals|Topic-Network-Fundamentals]]
* Basic understanding of TCP/IP and networking concepts

## Required Materials

* Computer running Linux (Kali Linux preferred)
* Nmap installed (will be verified during lab)
* Virtual lab environment with target systems
* Lab worksheet for documentation

## Estimated Time

90-120 minutes

## Lab Setup

### Part 1: Verifying Nmap Installation

1. Open a terminal in your Kali Linux VM
2. Check if Nmap is installed and verify the version:
   ```
   nmap --version
   ```
3. If not installed, install using:
   ```
   sudo apt update
   sudo apt install nmap
   ```
4. Familiarize yourself with Nmap help:
   ```
   nmap -h
   ```

### Part 2: Understanding the Lab Environment

Our lab environment consists of:
* Your Kali Linux machine (attacker)
* Target network: 192.168.1.0/24
* Several virtual machines with various operating systems
* Network services running on different ports

**IMPORTANT**: Only scan targets within the authorized lab environment. Unauthorized scanning can be illegal and unethical.

## Lab Tasks

### Part 3: Host Discovery

#### Basic Ping Scan

1. Perform a basic ping scan to discover live hosts:
   ```
   sudo nmap -sn 192.168.1.0/24
   ```
2. Document all discovered hosts in your worksheet
3. Analyze the output and identify how many hosts are active

#### ARP Scan (Layer 2 Discovery)

1. Perform an ARP scan for faster local network discovery:
   ```
   sudo nmap -PR -sn 192.168.1.0/24
   ```
2. Compare results with the previous ping scan
3. Note any differences in discovered hosts

#### No Ping Scan

1. Scan the network assuming all hosts are online:
   ```
   sudo nmap -Pn 192.168.1.0/24
   ```
2. Note how this differs from previous scans
3. Explain why this technique might be useful in certain scenarios

### Part 4: Port Scanning Techniques

#### TCP SYN Scan (Stealth Scan)

1. Perform a SYN scan on a target host:
   ```
   sudo nmap -sS 192.168.1.100
   ```
2. Document open, closed, and filtered ports
3. Explain why this is called a "stealth" scan

#### TCP Connect Scan

1. Perform a TCP connect scan:
   ```
   nmap -sT 192.168.1.100
   ```
2. Compare with the SYN scan results
3. Discuss the differences in methodology and detectability

#### UDP Scan

1. Scan for open UDP ports:
   ```
   sudo nmap -sU -F 192.168.1.100
   ```
2. Note how UDP scanning differs from TCP scanning
3. Explain why UDP scanning is typically slower

#### Comprehensive Scan

1. Perform a comprehensive scan of the target:
   ```
   sudo nmap -sS -sU -T4 -A -v 192.168.1.100
   ```
2. Document and analyze the detailed results

### Part 5: Service and Version Detection

1. Perform a service version detection scan:
   ```
   sudo nmap -sV 192.168.1.100
   ```
2. Document the services running and their versions
3. Identify potentially vulnerable service versions

### Part 6: Operating System Detection

1. Perform OS detection:
   ```
   sudo nmap -O 192.168.1.100
   ```
2. Record the suspected operating system and confidence level
3. Discuss how OS fingerprinting works and its limitations

### Part 7: Nmap Scripting Engine (NSE)

1. List available NSE scripts:
   ```
   ls /usr/share/nmap/scripts/
   ```
2. Run a vulnerability scanning script:
   ```
   sudo nmap --script vuln 192.168.1.100
   ```
3. Run a specific script for a service (e.g., for SMB):
   ```
   sudo nmap --script smb-os-discovery.nse 192.168.1.100
   ```
4. Document any vulnerabilities or interesting findings

### Part 8: Scan Timing and Performance

1. Try different timing templates:
   ```
   sudo nmap -T0 192.168.1.100 -p 22,80,443
   sudo nmap -T5 192.168.1.100 -p 22,80,443
   ```
2. Record the time difference between scans
3. Discuss the tradeoffs between speed and stealth

### Part 9: Output Formats

1. Save scan results in various formats:
   ```
   sudo nmap -sS 192.168.1.100 -oN normal.txt
   sudo nmap -sS 192.168.1.100 -oX xml.xml
   sudo nmap -sS 192.168.1.100 -oG grepable.txt
   ```
2. Examine the different output formats
3. Discuss which format would be most useful for different scenarios

## Documentation Requirements

Complete the following documentation:

1. **Host Discovery Worksheet**:
   * List of discovered hosts
   * Method used to discover each host
   * Observations about network structure

2. **Port Scanning Results**:
   * Open ports for each target
   * Services running on those ports
   * Service versions
   * Operating system information
   * Potential vulnerabilities

3. **Analysis Summary**:
   * Key findings from the scanning exercise
   * Potential security issues identified
   * Recommendations for further investigation

## Troubleshooting

* **Permission Denied**: Ensure you're running Nmap with sudo for privileged operations
* **Slow Scans**: Adjust timing parameters or scan fewer ports
* **No Hosts Found**: Check network configuration, try different discovery methods
* **Unreliable Results**: Increase scan intensity or try different scan types

## Additional Challenges

1. Attempt to evade firewalls using fragmentation:
   ```
   sudo nmap -f 192.168.1.100
   ```

2. Perform a scan with decoys to obscure the source:
   ```
   sudo nmap -D RND:5 192.168.1.100
   ```

3. Scan with custom packet timing to avoid detection:
   ```
   sudo nmap --scan-delay 1s 192.168.1.100
   ```

4. Create a custom NSE script for a specific reconnaissance task

## Conclusion

In this lab, you've learned how to use Nmap for network reconnaissance, discovering hosts, open ports, services, and operating systems. These are essential skills for network security professionals, whether performing security assessments or defending networks. Remember that these techniques should only be used in authorized environments with proper permission.

## Ethical Considerations

Network scanning without authorization is illegal in many jurisdictions and violates computer ethics. The techniques learned in this lab should only be applied:
* On networks you own
* On networks you have explicit permission to test
* In designated lab environments

## Submission Requirements

Submit the following items:
1. Completed host discovery worksheet
2. Port scanning results for all targets
3. Screenshots of key findings
4. Analysis summary with security recommendations
5. Answers to the reflection questions in the lab worksheet

## Next Steps

* [[Lab: Vulnerability Scanning with OpenVAS|Lab-Vulnerability-Scanning-with-OpenVAS]]
* [[Lab: Web Application Scanning|Lab-Web-Application-Scanning]]

---

[[Back to Course: Cyber Offense: Ethical Hacking I|Course-Cyber-Offense-Ethical-Hacking-I]]