# Chapter 5: Enumeration

## Introduction

Enumeration is one of the important steps in vulnerability analysis. It is used to collect information about a target machine, such as open ports, running services, and operating system details.

In this lab, I performed 10 enumeration challenges using different tools and commands to gather information from the target machine. The results from each challenge were recorded and analyzed to understand what information could be obtained from the target.

## Lab Objectives

- To learn how enumeration works in vulnerability analysis.
- To identify open ports and services running on the target machine.
- To collect information about the target system using different tools.
- To understand the information obtained from each enumeration technique.
- To document the commands, results, and findings for each challenge.

## Lab Environment

| Component | Details |
|---|---|
| Attacker Machine | Kali Linux |
| Victim Machine | Metasploitable 2 |
| Tools | Nmap and other enumeration tools |
| Environment | Virtual Machine |
| Network | Lab Network |

---

# Challenge 2: Fast Nmap Scan

# Challenge 2: Fast Nmap Scan

## 1. Objective

The objective of this challenge is to identify open ports and running services on the target machine using a fast Nmap scan.

## 2. Tools Used

- Kali Linux
- Metasploitable 2
- Nmap 7.99

## 3. Target Information

| Item | Details |
|---|---|
| Target IP | 192.168.56.103 |
| Attacker Machine | Kali Linux |
| Victim Machine | Metasploitable 2 |
| Scan Type | Fast Scan |

## 4. Command

The following command was used to perform a fast scan on the target machine.

`nmap -F 192.168.56.103`

## 5. Procedure

1. Started the Kali Linux attacker machine.
2. Started the Metasploitable 2 victim machine.
3. Identified the target IP address as 192.168.56.103.
4. Opened the terminal in Kali Linux.
5. Executed the Nmap fast scan command.
6. Waited for the scan to complete.
7. Reviewed the output to identify open ports and services.
8. Recorded the scan results.
9. Captured a screenshot of the scan output as evidence.

## 6. Findings

The scan identified 18 open TCP ports and 82 closed TCP ports on the target machine.

| No. | Port | State | Service |
|---|---|---|---|
| 1 | 21/tcp | Open | FTP |
| 2 | 22/tcp | Open | SSH |
| 3 | 23/tcp | Open | Telnet |
| 4 | 25/tcp | Open | SMTP |
| 5 | 53/tcp | Open | Domain |
| 6 | 80/tcp | Open | HTTP |
| 7 | 111/tcp | Open | RPCBind |
| 8 | 139/tcp | Open | NetBIOS-SSN |
| 9 | 445/tcp | Open | Microsoft-DS |
| 10 | 513/tcp | Open | Login |
| 11 | 514/tcp | Open | Shell |
| 12 | 2049/tcp | Open | NFS |
| 13 | 2121/tcp | Open | CCProxy-FTP |
| 14 | 3306/tcp | Open | MySQL |
| 15 | 5432/tcp | Open | PostgreSQL |
| 16 | 5900/tcp | Open | VNC |
| 17 | 6000/tcp | Open | X11 |
| 18 | 8009/tcp | Open | AJP13 |

## 7. Evidence

**Figure 1: Fast Nmap Scan Result**

<img width="613" height="465" alt="Screenshot 2026-12-07 142920" src="https://github.com/user-attachments/assets/57859f8c-3a54-418b-82d0-a1f1335c9fc4" />


The screenshot shows the Nmap command executed against the target machine and the output displaying the discovered open ports and services.

## 8. Interpretation / Analysis

The scan revealed multiple open ports and network services running on the target machine. These services indicate that the target has several network entry points that may require further security assessment.

Services such as FTP, Telnet, SMB, NFS, MySQL, and PostgreSQL may require further investigation to identify potential security weaknesses or misconfigurations.

The results provide useful information for further enumeration, especially service version detection, SMB enumeration, and FTP enumeration.

## 9. Limitations

- The fast scan checks a limited number of commonly used ports instead of all 65,535 TCP ports.
- The scan identifies open ports and associated services but does not confirm whether the services contain vulnerabilities.
- Detailed service version information is not provided by this scan.
- Further enumeration and vulnerability assessment are required to determine the actual security risks.

## 10. Conclusion

The Fast Nmap Scan was successfully performed against the target machine using Nmap 7.99. A total of 18 open TCP ports and their associated services were identified.

The findings provide an initial overview of the network services available on the target machine and can be used as a starting point for further enumeration and vulnerability analysis.

# Challenge 5 – TTL OS Fingerprinting

## 1. Objective

The objective of this challenge is to estimate the target operating system by examining the Time To Live (TTL) value in the ICMP response received from the target machine.

## 2. Tools Used

- Kali Linux
- Metasploitable 2
- Ping command

## 3. Target Information

| Item | Details |
|---|---|
| Target Machine | Metasploitable 2 |
| Target IP Address | 192.168.56.103 |
| Attacker Machine | Kali Linux |
| Enumeration Technique | TTL OS Fingerprinting |

