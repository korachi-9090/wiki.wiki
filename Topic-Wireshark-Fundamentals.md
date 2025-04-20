<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Topic: Wireshark Fundamentals</h1>
<p>This topic covers the fundamentals of using Wireshark, a powerful network protocol analyzer, for capturing, inspecting, and analyzing network traffic.</p>
<h2>What is Wireshark?</h2>
<p>Wireshark is an open-source network protocol analyzer that enables users to capture and interactively browse the traffic running on a computer network. It provides deep inspection capabilities for hundreds of protocols, live capture and offline analysis, standard three-pane packet browser, and cross-platform support (Windows, Linux, macOS, and more).</p>
<p>Originally named Ethereal, Wireshark has become the industry standard tool for network analysis, troubleshooting, and security assessment.</p>
<h2>Core Features and Capabilities</h2>
<p>Wireshark provides numerous features for network analysis:</p>
<ul>
<li><strong>Live Packet Capture</strong>: Capture packets directly from network interfaces</li>
<li><strong>Deep Packet Inspection</strong>: Examine the content and structure of captured packets</li>
<li><strong>Protocol Dissection</strong>: Decode hundreds of protocols automatically</li>
<li><strong>Filtering System</strong>: Isolate traffic based on complex criteria</li>
<li><strong>Color Coding</strong>: Visually differentiate packet types</li>
<li><strong>Statistics and Graphs</strong>: Visualize network traffic patterns</li>
<li><strong>I/O Graphs</strong>: Plot traffic volume over time</li>
<li><strong>Expert Information</strong>: Automatically identify network issues</li>
<li><strong>Export Capabilities</strong>: Save data in various formats for analysis in other tools</li>
</ul>
<h2>Wireshark Interface Overview</h2>
<p>The Wireshark user interface consists of several key components:</p>
<h3>Main Toolbar</h3>
<p>Contains icons for commonly used functions like starting/stopping captures, opening files, and applying filters.</p>
<h3>Filter Bar</h3>
<p>Allows entry of display filters to show only packets matching specific criteria.</p>
<h3>Packet List Pane</h3>
<p>Shows a summary of each packet including number, timestamp, source, destination, protocol, and info.</p>
<h3>Packet Details Pane</h3>
<p>Displays the protocol layers for the selected packet in an expandable tree format.</p>
<h3>Packet Bytes Pane</h3>
<p>Shows the raw hex and ASCII data of the selected packet.</p>
<h3>Status Bar</h3>
<p>Displays information about the capture file and selected packets.</p>
<h2>Capture Setup</h2>
<h3>Selecting Capture Interfaces</h3>
<ol>
<li>Launch Wireshark</li>
<li>Access the "Capture" menu and select "Options" (or click the gear icon)</li>
<li>Select one or more network interfaces</li>
<li>Configure capture options (promiscuous mode, buffer size, etc.)</li>
<li>Click "Start" to begin capturing</li>
</ol>
<h3>Capture Options</h3>
<p>Key capture options include:</p>
<ul>
<li><strong>Promiscuous Mode</strong>: Capture all packets on the network segment, not just those addressed to your interface</li>
<li><strong>Capture Filter</strong>: Apply Berkeley Packet Filter (BPF) syntax to capture only specific traffic</li>
<li><strong>Buffer Size</strong>: Adjust memory allocation for packet capture</li>
<li><strong>Name Resolution</strong>: Enable/disable resolution of MAC, network, and transport names</li>
<li><strong>Snaplen</strong>: Set maximum packet size to capture (complete packets or headers only)</li>
</ul>
<h3>Capture Filters vs. Display Filters</h3>
<ul>
<li>
<p><strong>Capture Filters</strong>: Applied before packets are captured, reducing system load but less flexible</p>
<ul>
<li>Use BPF syntax: <code>host 192.168.1.1</code>, <code>port 80</code>, <code>tcp</code>, etc.</li>
<li>Must be set before starting capture</li>
<li>Cannot be changed during capture</li>
</ul>
</li>
<li>
<p><strong>Display Filters</strong>: Applied to already captured packets, more powerful but don't reduce capture overhead</p>
<ul>
<li>Use Wireshark's syntax: <code>ip.addr == 192.168.1.1</code>, <code>http</code>, <code>tcp.port == 443</code>, etc.</li>
<li>Can be applied, modified, or removed at any time</li>
<li>Much more flexible and expressive than capture filters</li>
</ul>
</li>
</ul>
<h2>Navigating Captured Traffic</h2>
<h3>Packet List Navigation</h3>
<ul>
<li>Click on any packet to select it</li>
<li>Use arrow keys to move between packets</li>
<li>Sort by any column by clicking the column header</li>
<li>Right-click for context menu options</li>
<li>Use Ctrl+F to find packets containing specific content</li>
</ul>
<h3>Color Coding</h3>
<p>Wireshark uses colors to help identify packet types:</p>
<ul>
<li><strong>Light Blue</strong>: TCP traffic</li>
<li><strong>Light Green</strong>: HTTP traffic</li>
<li><strong>Yellow</strong>: DNS requests/responses</li>
<li><strong>Black</strong>: TCP packets with problems</li>
<li><strong>Red</strong>: Error packets</li>
<li><strong>Light Purple</strong>: TCP SYN/FIN packets</li>
<li><strong>Dark Gray</strong>: TCP handshake packets</li>
</ul>
<p>Colors can be customized in Preferences.</p>
<h3>Time Display Formats</h3>
<p>Wireshark offers multiple time display formats:</p>
<ul>
<li>Date and Time of Day</li>
<li>Seconds Since Beginning of Capture</li>
<li>Seconds Since Previous Packet</li>
<li>Seconds Since Previous Displayed Packet</li>
<li>UTC Date and Time</li>
</ul>
<h2>Display Filters</h2>
<p>Display filters are a powerful way to focus on specific traffic.</p>
<h3>Basic Filter Syntax</h3>
<ul>
<li>Equality: <code>ip.addr == 192.168.1.1</code></li>
<li>Inequality: <code>tcp.port != 80</code></li>
<li>Greater/Less Than: <code>frame.len &gt; 1000</code></li>
<li>Logical AND: <code>http &amp;&amp; ip.addr == 192.168.1.1</code></li>
<li>Logical OR: <code>tcp.port == 80 || tcp.port == 443</code></li>
<li>Logical NOT: <code>!dns</code></li>
<li>Contains: <code>http.request.uri contains "login"</code></li>
<li>Matches: <code>http.request.uri matches "admin\\.php"</code></li>
</ul>
<h3>Common Display Filters</h3>

