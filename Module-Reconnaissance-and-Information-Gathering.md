<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Module: Reconnaissance and Information Gathering</h1>
<p>This module covers techniques and methodologies for gathering information about target systems during the initial phase of a penetration test, including passive and active reconnaissance strategies.</p>
<h2>Module Overview</h2>
<p>Reconnaissance is the first phase of the ethical hacking process, involving the collection of information about target systems, networks, and organizations. This module explores methods for gathering intelligence without direct interaction (passive reconnaissance) and through direct probing (active reconnaissance).</p>
<h2>Topics Covered</h2>
<ul>
<li>[[Reconnaissance Fundamentals|Topic-Reconnaissance-Fundamentals]]</li>
<li>[[Open Source Intelligence (OSINT)|Topic-Open-Source-Intelligence]]</li>
<li>[[Domain and Network Information Gathering|Topic-Domain-Network-Information]]</li>
<li>[[Social Engineering Reconnaissance|Topic-Social-Engineering-Reconnaissance]]</li>
<li>[[Active Scanning Techniques|Topic-Active-Scanning-Techniques]]</li>
<li>[[Reconnaissance Tools|Topic-Reconnaissance-Tools]]</li>
</ul>
<h2>Key Concepts</h2>
<h3>The Reconnaissance Process</h3>
<p>Information gathering follows a methodical process:</p>
<ol>
<li><strong>Define Scope</strong>: Establish the boundaries of authorized reconnaissance</li>
<li><strong>Passive Reconnaissance</strong>: Gather information without interacting with targets</li>
<li><strong>Active Reconnaissance</strong>: Directly probe targets for information</li>
<li><strong>Information Analysis</strong>: Process and organize gathered intelligence</li>
<li><strong>Documentation</strong>: Record findings for later penetration testing phases</li>
</ol>
<h3>Passive vs. Active Reconnaissance</h3>
<h4>Passive Reconnaissance</h4>
<ul>
<li>Collects information without directly interacting with the target</li>
<li>Leaves no traces or logs on target systems</li>
<li>Sources include public records, websites, search engines, social media</li>
<li>Lower risk of detection</li>
</ul>
<h4>Active Reconnaissance</h4>
<ul>
<li>Involves direct interaction with target systems</li>
<li>May generate logs or alerts on target systems</li>
<li>Techniques include port scanning, service enumeration, active fingerprinting</li>
<li>Higher risk of detection</li>
</ul>
<h3>Information Types and Sources</h3>
<p>Key information targets include:</p>
<ul>
<li><strong>Network Information</strong>: IP ranges, domain names, network topology</li>
<li><strong>System Information</strong>: Operating systems, services, applications, patch levels</li>
<li><strong>Organizational Information</strong>: Employees, roles, email formats, phone numbers</li>
<li><strong>Infrastructure Details</strong>: Physical locations, security measures, third-party services</li>
<li><strong>Digital Footprint</strong>: Public documents, data leaks, cloud resources</li>
</ul>
<h2>Hands-on Activities</h2>
<ul>
<li>[[Using Search Engines for Reconnaissance|Activity-Search-Engine-Reconnaissance]]</li>
<li>[[Gathering Information with Maltego|Activity-Maltego-Information-Gathering]]</li>
<li>[[DNS Enumeration Techniques|Activity-DNS-Enumeration]]</li>
<li>[[Social Media Intelligence Gathering|Activity-Social-Media-Intelligence]]</li>
<li>[[Whois and OSINT Framework|Activity-Whois-and-OSINT-Framework]]</li>
<li>[[Network Scanning with Nmap|Activity-Nmap-Network-Scanning]]</li>
</ul>
<h2>Related Terms</h2>
<ul>
<li>[[Footprinting|Term-Footprinting]] - Process of collecting information about target systems</li>
<li>[[OSINT|Term-OSINT]] - Open Source Intelligence</li>
<li>[[Enumeration|Term-Enumeration]] - Process of extracting usernames, machine names, shares</li>
<li>[[DNS Reconnaissance|Term-DNS-Reconnaissance]] - Gathering information through DNS records</li>
<li>[[Google Dorking|Term-Google-Dorking]] - Advanced search techniques using Google</li>
<li>[[Social Engineering|Term-Social-Engineering]] - Manipulating people to divulge information</li>
<li>[[Port Scanning|Term-Port-Scanning]] - Probing network ports to identify services</li>
</ul>
<h2>Visual References</h2>
<ul>
<li>[[Reconnaissance Process Flowchart|Diagram-Reconnaissance-Process]]</li>
<li>[[Information Gathering Mind Map|Diagram-Information-Gathering-Mind-Map]]</li>
<li>[[Passive vs Active Recon Techniques|Diagram-Passive-vs-Active-Recon]]</li>
<li>[[OSINT Framework|Diagram-OSINT-Framework]]</li>
</ul>
<h2>Reconnaissance Tools</h2>

Tool | Purpose | Type
-- | -- | --
Google | Search engine reconnaissance | Passive
theHarvester | Email, subdomain, host harvesting | Passive
Maltego | Visual link analysis | Passive/Active
Shodan | IoT and exposed device search | Passive
Recon-ng | Web reconnaissance framework | Passive/Active
Nmap | Network scanning and enumeration | Active
DNSRecon | DNS enumeration | Active
Sublist3r | Subdomain enumeration | Passive


<h2>Assessment</h2>
<ul>
<li>Complete [[Passive Reconnaissance Challenge|Assessment-Passive-Reconnaissance]]</li>
<li>Complete [[Active Scanning Lab|Assessment-Active-Scanning]]</li>
<li>Complete [[Information Gathering Report|Assessment-Information-Gathering-Report]]</li>
</ul>
<h2>Ethical and Legal Considerations</h2>
<p>Even during reconnaissance, ethical hackers must:</p>
<ul>
<li>Stay within the defined scope of engagement</li>
<li>Comply with applicable laws and regulations</li>
<li>Respect privacy and confidentiality</li>
<li>Document all activities for transparency</li>
<li>Avoid aggressive techniques that could disrupt operations</li>
<li>Obtain proper authorization before active scanning</li>
</ul>
<hr>
<p>[[Back to Course: Cyber Offense: Ethical Hacking I|Course-Cyber-Offense-Ethical-Hacking-I]] | [[Next Module: Vulnerability Scanning and Assessment|Module-Vulnerability-Scanning-and-Assessment]]</p></body></html><!--EndFragment-->
</body>
</html>