## 4. Command Used

`ping -c 4 192.168.56.103`

## 5. Procedure

1. Start the Kali Linux attacker machine and Metasploitable 2 victim machine.
2. Ensure both machines are connected to the same virtual network.
3. Open the terminal in Kali Linux.
4. Enter the ping command with the target IP address.
5. Send four ICMP echo requests to the target.
6. Observe the reply packets and identify the TTL value.
7. Record the result and take a screenshot as evidence.

## 6. Findings

The ping command successfully received replies from the target machine.

| Finding | Result |
|---|---|
| Target IP | 192.168.56.103 |
| Packets Sent | 4 |
| TTL Value | 64 |
| Possible Operating System | Linux / Unix |

A TTL value of 64 is commonly associated with Linux or Unix operating systems.

## 7. Evidence

<img width="570" height="193" alt="Screenshot 2026-12-07 143038" src="https://github.com/user-attachments/assets/d46a6b18-9f20-4ac4-b230-5f03e75ecb60" />

*Figure 2: Ping command output showing the TTL value received from the target machine.*

## 8. Interpretation / Analysis

The TTL value provides an initial clue about the target operating system. A value of 64 is commonly associated with Linux or Unix systems.

However, TTL fingerprinting is not a definitive method for identifying an operating system. The TTL value may change when packets pass through routers, and it can also be modified by system configuration.

This result suggests that the target may be running a Linux-based operating system. Further verification using Nmap OS detection and service information is recommended.

## 9. Limitations

- TTL fingerprinting only provides an estimate of the operating system.
- The TTL value may be affected by network routing.
- Different operating systems may use similar TTL values.
- The technique does not identify the exact operating system version.
- Additional enumeration techniques are required to confirm the result.

## 10. Conclusion

The TTL OS fingerprinting challenge was performed successfully using the ping command. The target returned a TTL value of 64, which commonly indicates a Linux or Unix-based system. This information provides an initial clue about the target operating system and can be verified using additional enumeration techniques.

# Challenge 9 – FTP Banner

## 1. Objective

The objective of this challenge is to identify the FTP service running on the target machine and determine its software version by checking the FTP banner.

## 2. Tools Used

- Kali Linux
- Metasploitable 2
- Netcat (nc)

## 3. Target Information

| Item | Details |
|---|---|
| Target Machine | Metasploitable 2 |
| Target IP Address | 192.168.56.103 |
| Attacker Machine | Kali Linux |
| Service | FTP |
| Target Port | 21/TCP |

## 4. Command Used

`nc 192.168.56.103 21`

## 5. Procedure

1. Start the Kali Linux attacker machine and Metasploitable 2 victim machine.
2. Ensure both machines are connected to the same virtual network.
3. Open the terminal in Kali Linux.
4. Enter the Netcat command to connect to port 21 of the target.
5. Wait for the FTP server to return its banner.
6. Identify the FTP service name and version from the response.
7. Record the result and capture a screenshot as evidence.

## 6. Findings

The FTP service returned a banner identifying the software as vsFTPd 2.3.4.

| Finding | Result |
|---|---|
| Target IP | 192.168.56.103 |
| Port | 21/TCP |
| Service | FTP |
| FTP Software | vsFTPd |
| Version | 2.3.4 |
| Banner | 220 (vsFTPd 2.3.4) |

## 7. Evidence

<img width="246" height="75" alt="Screenshot 2026-12-07 143633" src="https://github.com/user-attachments/assets/51331356-0c8a-405d-bb5b-ffcc65727f28" />

*Figure 3: Netcat connection showing the FTP service banner and version.*

## 8. Interpretation / Analysis

The FTP banner reveals the service software and its reported version to a remote user without requiring authentication.

This information can help an assessor identify software that may require security review. Older or unsupported versions may have known security issues. However, identifying a version through a banner does not automatically confirm that the service is vulnerable or exploitable.

## 9. Limitations

- The banner only reports the service name and version.
- The banner may not always reflect the actual installed or patched version.
- This test does not verify whether the service contains exploitable vulnerabilities.
- Additional vulnerability assessment and configuration checks are required.

## 10. Conclusion

The FTP Banner enumeration was performed successfully using Netcat. The target responded with a banner identifying vsFTPd 2.3.4 on port 21. This information provides useful service details for further security assessment and vulnerability analysis.


# Challenge 10 – Anonymous FTP Login

## 1. Objective

The objective of this challenge is to check whether the FTP service allows anonymous login without using a regular user account and to identify any accessible directories or files.

## 2. Tools Used

- Kali Linux
- Metasploitable 2
- FTP client

## 3. Target Information

| Item | Details |
|---|---|
| Target Machine | Metasploitable 2 |
| Target IP Address | 192.168.56.103 |
| Attacker Machine | Kali Linux |
| Service | FTP |
| Target Port | 21/TCP |

## 4. Command Used

