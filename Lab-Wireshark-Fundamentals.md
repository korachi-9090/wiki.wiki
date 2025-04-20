# Lab: Wireshark Fundamentals

## Overview

This hands-on lab introduces Wireshark, the industry-standard network protocol analyzer. You'll learn to capture, filter, and analyze network traffic to gain insights into protocol behavior and network communications.

## Learning Objectives

By the end of this lab, you will be able to:
1. Install and configure Wireshark
2. Capture live network traffic
3. Navigate the Wireshark interface
4. Apply basic and advanced display filters
5. Analyze common network protocols
6. Follow TCP streams and conversations
7. Export and save capture data

## Prerequisites

* [[Network Traffic Analysis Fundamentals|Topic-Network-Traffic-Analysis-Fundamentals]]
* [[Packet Structure and Protocols|Topic-Packet-Structure-and-Protocols]]
* Basic understanding of TCP/IP and networking concepts

## Required Materials

* Computer with admin/root access
* Internet connection (for installation)
* Wireshark software (will be installed during lab)
* Sample PCAP files (provided)
* Lab worksheet for documentation

## Estimated Time

90 minutes

## Lab Setup

### Part 1: Installing Wireshark

#### Windows Installation
1. Download Wireshark from [[wireshark.org](https://www.wireshark.org/download.html)](https://www.wireshark.org/download.html)
2. Run the installer with default options
3. When prompted, install WinPCap/Npcap for packet capture capability
4. Complete the installation and launch Wireshark

#### Linux Installation
1. Open terminal
2. Install Wireshark using the package manager:
   ```
   sudo apt update
   sudo apt install wireshark
   ```
3. Configure non-root packet capture (recommended):
   ```
   sudo usermod -a -G wireshark $USER
   ```
4. Log out and log back in for group changes to take effect
5. Launch Wireshark

#### macOS Installation
1. Download Wireshark from [[wireshark.org](https://www.wireshark.org/download.html)](https://www.wireshark.org/download.html)
2. Open the DMG file and drag Wireshark to Applications
3. Launch Wireshark (you may need to approve security exceptions)

### Part 2: Exploring the Wireshark Interface

Launch Wireshark and familiarize yourself with its interface:

1. **Main Toolbar**: Contains icons for common functions
2. **Filter Bar**: Located below the toolbar for entering display filters
3. **Packet List Pane**: Shows summary of captured packets
4. **Packet Details Pane**: Shows detailed protocol information for selected packet
5. **Packet Bytes Pane**: Shows raw hex and ASCII data of selected packet
6. **Status Bar**: Shows capture file information and statistics

## Lab Tasks

### Part 3: Capturing Live Traffic

1. Click the capture options button (gear icon) in the toolbar
2. Select a network interface (typically your main Ethernet or Wi-Fi adapter)
3. Verify "Capture packets in promiscuous mode" is checked
4. Click "Start" to begin capturing
5. Generate some network traffic:
   * Browse to several websites
   * Ping a few hosts
   * Connect to services like email
6. After capturing for 2-3 minutes, click the stop button (red square)
7. Save the capture file (File > Save As) with an appropriate name

### Part 4: Basic Display Filtering

1. Load the capture file you just created
2. Practice applying these basic filters:
   * `http` - Show only HTTP traffic
   * `dns` - Show only DNS traffic
   * `tcp.port == 443` - Show only HTTPS traffic
   * `ip.addr == 8.8.8.8` - Show traffic to/from Google DNS
   * `icmp` - Show only ICMP (ping) traffic
3. Apply the filters by typing them in the display filter bar and pressing Enter
4. Document how many packets match each filter
5. Clear filters by clicking the "Clear" button (X) next to the filter bar

### Part 5: Analyzing Protocol Behavior

#### HTTP Analysis
1. Apply the filter: `http`
2. Find and select an HTTP GET request packet
3. In the packet details pane, expand the HTTP protocol section
4. Examine the request method, URI, and headers
5. Find the corresponding HTTP response
6. Examine the response code, headers, and content type
7. Document the HTTP transaction details

#### DNS Analysis
1. Apply the filter: `dns`
2. Find a DNS query packet
3. Examine the queried domain name
4. Find the corresponding DNS response
5. Identify the response type (A, AAAA, CNAME, etc.)
6. Document the IP addresses returned
7. Calculate how long the DNS resolution took

#### TCP Handshake Analysis
1. Apply a filter for TCP traffic to a specific website you visited:
   `tcp.port == 80 && ip.addr == x.x.x.x` (replace with actual IP)
2. Find the 3-way handshake packets (SYN, SYN-ACK, ACK)
3. Identify the distinguishing flags in each packet
4. Document the sequence and acknowledgment numbers

### Part 6: Following TCP Streams

1. Apply a filter for HTTP traffic: `http`
2. Right-click on an HTTP packet and select "Follow" > "TCP Stream"
3. Observe the reassembled TCP session in a new window
4. Notice the client request (red) and server response (blue)
5. Examine the raw content of the communication
6. Try different stream display options: ASCII, Hex Dump, C Arrays, Raw
7. Close the stream window when done

### Part 7: Advanced Display Filtering

Practice creating more complex filters:

1. HTTP traffic from a specific IP:
   `http && ip.src == x.x.x.x` (use an IP from your capture)

2. DNS queries for specific domains:
   `dns.qry.name contains "google"`

3. Failed HTTP requests:
   `http.response.code >= 400`

4. TCP retransmissions:
   `tcp.analysis.retransmission`

5. Combine filters with logical operators:
   `(dns || http) && !(ip.addr == 192.168.1.1)`

Document the results of each filter.

### Part 8: Packet Coloring and Marking

1. Right-click a packet and select "Mark Packet"
2. Mark several packets of interest
3. View the "Edit" menu and select "Colorize Conversation"
4. Try different coloring options (e.g., by TCP/UDP port, by host)
5. Explore the built-in coloring rules: View > Coloring Rules

### Part 9: Statistics and Analysis Tools

Explore Wireshark's analysis capabilities:

1. Statistics > Protocol Hierarchy
   * Document the percentage breakdown of protocols

2. Statistics > Conversations
   * Examine TCP, UDP, and IP conversations
   * Sort by bytes to find the largest data transfers

3. Statistics > HTTP > Packet Counter
   * Review HTTP response codes and request methods

4. Statistics > Flow Graph
   * Select a TCP conversation
   * View the flow graph to visualize the communication

### Part 10: Working with Capture Files

1. Open one of the provided sample PCAP files
2. Export specific packets:
   * Apply a filter of your choice
   * File > Export Specified Packets
   * Save only the displayed packets

3. Export packet dissections:
   * File > Export Packet Dissections > As Plain Text
   * Select packets to include

4. Merge capture files:
   * File > Merge
   * Select multiple capture files to combine

## Documentation Requirements

Complete the following documentation:

1. **Capture Summary**:
   * Number of packets captured
   * Time duration of capture
   * Breakdown of protocols observed
   * Most active conversations

2. **Protocol Analysis**:
   * HTTP transaction details
   * DNS query/response examples
   * TCP handshake components
   * Any anomalies or errors observed

3. **Filter Results**:
   * Results of each applied filter
   * Interesting patterns discovered
   * Traffic statistics for filtered results

## Troubleshooting

* **No Packets Captured**: Check interface selection, network connectivity, and permissions
* **Cannot See HTTP Traffic**: Many sites now use HTTPS (filter for tcp.port == 443 instead)
* **Permission Issues**: Ensure proper permissions for capture (run as admin/root or add user to appropriate group)
* **Filter Syntax Errors**: Check syntax in the filter bar (red background indicates error)
* **Performance Issues**: Try capturing smaller amounts of data or use capture filters

## Additional Challenges

1. Create a complex display filter that identifies potential port scanning behavior
2. Analyze TLS handshakes and certificate exchanges
3. Use Wireshark's expert information system (Analyze > Expert Information)
4. Create a custom coloring rule for specific traffic patterns
5. Export packet data to CSV and analyze it in a spreadsheet

## Conclusion

In this lab, you've learned the fundamentals of using Wireshark for network traffic analysis. These skills are essential for network troubleshooting, security monitoring, and protocol analysis. As you continue developing these skills, you'll be able to identify more complex network behaviors and security issues.

## Submission Requirements

Submit the following items:
1. Saved capture file from your live capture
2. Screenshots of key findings
3. Completed protocol analysis worksheet
4. Responses to the lab questions
5. A brief summary of what you learned

## Next Steps

* [[Lab: Network Traffic Capture and Analysis|Lab-Network-Traffic-Capture-and-Analysis]]
* [[Lab: Analyzing Malicious Traffic|Lab-Analyzing-Malicious-Traffic]]

---

[[Back to Course: Packet Analysis & Threat Hunting|Course-Packet-Analysis-and-Threat-Hunting]]