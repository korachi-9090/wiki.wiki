# Topic: Kerberos-Based Attacks

This topic covers various techniques for exploiting vulnerabilities in the Kerberos authentication protocol within Active Directory environments. Students will learn the theory behind these attacks and gain hands-on experience executing them in controlled environments.

## Topic Overview

Kerberos is the default authentication protocol in Active Directory environments, using tickets rather than transmitting passwords. While designed to be secure, Kerberos implementations contain several vulnerabilities that attackers can exploit to gain unauthorized access, escalate privileges, or maintain persistence. This topic explores the most common Kerberos-based attack techniques, their detection, and prevention measures.

## Kerberos Fundamentals Review

Before diving into attacks, it's important to understand the normal Kerberos authentication flow:

1. **Authentication Service (AS) Exchange** - Client requests a Ticket Granting Ticket (TGT)
2. **Ticket Granting Service (TGS) Exchange** - Client uses TGT to request service tickets
3. **Client/Server (AP) Exchange** - Client presents service ticket to access resources

## Common Kerberos-Based Attacks

### Kerberoasting

Kerberoasting exploits the fact that service ticket encryption is based on the service account's password hash. Attackers request service tickets for service principal names (SPNs) and then crack them offline to recover service account passwords.

**Attack Process:**
1. Enumerate SPNs associated with user accounts
2. Request service tickets for these SPNs
3. Extract service tickets to offline format
4. Perform offline cracking of service account passwords

**Tools Used:**
* GetUserSPNs.py (Impacket)
* Rubeus
* Hashcat (for offline cracking)

### AS-REP Roasting

This attack targets user accounts that have the "Do not require Kerberos preauthentication" option enabled, allowing attackers to request authentication data that can be cracked offline.

**Attack Process:**
1. Identify accounts with Kerberos preauthentication disabled
2. Request AS-REP messages for these accounts
3. Extract the encrypted portion containing the user's key
4. Perform offline cracking to recover user passwords

**Tools Used:**
* GetNPUsers.py (Impacket)
* Rubeus
* Hashcat (for offline cracking)

### Pass-the-Ticket (PtT)

This technique involves stealing valid Kerberos tickets and reusing them to authenticate as the original user without knowing their password.

**Attack Process:**
1. Extract Kerberos tickets from memory on a compromised system
2. Import these tickets into the attacker's session
3. Use the imported tickets to access resources

**Tools Used:**
* Mimikatz
* Rubeus
* kekeo

### Golden Ticket

A golden ticket is a forged TGT created using the KRBTGT account's password hash, which is used to sign all TGTs in the domain. With a golden ticket, an attacker can generate tickets for any user with any privileges.

**Attack Process:**
1. Obtain the KRBTGT account password hash (requires domain admin access)
2. Generate a forged TGT with desired user and group memberships
3. Use the golden ticket to request service tickets for any resource

**Tools Used:**
* Mimikatz
* Rubeus
* Impacket's ticketer.py

### Silver Ticket

Similar to a golden ticket, a silver ticket is a forged service ticket that grants access to a specific service. It requires only the targeted service account's password hash rather than the KRBTGT hash.

**Attack Process:**
1. Obtain the service account password hash
2. Generate a forged service ticket for the targeted service
3. Use the silver ticket to access the service directly

**Tools Used:**
* Mimikatz
* Rubeus
* Impacket's ticketer.py

## Detection and Mitigation Strategies

### Detecting Kerberos Attacks

* Monitor for unusual ticket request patterns
* Look for ticket requests with abnormal encryption types
* Watch for TGT requests with suspiciously long validity periods
* Implement Kerberos event log monitoring (Event IDs: 4768, 4769, 4771)

### Mitigating Kerberos Attacks

* Implement strong password policies for service accounts
* Regularly rotate the KRBTGT account password (twice)
* Limit domain admin privileges and implement tiered administration
* Enable Kerberos armoring (PKINIT) where possible
* Remove "Do not require Kerberos preauthentication" setting from accounts
* Implement resource-based constrained delegation rather than unconstrained delegation

## Labs

* [[Lab: Performing Kerberoasting Attacks|Lab-Performing-Kerberoasting]]
* [[Lab: AS-REP Roasting with Impacket|Lab-AS-REP-Roasting-Impacket]]
* [[Lab: Creating and Using Golden Tickets|Lab-Creating-Using-Golden-Tickets]]
* [[Lab: Silver Ticket Attack on MSSQL|Lab-Silver-Ticket-MSSQL]]

## Additional Resources

* [[Microsoft: Detecting Kerberos Golden Ticket Activity](https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/manage/component-updates/tgt-delegation-across-forests)](https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/manage/component-updates/tgt-delegation-across-forests)
* [[MITRE ATT&CK: Steal or Forge Kerberos Tickets](https://attack.mitre.org/techniques/T1558/)](https://attack.mitre.org/techniques/T1558/)
* [[Sean Metcalf: Detecting Kerberos Attacks](https://adsecurity.org/?p=3458)](https://adsecurity.org/?p=3458)
* [[harmj0y's Kerberos Research](https://blog.harmj0y.net/)](https://blog.harmj0y.net/)

---

[[Back to Active Directory Attacks|Module-Active-Directory-Attacks]]