`ftp 192.168.56.103`

## 5. Procedure

1. Start the Kali Linux attacker machine and Metasploitable 2 victim machine.
2. Ensure both machines are connected to the same virtual network.
3. Open the terminal in Kali Linux.
4. Enter the FTP command to connect to the target machine.
5. When prompted for a username, enter `anonymous`.
6. Enter a password when prompted.
7. Check whether the login is successful.
8. Use the `ls` command to list accessible directories and files.
9. Use the `pwd` command to identify the current working directory.
10.   Record the findings and capture a screenshot as evidence.

## 6. Findings

The FTP server allowed anonymous login without using a regular user account. After logging in, the directory listing was empty. The current working directory was identified as `/`.

| Finding | Result |
|---|---|
| Target IP | 192.168.56.103 |
| Port | 21/TCP |
| Service | FTP |
| FTP Software | vsFTPd 2.3.4 |
| Username | anonymous |
| Anonymous Login | Successful |
| Directory Listing | No files or subdirectories displayed |
| Current Directory | `/` |

## 7. Evidence

<img width="467" height="286" alt="Screenshot 2026-12-07 143841" src="https://github.com/user-attachments/assets/b2a6cfb1-cb40-433e-af69-9a3fed290ca2" />

*Figure 4: FTP connection showing anonymous login and directory listing.*

## 8. Interpretation / Analysis

The FTP server allowed a user to log in using the anonymous account without providing a regular username and password.

Although the directory listing was empty, anonymous authentication may still indicate weak access control. If anonymous access is not required, it should be disabled to reduce unnecessary access to the service.

## 9. Limitations

- The test only checks whether anonymous login is permitted.
- The directory listing may not show all resources available through the FTP service.
- Successful login does not automatically mean sensitive files can be accessed.
- Further permission and file access testing would be required to assess the full impact.

## 10. Conclusion

The Anonymous FTP Login challenge was conducted to check the FTP server's authentication settings. Anonymous login was successful, but the directory listing was empty. This finding indicates that anonymous access is enabled and should be reviewed to ensure that the FTP service is properly secured.


# Challenge 11 – SMB NSE Enumeration

## 1. Objective

The objective of this challenge is to enumerate SMB information from the target machine using Nmap Scripting Engine (NSE). The enumeration is used to identify operating system information, hostname, domain or workgroup details, and user accounts exposed through the SMB service.

## 2. Tools Used

- Kali Linux
- Metasploitable 2
- Nmap 7.99
- Nmap Scripting Engine (NSE)

## 3. Target Information

| Item | Details |
|---|---|
| Target Machine | Metasploitable 2 |
| Target IP Address | 192.168.56.103 |
| Attacker Machine | Kali Linux |
| Service | SMB |
| Target Port | 445/TCP |
| Enumeration Tool | Nmap NSE |

## 4. Commands Used

`nmap --script smb-os-discovery -p445 192.168.56.103`

`nmap --script smb-enum-users -p445 192.168.56.103`

## 5. Procedure

1. Start the Kali Linux attacker machine and Metasploitable 2 victim machine.
2. Ensure both machines are connected to the same virtual network.
3. Open the terminal in Kali Linux.
4. Run the `smb-os-discovery` script to collect operating system and SMB host information.
5. Review the output to identify the operating system, computer name, domain name, and other available details.
6. Run the `smb-enum-users` script to enumerate user accounts on the target machine.
7. Review the output to identify usernames, RIDs, and account status information.
8. Record the findings and capture screenshots as evidence.

## 6. Findings

The Nmap NSE scripts successfully enumerated SMB information from the target machine through port 445.

### SMB and Host Information

| Finding | Result |
|---|---|
| Target IP | 192.168.56.103 |
| Host Status | Up |
| SMB Port | 445/TCP |
| Service | Microsoft-DS |
| Operating System | Unix |
| SMB Server | Samba 3.0.20-Debian |
| Computer Name | metasploitable |
| NetBIOS Computer Name | metasploitable |
| Domain Name | localdomain |
| FQDN | metasploitable.localdomain |

### Enumerated User Accounts

The `smb-enum-users` script identified several accounts and their relative identifiers (RIDs).

