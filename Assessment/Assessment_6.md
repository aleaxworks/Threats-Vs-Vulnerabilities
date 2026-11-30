
# VULNERABILITY ANALYSIS – FILE ANALYSIS (W6 & W7)

**Subject:** Vulnerability Analysis  
**Course Code:** IKB21004 & IKB21403  
**Task:** File Analysis – Scanning Result

---

# Question 1: Analyse packet1.pcap and Find the Flag

## Objective
Analyse the network traffic captured in `packet1.pcap` using Wireshark to identify the hidden flag.

## Methodology
1. Open Wireshark.
2. Import the `packet1.pcap` file.
3. Examine the captured packets.
4. Inspect packet details and data.
5. Identify the hidden information and retrieve the flag.

## Flag
```text
<img width="702" height="658" alt="image" src="https://github.com/user-attachments/assets/9b047d16-fa3b-4dbd-a2bb-54442b5c699f" />

```

## Evidence
<img width="709" height="315" alt="image" src="https://github.com/user-attachments/assets/0be6bddb-ec8a-43a2-a950-2e2a3156a1f0" />



---

# Question 2: Analyse packet2.pcap and Find the Flag

## Objective
Analyse the network traffic in `packet2.pcap` using Wireshark and extract the hidden flag.

## Methodology
1. Open Wireshark.
2. Import the `packet2.pcap` file.
3. Apply suitable display filters.
4. Follow the TCP Stream to inspect the communication.
5. Identify the encoded data.
6. Decode the Base64 string to retrieve the flag.

## Flag
```text
<img width="938" height="217" alt="image" src="https://github.com/user-attachments/assets/32553317-5af5-4793-9b00-752cab3145cf" />

```

## Evidence
<img width="938" height="474" alt="image" src="https://github.com/user-attachments/assets/4774c8bb-46e0-488f-b0b2-58324dc1e62d" />
<img width="834" height="259" alt="image" src="https://github.com/user-attachments/assets/e8a1ec18-27c0-4114-87cd-4061e3ffa951" />
<img width="877" height="267" alt="image" src="https://github.com/user-attachments/assets/5e1b696b-629b-4587-8d7c-b0e0d94aec42" />
<img width="1619" height="236" alt="image" src="https://github.com/user-attachments/assets/aed8ff4a-ea20-471f-a113-23a3f1ee275e" />
<img width="938" height="217" alt="image" src="https://github.com/user-attachments/assets/a145cde6-3f03-4288-a746-2266c787f490" />




---

# Question 3: Interpret an Nmap Output

## Nmap Scan Results

| Port | State | Service | Version |
|---|---|---|---|
| 21/tcp | Open | FTP | vsftpd 2.3.4 |
| 22/tcp | Open | SSH | OpenSSH 5.3p1 |
| 80/tcp | Open | HTTP | Apache 2.2.8 |
| 139/tcp | Open | NetBIOS-SSN | - |
| 445/tcp | Open | Microsoft-DS | Windows 7 Professional SP1 |

## 3.1 What can an attacker do with each port?

- **Port 21 (FTP):** An attacker may attempt to access files, obtain credentials or exploit FTP vulnerabilities.
- **Port 22 (SSH):** An attacker may attempt brute-force attacks or exploit weak SSH configurations.
- **Port 80 (HTTP):** An attacker may identify web application vulnerabilities and exploit outdated web server software.
- **Port 139 (NetBIOS):** An attacker may enumerate network information, hostnames and shared resources.
- **Port 445 (SMB):** An attacker may enumerate shared folders, access exposed files or exploit SMB vulnerabilities.

## 3.2 What vulnerabilities are likely present based on the version?

- **vsftpd 2.3.4:** May be associated with the backdoor vulnerability CVE-2011-2523.
- **OpenSSH 5.3p1:** An outdated version that may contain security vulnerabilities.
- **Apache 2.2.8:** An outdated web server version with known security issues.
- **NetBIOS-SSN:** May expose network information through enumeration.
- **Windows 7 Professional SP1:** May be vulnerable to MS17-010 (EternalBlue) if security patches are missing.