Filter | Purpose
-- | --
ip.addr == 192.168.1.1 | Traffic to/from a specific IP
http | HTTP traffic only
tcp.port == 443 | HTTPS traffic
dns | DNS queries and responses
http.request.method == "POST" | HTTP POST requests
tcp.flags.syn == 1 | TCP SYN packets
ip.src == 192.168.1.1 && ip.dst == 8.8.8.8 | Traffic from specific source to destination
!arp && !dns && !icmp | Exclude common noise protocols


<h3>Filter Expression Building</h3>
<p>Wireshark provides tools to help build filters:</p>
<ul>
<li>Expression button next to the filter bar</li>
<li>Right-click on packet fields and select "Apply as Filter"</li>
<li>"Prepare a Filter" option to build filters without applying them</li>
<li>Save commonly used filters</li>
</ul>
<h2>Protocol Analysis</h2>
<h3>Protocol Hierarchy Statistics</h3>
<p>View a breakdown of protocols in the capture via:</p>
<ul>
<li>Statistics &gt; Protocol Hierarchy</li>
</ul>
<p>This shows nested protocol distribution, giving insight into network composition.</p>
<h3>Conversation Analysis</h3>
<p>View communications between specific endpoints:</p>
<ul>
<li>Statistics &gt; Conversations</li>
</ul>
<p>This shows all communications grouped by IP address pairs, TCP/UDP conversations, etc.</p>
<h3>Endpoint Analysis</h3>
<p>View statistics about specific devices:</p>
<ul>
<li>Statistics &gt; Endpoints</li>
</ul>
<p>Lists all devices in the capture with traffic statistics.</p>
<h3>Service Response Time</h3>
<p>Measure application response times:</p>
<ul>
<li>Statistics &gt; Service Response Time</li>
</ul>
<p>Shows delay between requests and responses for various protocols.</p>
<h2>Following Streams</h2>
<h3>TCP Stream Reassembly</h3>
<p>To view the complete TCP conversation:</p>
<ol>
<li>Right-click a packet</li>
<li>Select "Follow" &gt; "TCP Stream"</li>
<li>View the reassembled conversation (color-coded by direction)</li>
<li>Optionally save the stream content</li>
</ol>
<p>Similar options exist for UDP, HTTP, and TLS streams.</p>
<h2>Exporting Data</h2>
<h3>Saving Filtered Packets</h3>
<p>To save a subset of packets:</p>
<ol>
<li>Apply a display filter</li>
<li>File &gt; Export Specified Packets</li>
<li>Choose to save only displayed packets</li>
<li>Select file format (usually PCAP or PCAPNG)</li>
</ol>
<h3>Export Formats</h3>
<ul>
<li><strong>PCAP/PCAPNG</strong>: Standard packet capture formats</li>
<li><strong>CSV/TXT</strong>: Text export of packet summaries</li>
<li><strong>JSON/XML</strong>: Structured data formats</li>
<li><strong>PSML/PDML</strong>: Wireshark-specific XML formats</li>
<li><strong>C Arrays</strong>: For programming use</li>
</ul>
<h2>Advanced Features</h2>
<h3>Expert Information</h3>
<p>Wireshark's built-in analysis system flags potential issues:</p>
<ul>
<li>Analyze &gt; Expert Information</li>
</ul>
<p>Categories include:</p>
<ul>
<li>Errors (red)</li>
<li>Warnings (yellow)</li>
<li>Notes (blue)</li>
<li>Chats (informational messages)</li>
</ul>
<h3>Packet Comments</h3>
<p>Add notes to specific packets:</p>
<ol>
<li>Right-click a packet</li>
<li>Select "Add Packet Comment"</li>
<li>Enter your notes</li>
<li>Comments appear in the packet list</li>
</ol>
<h3>Name Resolution</h3>
<p>Resolve IP addresses to hostnames, MAC addresses to vendor names:</p>
<ul>
<li>Edit &gt; Preferences &gt; Name Resolution</li>
</ul>
<h3>Decode As</h3>
<p>Force Wireshark to interpret traffic as a specific protocol:</p>
<ol>
<li>Right-click a packet</li>
<li>Select "Decode As..."</li>
<li>Choose the protocol to use for interpretation</li>
<li>Apply temporarily or permanently</li>
</ol>
<h2>Practical Use Cases</h2>
<h3>Network Troubleshooting</h3>
<ul>
<li>Identify connectivity issues</li>
<li>Diagnose performance problems</li>
<li>Verify correct protocol operation</li>
<li>Track down packet loss or latency</li>
</ul>
<h3>Security Analysis</h3>
<ul>
<li>Detect suspicious traffic patterns</li>
<li>Identify malware communication</li>
<li>Analyze network-based attacks</li>
<li>Verify encryption usage</li>
<li>Monitor for data exfiltration</li>
</ul>
<h3>Application Debugging</h3>
<ul>
<li>Analyze client-server communication</li>
<li>Debug API interactions</li>
<li>Verify correct application behavior</li>
<li>Identify inefficient communication patterns</li>
</ul>
<h2>Hands-on Activities</h2>
<ul>
<li>[[Installing and Configuring Wireshark|Activity-Installing-Wireshark]]</li>
<li>[[Capturing Your First Packets|Activity-Capturing-First-Packets]]</li>
<li>[[Building Effective Display Filters|Activity-Building-Display-Filters]]</li>
<li>[[Following TCP Streams|Activity-Following-TCP-Streams]]</li>
<li>[[Analyzing Protocol Behavior|Activity-Analyzing-Protocol-Behavior]]</li>
</ul>
<hr>
<p>[[Back to Module: Network Traffic Analysis Fundamentals|Module-Network-Traffic-Analysis-Fundamentals]] | [[Next Topic: Traffic Capture Techniques|Topic-Traffic-Capture-Techniques]]</p></body></html><!--EndFragment-->
</body>
</html>