| Username | RID | Account Information |
|---|---:|---|
| backup | 1068 | Normal user account, disabled |
| bin | 1004 | Normal user account, disabled |
| daemon | 1002 | Normal user account, disabled |
| distccd | 1222 | Normal user account, disabled |
| ftp | 1214 | Normal user account, disabled |
| games | 1010 | Normal user account, disabled |
| gnats | 1082 | Normal user account, disabled |
| irc | 1078 | Normal user account, disabled |
| libuuid | 1200 | Normal user account, disabled |
| list | 1076 | Normal user account, disabled |
| lp | 1014 | Normal user account, disabled |
| mail | 1016 | Normal user account, disabled |
| man | 1012 | Normal user account, disabled |
| msfadmin | 3000 | Normal user account |
| mysql | 1218 | Normal user account, disabled |
| news | 1018 | Normal user account, disabled |
| proftpd | 1226 | Normal user account, disabled |
| proxy | 1026 | Normal user account, disabled |
| root | 1000 | Normal user account, disabled |
| service | 3004 | Normal user account |
| sshd | 1208 | Normal user account, disabled |
| sync | 1008 | Normal user account, disabled |
| sys | 1006 | Normal user account, disabled |
| syslog | 1204 | Normal user account, disabled |
| telnetd | 1224 | Normal user account, disabled |
| tomcat55 | 1220 | Normal user account, disabled |
| user | 3002 | Normal user account |
| uucp | 1020 | Normal user account, disabled |
| www-data | 1066 | Normal user account, disabled |

## 7. Evidence

<img width="1353" height="548" alt="Screenshot 2026-12-07 151002" src="https://github.com/user-attachments/assets/4c276c01-1cba-48d6-a0e7-b06a930af84e" />

<img width="1362" height="600" alt="Screenshot 2026-12-07 151051" src="https://github.com/user-attachments/assets/a04a567b-9131-4b34-a2c4-0245a551df77" />

<img width="1359" height="604" alt="Screenshot 2026-12-07 151117" src="https://github.com/user-attachments/assets/18a8b808-ec9c-45b9-a5fe-d74a9d13d6be" />

*Figure 10: Nmap NSE output showing SMB host information and enumerated user accounts.*

## 8. Interpretation / Analysis

The SMB NSE enumeration identified the target machine as metasploitable and reported Samba 3.0.20-Debian as the SMB server software. The system was associated with the domain name localdomain and the FQDN metasploitable.localdomain.

The `smb-enum-users` script also revealed multiple user and service accounts, including msfadmin, root, backup, mysql, www-data, and other system accounts. The discovery of account names through SMB may help an assessor understand the target's account structure and support further security testing.

Exposing account information may increase the risk of username discovery and could assist an attacker in preparing targeted authentication attacks. However, user enumeration does not prove that the accounts can be accessed or that their passwords are weak.

## 9. Limitations

- The scan only identifies information exposed through the SMB service.
- The enumeration does not verify the passwords of the discovered accounts.
- The scan does not confirm whether every listed account can log in.
- Account status information reported by Nmap may require verification against the target system.
- Further authentication and permission testing would be required to determine the actual security impact.

## 10. Conclusion

The SMB NSE Enumeration challenge was successfully performed using Nmap scripts against port 445 of the target machine.

The scan identified the Samba server version, hostname, domain information, and multiple user accounts with their RIDs and account status details. These findings provide useful information about the target's SMB environment and can support further vulnerability assessment and security testing.

# Challenge 12 – Enum4linux Enumeration

## 1. Objective

The objective of this challenge is to enumerate SMB and NetBIOS information from the target machine using Enum4linux. The tool is used to identify workgroup information, operating system details, user accounts, shared resources, and password policy settings.

## 2. Tools Used

- Kali Linux
- Metasploitable 2
- Enum4linux v0.9.1

## 3. Target Information

| Item | Details |
|---|---|
| Target Machine | Metasploitable 2 |
| Target IP Address | 192.168.56.103 |
| Attacker Machine | Kali Linux |
| Enumeration Tool | Enum4linux |
| Enumeration Type | SMB / NetBIOS Enumeration |

## 4. Command Used

`enum4linux -a 192.168.56.103`

## 5. Procedure

1. Start the Kali Linux attacker machine and Metasploitable 2 victim machine.
2. Ensure both machines are connected to the same virtual network.
3. Open the terminal in Kali Linux.
4. Enter the Enum4linux command with the target IP address.
5. Wait for the enumeration process to collect information from the target.
6. Review the output to identify target information, workgroup details, OS information, and NetBIOS services.
7. Examine the enumerated user accounts and shared resources.
8. Review the password policy information returned by the tool.
9. Record the findings and capture screenshots as evidence.

## 6. Findings

The Enum4linux scan successfully retrieved SMB and NetBIOS information from the target machine. The server allowed a session using a blank username and password, and the scan identified several user accounts, shared resources, and password policy settings.

### Target and System Information

| Finding | Result |
|---|---|
| Target IP | 192.168.56.103 |
| NetBIOS Computer Name | METASPLOITABLE |
| Workgroup Name | WORKGROUP |
| SMB Server | Samba 3.0.20-Debian |
| Platform | Unix |
| Server Type | 0x9a03 |
| RID Range | 500–550, 1000–1050 |
| Null Session | Allowed |

### NetBIOS Services

| Service | Status |
|---|---|
| Workstation Service | Active |
| Messenger Service | Active |
| File Server Service | Active |
| Master Browser | Active |
| Domain / Workgroup | WORKGROUP |

### Enumerated User Accounts

The scan identified several user accounts on the target machine, including:

