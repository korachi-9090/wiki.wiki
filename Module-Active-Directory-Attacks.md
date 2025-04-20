# Module: Active Directory Attacks

This module explores techniques for identifying and exploiting vulnerabilities in Active Directory environments, which form the backbone of most enterprise networks. Students will learn to discover, enumerate, and compromise Active Directory domain controllers and resources through various attack vectors.

## Module Overview

Active Directory is present in most medium to large organizations and represents a high-value target for attackers. This module covers methodologies for enumerating Active Directory structures, identifying security misconfigurations, and executing various attack techniques to gain unauthorized access to domain resources. Students will learn both the offensive techniques and the defensive measures that can be implemented to protect against these attacks.

## Topics

* [[Active Directory Fundamentals|Topic-Active-Directory-Fundamentals]]
* [[Domain Enumeration Techniques|Topic-Domain-Enumeration-Techniques]]
* [[Credential Attacks in Active Directory|Topic-Credential-Attacks-in-Active-Directory]]
* [[Kerberos-Based Attacks|Topic-Kerberos-Based-Attacks]]
* [[Group Policy Vulnerabilities|Topic-Group-Policy-Vulnerabilities]]
* [[Trust Relationship Attacks|Topic-Trust-Relationship-Attacks]]
* [[Persistence Techniques in Active Directory|Topic-Persistence-Techniques-in-Active-Directory]]
* [[Defending Against Active Directory Attacks|Topic-Defending-Against-Active-Directory-Attacks]]

## Key Concepts

### Active Directory Attack Surface

* **Domain Controllers** - Primary targets controlling authentication and authorization
* **Authentication Protocols** - NTLM and Kerberos vulnerabilities
* **Group Policy Objects** - Configuration vectors that can be exploited
* **Trust Relationships** - Cross-domain attack paths
* **User and Service Accounts** - Potential entry points and escalation vectors
* **Administrative Groups** - High-privilege targets

### Common Attack Vectors

* **LDAP-Based Enumeration** - Discovering Active Directory structure and objects
* **Authentication Attacks** - Password spraying, brute forcing, and credential stuffing
* **Kerberos Exploitation** - Kerberoasting, AS-REP Roasting, Golden/Silver Tickets
* **Lateral Movement** - Techniques for moving between systems in the domain
* **Privilege Escalation** - Paths to gaining domain administrative privileges
* **Persistence Mechanisms** - Maintaining access to compromised domains

## Labs

* [[Lab: Domain Enumeration with BloodHound|Lab-Domain-Enumeration-BloodHound]]
* [[Lab: Kerberoasting Attack|Lab-Kerberoasting-Attack]]
* [[Lab: DCSync Attack|Lab-DCSync-Attack]]
* [[Lab: Pass-the-Hash and Pass-the-Ticket|Lab-Pass-the-Hash-and-Ticket]]

## Attack Methodologies

* **Initial Enumeration** - Domain structure, users, groups, computers
* **Privilege Acquisition** - Obtaining initial credentials and access
* **Local Privilege Escalation** - Moving from user to admin on a workstation
* **Lateral Movement** - Expanding access to other systems
* **Domain Privilege Escalation** - Gaining domain admin or equivalent rights
* **Domain Persistence** - Establishing backdoors and persistent access

## Key Terms

* [[Term: Kerberoasting|Term-Kerberoasting]]
* [[Term: NTDS.dit|Term-NTDS-dit]]
* [[Term: DCSync|Term-DCSync]]
* [[Term: SYSVOL|Term-SYSVOL]]
* [[Term: Golden Ticket|Term-Golden-Ticket]]
* [[Term: Silver Ticket|Term-Silver-Ticket]]
* [[Term: Domain Trust|Term-Domain-Trust]]
* [[Term: Bloodhound|Term-Bloodhound]]

## Additional Resources

* "Active Directory Security" by Sean Metcalf
* "Black Hat Python" by Justin Seitz and Tim Arnold
* MITRE ATT&CK Framework - Active Directory Techniques
* Microsoft Security Guidance for Active Directory

---

[[Back to Offensive Security II: Red Team Lab|Course-Offensive-Security-II-Red-Team-Lab]]