## 3.3 Which one is the highest risk and why?

Port 445 (SMB) is considered one of the highest-risk services because an unpatched Windows 7 system may be vulnerable to MS17-010 (EternalBlue). This vulnerability may allow remote code execution and unauthorized access to the system.

## 3.4 What attack path can be built from this?

An attacker may perform reconnaissance using Nmap to identify open ports and services. Next, the attacker investigates outdated software versions and identifies possible vulnerabilities. The attacker may then attempt to exploit a confirmed vulnerability to gain unauthorized access to the target system.

## 3.5 What should be the remediation?

- **Port 21:** Disable FTP if unnecessary or replace it with SFTP.
- **Port 22:** Upgrade OpenSSH and enforce strong authentication.
- **Port 80:** Upgrade Apache and enable HTTPS.
- **Port 139:** Disable NetBIOS if unnecessary and restrict network access.
- **Port 445:** Apply security patches, disable SMBv1 and restrict SMB access using firewall rules.

---

# Question 4: Identify the OS (OS Fingerprinting) – TTL

## Image 1: Linux / Unix

The TTL value shown is 64, which is commonly associated with Linux and Unix operating systems.

<img width="794" height="278" alt="image" src="https://github.com/user-attachments/assets/40abeadb-6fa5-4a0b-8c8a-e2f0cd38059a" />


## Image 2: Cisco / Network Device

The TTL value shown is 255, which is commonly used by network devices such as Cisco routers.

<img width="440" height="301" alt="image" src="https://github.com/user-attachments/assets/b6ec040f-3155-4916-986e-df0fb2ba96ac" />


## Image 3: Windows

The TTL value shown is 128, which is commonly associated with Windows operating systems.

<img width="810" height="186" alt="image" src="https://github.com/user-attachments/assets/0b7e4406-0f4b-4b52-b82e-3b2cc62e86f7" />


---

# Question 5: Analyse the Nessus File – Ghostcat

## Objective

Upload the Nessus scan file (`Network_Scan.nessus`) into Tenable Nessus Essentials and analyse the critical or high-severity findings, focusing on Ghostcat.

**Vulnerability:** Apache Tomcat AJP Connector Request Injection (Ghostcat)

## 5.1 What is the affected port number?

The affected port number is **8009**.

## 5.2 What is the affected protocol?

The affected protocol is **TCP (AJP13)**.

## 5.3 What is the CVSS Score of the vulnerability found?

The CVSS v3.0 Base Score is **9.8**, which is classified as Critical severity.

## 5.4 Can you find any exploit related to this vulnerability?

Yes. An exploit is available for the Ghostcat vulnerability.

According to the Nessus report:

- Exploit Available: True
- Exploit Ease: Exploits are available
- Exploited by Nessus: True

Nessus also successfully exploited the issue using a crafted request.

## 5.5 Find CVE for this vulnerability.

The main CVE associated with the Ghostcat vulnerability is **CVE-2020-1938**.

Reference: https://nvd.nist.gov/vuln/detail/CVE-2020-1938

## Evidence

### Nessus Vulnerability Scan Results
<img width="878" height="506" alt="image" src="https://github.com/user-attachments/assets/91159b42-83cf-487d-ad9b-3a1d400d196b" />


### Ghostcat Vulnerability Details
<img width="889" height="561" alt="image" src="https://github.com/user-attachments/assets/3c618e3f-2dca-4ff5-b2a5-163cdf7b849b" />


### Ghostcat Port, Exploit and CVE
<img width="892" height="563" alt="image" src="https://github.com/user-attachments/assets/c76f3842-3f3b-4380-96c2-2156117f2f8f" />


---

# Conclusion

This assignment provided practical experience in analysing network traffic using Wireshark, interpreting Nmap scan results, identifying operating systems through TTL values and analysing vulnerabilities using Nessus.

The analysis of Ghostcat also demonstrated the importance of identifying security weaknesses, understanding their potential impact and applying appropriate security measures.