| Account | Description |
|---|---|
| root | Root account |
| daemon | System account |
| bin | System account |
| sys | System account |
| nobody | Account |
| games | Account |
| postgres | PostgreSQL administrator account |
| mysql | MySQL server account |
| ftp | FTP account |
| user | Regular user account |
| www-data | Web service account |
| backup | Backup account |
| msfadmin | Metasploitable administrator account |

Other accounts identified included `bind`, `proxy`, `syslog`, `news`, `man`, `lp`, `mail`, `distccd`, `proftpd`, `dhcp`, `sshd`, `postfix`, `irc`, and `tomcat55`.

### Shared Resources

| Share | Mapping | Listing | Writing |
|---|---|---|---|
| print$ | DENIED | N/A | N/A |
| tmp | OK | OK | N/A |
| opt | DENIED | N/A | N/A |
| IPC$ | DENIED | N/A | N/A |
| ADMIN$ | DENIED | N/A | N/A |

The `tmp` share was accessible and its listing was successful. Other listed shares were denied or could not be accessed through the enumeration attempt.

### Password Policy

| Finding | Result |
|---|---|
| Minimum Password Length | 5 |
| Password History Length | None |
| Maximum Password Age | Not Set |
| Password Complexity Flags | 000000 |
| Domain Reuse Password Change | 0 |
| Domain Password Store Cleartext | 0 |
| Domain Password Lockout Admins | 0 |

## 7. Evidence

<img width="960" height="539" alt="Screenshot 2026-12-07 150102" src="https://github.com/user-attachments/assets/e699ab79-22c0-44b1-8158-e702c05a0fc5" />

<img width="829" height="534" alt="Screenshot 2026-12-07 150217" src="https://github.com/user-attachments/assets/fcc2461f-9715-49d2-a0f4-0f56b8c31475" />

<img width="801" height="552" alt="Screenshot 2026-12-07 150255" src="https://github.com/user-attachments/assets/1162c096-1f4a-422c-8971-95706d1fb3c6" />

<img width="1085" height="542" alt="Screenshot 2026-12-07 150348" src="https://github.com/user-attachments/assets/f3fbc688-6a99-42cb-a7ad-a03462d6bd40" />

<img width="987" height="550" alt="Screenshot 2026-12-07 150435" src="https://github.com/user-attachments/assets/5d28dafe-01dd-4014-a39b-4bce1ab5498a" />

<img width="998" height="542" alt="Screenshot 2026-12-07 150531" src="https://github.com/user-attachments/assets/59c9e601-259d-4e60-adf9-5ea8144c310f" />

<img width="954" height="549" alt="Screenshot 2026-12-07 150621" src="https://github.com/user-attachments/assets/18f9bc98-2246-4dd0-bf25-22db81f3febd" />

<img width="1006" height="551" alt="Screenshot 2026-12-07 150645" src="https://github.com/user-attachments/assets/aa353e97-311f-4e45-9033-a9621362619f" />

*Figure 9: Enum4linux output showing target information, NetBIOS details, user accounts, shared resources, and password policy.*

## 8. Interpretation / Analysis

The Enum4linux scan identified the target as METASPLOITABLE and reported Samba 3.0.20-Debian as the SMB server software. The server allowed a session using a blank username and password, which enabled further enumeration of system information and user accounts.

The scan revealed multiple user and service accounts, including root, msfadmin, postgres, mysql, and www-data. This information may help an assessor understand the accounts available on the target system and identify potential areas for further security testing.

The shared resource enumeration showed that the `tmp` share was accessible and its directory listing was successful. Other shares, including print$, opt, IPC$, and ADMIN$, were denied during the scan.

The password policy information showed a minimum password length of five characters, no password history, no maximum password age, and no password complexity flags. These settings may indicate a weak password policy and should be reviewed.

However, enumeration results alone do not confirm that every account or share can be exploited. Further authentication and permission testing would be required to determine the actual security impact.

## 9. Limitations

- Enum4linux identifies information exposed by SMB and NetBIOS services but does not confirm that all discovered accounts can be accessed.
- The scan does not verify the passwords of the enumerated accounts.
- Share access results may depend on the permissions and configuration of the SMB server.
- The output does not confirm whether discovered user accounts have administrative privileges.
- Further testing is required to verify the actual security impact of the identified configuration and accounts.

## 10. Conclusion

The Enum4linux challenge was successfully performed using the `enum4linux -a` command. The scan identified the target machine name, workgroup, Samba version, user accounts, shared resources, and password policy information.

The findings provide a detailed overview of the target's SMB and NetBIOS environment. The exposed account information, accessible `tmp` share, and password policy settings should be reviewed during further vulnerability assessment.


# Challenge 13 – NFS Exports

## 1. Objective

The objective of this challenge is to identify Network File System (NFS) exports available on the target machine and determine which hosts are allowed to access the exported directories.

## 2. Tools Used

- Kali Linux
- Metasploitable 2
- showmount

