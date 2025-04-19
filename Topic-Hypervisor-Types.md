<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Topic: Hypervisor Types</h1>
<p>This topic covers the different types of hypervisors used in virtualization technology, their characteristics, and when to use each type.</p>
<h2>What is a Hypervisor?</h2>
<p>A [[Term-Hypervisor|hypervisor]] is software, firmware, or hardware that creates and runs virtual machines. It sits between the hardware and the virtual machines and is necessary to virtualize the system.</p>
<h2>Types of Hypervisors</h2>
<p>There are two primary types of hypervisors:</p>
<h3>Type 1 Hypervisors (Bare Metal)</h3>
<p>Type 1 hypervisors run directly on the host's hardware to control the hardware and manage guest operating systems.</p>
<p><strong>Key Characteristics:</strong></p>
<ul>
<li>Run directly on hardware (no host OS)</li>
<li>Higher performance and efficiency</li>
<li>Better security and isolation</li>
<li>Enterprise-level features</li>
<li>Typically used in data centers and server environments</li>
</ul>
<p><strong>Examples:</strong></p>
<ul>
<li>VMware ESXi</li>
<li>Microsoft Hyper-V (when installed as a server role)</li>
<li>Citrix XenServer</li>
<li>KVM (Kernel-based Virtual Machine)</li>
</ul>
<h3>Type 2 Hypervisors (Hosted)</h3>
<p>Type 2 hypervisors run on a conventional operating system just like other computer programs.</p>
<p><strong>Key Characteristics:</strong></p>
<ul>
<li>Run as an application on a host operating system</li>
<li>Easier to set up and use</li>
<li>More suitable for desktop and testing environments</li>
<li>Some performance overhead due to the host OS layer</li>
<li>Often used for development and learning</li>
</ul>
<p><strong>Examples:</strong></p>
<ul>
<li>VMware Workstation/Player</li>
<li>Oracle VirtualBox</li>
<li>Parallels Desktop (for Mac)</li>
<li>Microsoft Hyper-V (when installed on Windows 10/11)</li>
</ul>
<h2>Comparison Table</h2>

Feature | Type 1 Hypervisor | Type 2 Hypervisor
-- | -- | --
Installation | On bare metal | On host operating system
Performance | Higher | Lower (due to host OS overhead)
Resource Access | Direct hardware access | Through host OS
Use Case | Production servers, data centers | Development, testing, desktop virtualization
Management | More complex | Simpler
Examples | VMware ESXi, Hyper-V Server | VMware Workstation, VirtualBox


<h2>Choosing the Right Hypervisor for Cybersecurity Labs</h2>
<p>For most cybersecurity students and professionals setting up lab environments:</p>
<ul>
<li>
<p><strong>Type 2 hypervisors</strong> (VMware Workstation/Player or VirtualBox) are recommended for:</p>
<ul>
<li>Personal learning environments</li>
<li>Home labs</li>
<li>Testing and development</li>
<li>Coursework and lab exercises</li>
</ul>
</li>
<li>
<p><strong>Type 1 hypervisors</strong> should be considered for:</p>
<ul>
<li>Creating more complex enterprise-like environments</li>
<li>Performance-intensive simulations</li>
<li>Advanced security testing environments</li>
<li>Environments requiring better isolation</li>
</ul>
</li>
</ul>
<h2>Hands-on Activities</h2>
<ul>
<li>[[Activity-Installing-VMware]] (Type 2)</li>
<li>[[Activity-Installing-VirtualBox]] (Type 2)</li>
<li>[[Activity-Exploring-Hyper-V]] (Type 1/2)</li>
</ul>
<h2>Related Terms</h2>
<ul>
<li>[[Term-Hypervisor]]</li>
<li>[[Term-Virtual-Machine]]</li>
<li>[[Term-Hardware-Virtualization]]</li>
<li>[[Term-Nested-Virtualization]]</li>
</ul>
<hr>
<p>[[Module-Virtualization-Technologies|Back to Module: Virtualization Technologies]] | [[Topic-VMware-Tools|Next Topic: VMware Tools]]</p></body></html><!--EndFragment-->
</body>
</html>