## 3. Target Information

| Item | Details |
|---|---|
| Target Machine | Metasploitable 2 |
| Target IP Address | 192.168.56.103 |
| Attacker Machine | Kali Linux |
| Service | NFS |
| Enumeration Technique | NFS Export Enumeration |

## 4. Command Used

`showmount -e 192.168.56.103`

## 5. Procedure

1. Start the Kali Linux attacker machine and Metasploitable 2 victim machine.
2. Ensure both machines are connected to the same virtual network.
3. Open the terminal in Kali Linux.
4. Enter the showmount command with the target IP address.
5. Wait for the command to retrieve the NFS export information.
6. Review the output to identify exported directories and allowed hosts.
7. Record the findings and capture a screenshot as evidence.

## 6. Findings

The showmount command successfully retrieved the NFS export list from the target machine. The output showed that the root directory `/` was exported and the access list was set to `*`.

| Finding | Result |
|---|---|
| Target IP | 192.168.56.103 |
| Service | NFS |
| Enumeration Tool | showmount |
| Exported Directory | `/` |
| Allowed Hosts | `*` |
| Export List Retrieved | Successful |

## 7. Evidence

<img width="314" height="95" alt="Screenshot 2026-12-07 145158" src="https://github.com/user-attachments/assets/6cfb7be0-c3a0-4ff2-b981-f959c15da29d" />

*Figure 8: showmount output showing the exported NFS directory and allowed host entry.*

## 8. Interpretation / Analysis

The NFS enumeration results showed that the target machine exports the root directory `/` and lists `*` as the allowed host entry.

The wildcard entry may indicate that the export is configured to allow access from any host, depending on the NFS server configuration. Exporting the root directory may also expose a large amount of filesystem content if access permissions are not properly restricted.

This configuration should be reviewed because unrestricted NFS access may increase the risk of unauthorized file access or information disclosure.

However, the showmount output alone does not confirm that remote hosts can successfully mount the export or read and modify files.

## 9. Limitations

- The command only identifies the listed NFS exports and allowed host entries.
- The output does not confirm whether the directory can be successfully mounted.
- File and directory permissions were not tested.
- The command does not verify whether unauthorized users can read or modify exported data.
- Further NFS permission testing is required to assess the actual security impact.

## 10. Conclusion

The NFS Exports challenge was successfully performed using the showmount command. The target machine returned an export list containing the root directory `/` with an allowed host entry of `*`.

This finding indicates a potentially broad NFS export configuration that should be reviewed and tested further to determine whether it could expose sensitive files or allow unauthorized access.

# Challenge 16 – Version Detection

## 1. Objective

The objective of this challenge is to identify the services running on the target machine and determine their software versions using Nmap version detection.

## 2. Tools Used

- Kali Linux
- Metasploitable 2
- Nmap 7.99

## 3. Target Information

| Item | Details |
|---|---|
| Target Machine | Metasploitable 2 |
| Target IP Address | 192.168.56.103 |
| Attacker Machine | Kali Linux |
| Scan Type | Version Detection |
| Tool | Nmap 7.99 |

## 4. Command Used

`nmap -sV 192.168.56.103`

## 5. Procedure

1. Start the Kali Linux attacker machine and Metasploitable 2 victim machine.
2. Ensure both machines are connected to the same virtual network.
3. Open the terminal in Kali Linux.
4. Enter the Nmap version detection command with the target IP address.
5. Wait for Nmap to complete the scan.
6. Review the output to identify open ports, services, and software versions.
7. Record the findings and capture a screenshot as evidence.

## 6. Findings

The Nmap version detection scan identified 23 open TCP ports and 977 closed TCP ports. The scan also detected several services and their reported software versions.

| Port | Service | Detected Version / Information |
|---|---|---|
| 21/tcp | FTP | vsftpd 2.3.4 |
| 22/tcp | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 23/tcp | Telnet | Linux telnetd |
| 25/tcp | SMTP | Postfix smtpd |
| 53/tcp | Domain | ISC BIND 9.4.2 |
| 80/tcp | HTTP | Apache httpd 2.2.8 (Ubuntu) DAV/2 |
| 111/tcp | RPCbind | Version 2 |
| 139/tcp | NetBIOS-SSN | Samba smbd 3.X–4.X |
| 445/tcp | NetBIOS-SSN | Samba smbd 3.X–4.X |
| 512/tcp | Exec | netkit-rsh rexecd |
| 513/tcp | Login | OpenBSD or Solaris rlogind |
| 514/tcp | Shell | Netkit rshd |
| 1099/tcp | Java RMI | GNU Classpath grmiregistry |
| 1524/tcp | Bindshell | Metasploitable root shell |
| 2049/tcp | NFS | Version 2–4 |
| 2121/tcp | FTP | ProFTPD 1.3.1 |
| 3306/tcp | MySQL | MySQL 5.0.51a-3ubuntu5 |
| 5432/tcp | PostgreSQL | PostgreSQL 8.3.0–8.3.7 |
| 5900/tcp | VNC | VNC protocol 3.3 |
| 6000/tcp | X11 | Access denied |
| 6667/tcp | IRC | UnrealIRCd |
| 8009/tcp | AJP13 | Apache Jserv Protocol v1.3 |
| 8180/tcp | HTTP | Apache Tomcat/Coyote JSP engine 1.1 |

### Additional Scan Information

| Finding | Result |
|---|---|
| Target IP | 192.168.56.103 |
| Host Status | Up |
| Open TCP Ports | 23 |
| Closed TCP Ports | 977 |
| Scan Duration | 12.47 seconds |
| OS Information | Unix / Linux |

## 7. Evidence

<img width="695" height="501" alt="Screenshot 2026-12-07 144232" src="https://github.com/user-attachments/assets/476a521a-f7e8-4789-94b6-966beef18496" />

*Figure 5: Nmap version detection scan showing open ports, services, and software versions.*

## 8. Interpretation / Analysis

The Nmap version detection scan identified multiple network services and their reported software versions on the target machine. Several services appear to use older software versions, such as vsftpd 2.3.4, OpenSSH 4.7p1, Apache httpd 2.2.8, and MySQL 5.0.51a.

The presence of many exposed services increases the attack surface of the target machine. The detected versions can help identify software that requires further vulnerability assessment and security updates.

The scan also identified a bindshell service on port 1524, reported as a Metasploitable root shell. This service should be investigated because it may expose a high-risk access path.

However, Nmap version detection alone does not confirm that every identified service is exploitable. The exact software versions, configurations, and patch status should be verified before determining the security impact.

## 9. Limitations

- Version detection may not identify every service accurately.
- Some services may hide or modify their version information.
- The scan does not confirm whether a detected vulnerability is exploitable.
- The scan results may be affected by service configuration or network filtering.
- Further vulnerability assessment is required to verify the security risks.

## 10. Conclusion

The Version Detection challenge was performed successfully using Nmap to identify open ports, running services, and their software versions on the target machine.

The scan identified 23 open TCP ports and multiple services with reported version information. These findings provide a useful overview of the target's exposed services and help prioritize further vulnerability assessment, security updates, and service configuration reviews.

# Challenge 17 – OS Detection

## 1. Objective

The objective of this challenge is to identify the target machine's operating system using Nmap OS detection. This technique analyzes network responses to estimate the operating system and kernel version.

## 2. Tools Used

- Kali Linux
- Metasploitable 2
- Nmap 7.99

## 3. Target Information

| Item | Details |
|---|---|
| Target Machine | Metasploitable 2 |
| Target IP Address | 192.168.56.103 |
| Attacker Machine | Kali Linux |
| Scan Type | OS Detection |
| Tool | Nmap 7.99 |

## 4. Command Used

`sudo nmap -O 192.168.56.103`

## 5. Procedure

1. Start the Kali Linux attacker machine and Metasploitable 2 victim machine.
2. Ensure both machines are connected to the same virtual network.
3. Open the terminal in Kali Linux.
4. Enter the Nmap OS detection command with the target IP address.
5. Wait for Nmap to complete the scan.
6. Review the output to identify the estimated operating system and kernel range.
7. Record the findings and capture a screenshot as evidence.

## 6. Findings

The Nmap OS detection scan identified the target as a general-purpose Linux system. The scan estimated that the machine was running a Linux 2.6.X kernel, with OS details indicating a kernel range of Linux 2.6.9–2.6.33.

| Finding | Result |
|---|---|
| Target IP | 192.168.56.103 |
| Host Status | Up |
| Scan Type | OS Detection |
| Device Type | General Purpose |
| Operating System | Linux 2.6.X |
| OS Details | Linux 2.6.9 – 2.6.33 |
| OS CPE | cpe:/o:linux:linux_kernel:2.6 |
| Network Distance | 1 hop |
| Open TCP Ports | 23 |
| Closed TCP Ports | 977 |
| MAC Address | 08:00:27:B4:21:22 |
| MAC Vendor | Oracle VirtualBox virtual NIC |
| Scan Duration | 1.65 seconds |

## 7. Evidence

<img width="666" height="518" alt="Screenshot 2026-12-07 144910" src="https://github.com/user-attachments/assets/20963c6a-db9c-4ef1-9e5a-769c7bd23be2" />

*Figure 6: Nmap OS detection output showing the estimated Linux operating system and kernel range.*

## 8. Interpretation / Analysis

Nmap OS detection uses network fingerprinting to analyze the responses received from the target machine. Based on the scan results, the target was identified as a general-purpose Linux system running a Linux 2.6.X kernel, with an estimated kernel range of 2.6.9–2.6.33.

The result provides useful information about the target's operating system environment. The estimated kernel range may indicate an older system that requires further security assessment and patch verification.

The scan also reported 23 open TCP ports and 977 closed TCP ports. This indicates that the target has several network services available for further enumeration.

However, Nmap OS detection is an estimation technique and does not guarantee the exact operating system or kernel version. Additional verification is recommended before making a final assessment.

## 9. Limitations

- Nmap OS detection provides an estimate rather than definitive operating system identification.
- Network configuration and filtering may affect the fingerprinting results.
- The scan does not confirm whether the identified kernel contains exploitable vulnerabilities.
- The detected kernel range may not represent the exact installed kernel version.
- Further vulnerability assessment and system verification are required to confirm the security impact.

## 10. Conclusion

The OS Detection challenge was successfully performed using Nmap 7.99. The scan identified the target as a general-purpose Linux system and estimated the kernel range as Linux 2.6.9–2.6.33.

The information collected provides an initial understanding of the target's operating system and network exposure. It can be used to support further enumeration and vulnerability assessment.


# Challenge 19 – RPC Info

## 1. Objective

The objective of this challenge is to enumerate Remote Procedure Call (RPC) services running on the target machine and identify their program numbers, versions, protocols, ports, and service names.

## 2. Tools Used

- Kali Linux
- Metasploitable 2
- rpcinfo

## 3. Target Information

| Item | Details |
|---|---|
| Target Machine | Metasploitable 2 |
| Target IP Address | 192.168.56.103 |
| Attacker Machine | Kali Linux |
| Enumeration Technique | RPC Enumeration |

## 4. Command Used

`rpcinfo -p 192.168.56.103`

## 5. Procedure

1. Start the Kali Linux attacker machine and Metasploitable 2 victim machine.
2. Ensure both machines are connected to the same virtual network.
3. Open the terminal in Kali Linux.
4. Enter the RPC enumeration command with the target IP address.
5. Wait for the command to retrieve the RPC service information.
6. Review the output to identify program numbers, versions, protocols, ports, and service names.
7. Record the findings and capture a screenshot as evidence.

## 6. Findings

The RPC enumeration command successfully identified several RPC services running on the target machine.

| Program | Version | Protocol | Port | Service |
|---|---|---|---|---|
| 100000 | 2 | TCP | 111 | portmapper |
| 100000 | 2 | UDP | 111 | portmapper |
| 100024 | 1 | UDP | 47710 | status |
| 100024 | 1 | UDP | 50632 | status |
| 100003 | 2 | UDP | 2049 | nfs |
| 100003 | 3 | UDP | 2049 | nfs |
| 100003 | 4 | UDP | 2049 | nfs |
| 100021 | 1 | UDP | 38181 | nlockmgr |
| 100021 | 3 | UDP | 38181 | nlockmgr |
| 100021 | 4 | UDP | 38181 | nlockmgr |
| 100003 | 2 | TCP | 2049 | nfs |
| 100003 | 3 | TCP | 2049 | nfs |
| 100003 | 4 | TCP | 2049 | nfs |
| 100021 | 1 | TCP | 58952 | nlockmgr |
| 100021 | 3 | TCP | 58952 | nlockmgr |
| 100021 | 4 | TCP | 58952 | nlockmgr |
| 100005 | 1 | UDP | 35795 | mountd |
| 100005 | 1 | TCP | 37031 | mountd |
| 100005 | 2 | UDP | 35795 | mountd |
| 100005 | 2 | TCP | 37031 | mountd |
| 100005 | 3 | UDP | 35795 | mountd |
| 100005 | 3 | TCP | 37031 | mountd |

## 7. Evidence

<img width="357" height="376" alt="Screenshot 2026-12-07 145115" src="https://github.com/user-attachments/assets/39babec3-d163-494d-90f7-74e9f16f3ddc" />

*Figure 7: RPC enumeration output showing the available RPC services, versions, protocols, and ports.*

## 8. Interpretation / Analysis

The RPC enumeration results revealed several services running on the target machine, including portmapper, NFS, Network Lock Manager (nlockmgr), status, and mountd.

The portmapper service operates on port 111 and provides information about registered RPC services. NFS services were identified on port 2049 using both TCP and UDP. The mountd service may provide information related to remote file system mounting.

The presence of these services provides additional information about the target's network configuration and potential attack surface. Further investigation of NFS exports and access permissions may help identify security risks related to file sharing.

However, identifying RPC services does not automatically confirm that they are vulnerable or improperly configured.

## 9. Limitations

- RPC enumeration only identifies registered RPC services and their information.
- The scan does not verify whether the services allow unauthorized access.
- The output does not show the full configuration or security settings of each service.
- Additional testing is required to assess NFS permissions and possible security weaknesses.

## 10. Conclusion

The RPC Info challenge was successfully performed using the rpcinfo command. The scan identified multiple RPC services, including portmapper, NFS, nlockmgr, status, and mountd.

The information collected provides an overview of the RPC services available on the target machine and can support further enumeration and vulnerability assessment.
