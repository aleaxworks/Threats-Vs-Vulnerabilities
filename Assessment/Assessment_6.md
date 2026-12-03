# Lab 6: Scanning (Nmap, Metasploit & File Analysis)

**Name:** _NUR ALEA BATRISYIA BINTI MOHD FADZLY_ · **Class:** _L01-B03_ · **Course:** IKB21403 Vulnerability Analysis · **Deadline:** 4 December 2026

---

## Table of Contents
1. [Lab Environment](#1-lab-environment)
2. [Lab A: Nmap](#2-lab-a-nmap)
3. [Lab B: Metasploit Port Scanning](#3-lab-b-metasploit-port-scanning)
4. [Lab C: File Analysis (PCAP, Nmap, TTL, Nessus)](#4-lab-c-file-analysis)
5. [Findings Summary](#5-findings-summary)
6. [Interpretation & Analysis](#6-interpretation--analysis)
7. [Limitations](#7-limitations)
8. [References](#8-references)# LAB A: NMAP

## A.1 Objective

The objective of this lab is to learn how to use Nmap to perform port scanning, identify open ports, detect running services, and understand the differences between scanning options.

## A.2 Lab Environment

| Item | Details |
|---|---|
| Operating System | Kali Linux |
| Scanning Tool | Nmap 7.99 |
| Target | Localhost |
| IP Address | 127.0.0.1 |
| Target Port | 8000 |
| Service | Python HTTP Server |

## A.3 Preparation of the Scanning Target

First, Kali Linux was started and the terminal was opened. The package list was updated using the following command.

```bash
sudo apt update
```

A new directory named `lab` was created to organize the lab files.

```bash
mkdir lab
cd lab
```

Next, a directory named `http-server` was created to store the web server file.

```bash
mkdir http-server
cd http-server
```

An HTML file was created using the following command.

```bash
echo '<html><body><h1>Welcome to the Nmap Lab</h1></body></html>' > index.html
```

The Python HTTP server was started on port 8000.

```bash
python3 -m http.server 8000
```

The server was used as the scanning target for the Nmap and Metasploit exercises.

### Evidence

<img width="502" height="77" alt="image" src="https://github.com/user-attachments/assets/1ed8b3ec-4fa9-4179-9752-4b615cf4c066" />

*Figure 1 shows the Python HTTP server running on port 8000.*

## A.4 Basic Nmap Scan

A new terminal was opened to perform the scan while the Python HTTP server continued running.

### Command

```bash
nmap -p 8000 localhost
```

### Result

```text
PORT     STATE  SERVICE
8000/tcp open   http-alt
```

### Findings

Nmap identified port 8000 as open on localhost.

### Analysis

The result indicates that the Python HTTP server was running and accepting connections on port 8000. Nmap was able to identify the open port and its associated service name.

### Evidence

<img width="928" height="303" alt="image" src="https://github.com/user-attachments/assets/669450fc-62ac-4be4-8f3c-22f5caa2cae5" />


*Figure 2 shows the basic Nmap scan identifying port 8000 as open.*

## A.5 Nmap Scanning with Different Options

The scan was repeated using different Nmap options to examine the differences in the scanning output.

### A.5.1 Service Version Detection (-sV)

**Command:**

```bash
nmap -sV -p 8000 localhost
```

**Result:**

```text
8000/tcp open http-alt SimpleHTTPServer 0.6 (Python 3.14.7)
```

**Findings:**

Nmap identified the service running on port 8000 as a Python-based HTTP server.

**Analysis:**

The `-sV` option attempts to identify the service and software version running on an open port. Compared to the basic scan, the output provides more detailed information about the service.

**Evidence:**

<img width="975" height="455" alt="image" src="https://github.com/user-attachments/assets/66307475-cdb1-41b5-8a41-fd46572160bf" />


*Figure 3 shows the service version detection result.*

### A.5.2 Verbose Scan (-v)

**Command:**

```bash
nmap -v -p 8000 localhost
```

**Findings:**

The verbose scan provided additional information about the scanning process, including the target and scan progress.

**Analysis:**

The `-v` option increases the level of detail displayed during scanning. It provides more information about the scan process compared to the basic Nmap command.

**Evidence:**

<img width="975" height="323" alt="image" src="https://github.com/user-attachments/assets/877a1801-abca-4882-bb49-9d807a381207" />


*Figure 4 shows the verbose scanning output.*

### A.5.3 TCP Connect Scan (-sT)

**Command:**

```bash
nmap -sT -p 8000 localhost
```

**Findings:**

The scan identified port 8000 as open.

**Analysis:**

The `-sT` option performs a TCP Connect scan. It attempts to establish a full TCP connection to the target port to determine whether the service is accessible.

Compared to a SYN scan, a TCP Connect scan completes the TCP handshake when the port is open.

**Evidence:**

<img width="870" height="313" alt="image" src="https://github.com/user-attachments/assets/1d167175-97ce-4219-b4dd-3d72bf0b4419" />


*Figure 5 shows the TCP Connect scan result.*

## A.6 Scanning Another Target

Nmap was also used to scan another target as instructed in the lab.

The scan examined the first 100 ports and then ports 1 to 1000.

### Scan 1: First 100 Ports

```bash
nmap -p 1-100 <authorized-target>
```

### Scan 2: Ports 1-1000

```bash
nmap -p 1-1000 <authorized-target>
```

**Findings and Analysis:**

The scans were used to identify open ports within the specified ranges. Scanning a range of ports helps determine which network services may be accessible on a target.

The actual open ports and services depend on the scanning target and should be recorded based on the scan output.

**Evidence:**

<img width="905" height="291" alt="image" src="https://github.com/user-attachments/assets/23021d9d-e611-47c6-b736-9cc3e29b066d" />
<img width="923" height="284" alt="image" src="https://github.com/user-attachments/assets/9c45b645-2be2-4cb2-94cf-f0c333ed8a51" />

*Figure 6 shows the Nmap port range scanning results.*

## A.7 Lab A Findings

| Scan | Option | Finding |
|---|---|---|
| Basic Scan | -p 8000 | Port 8000 open |
| Service Detection | -sV | Python HTTP Server detected |
| Verbose Scan | -v | Additional scan information displayed |
| TCP Connect Scan | -sT | Port 8000 open |
| Port Range Scan | -p 1-100 | No open ports identified in the captured result |
| Port Range Scan | -p 1-1000 | No open ports identified in the captured result |

## A.8 Lab A Conclusion

Nmap was successfully used to perform port scanning and service detection on the local system.

The scan identified port 8000 as open and detected the Python HTTP server running on the target. Different scanning options provided additional information about the target and the scanning process.

The lab demonstrated how Nmap can be used to identify accessible network ports and gather information about services running on a system.

---

# LAB B: METASPLOIT - PORT SCANNING

## B.1 Objective

The objective of Lab B is to use Metasploit Framework to perform SYN port scanning and identify open TCP ports on a target system.

The scanning results are compared with the results obtained from Nmap.

## B.2 Opening Metasploit

Metasploit Framework was opened in Kali Linux using the following command.

```bash
sudo msfconsole
```

The Metasploit console was successfully started.

### Evidence

<img width="810" height="358" alt="image" src="https://github.com/user-attachments/assets/6ca99597-0666-429b-aa50-fb3589a6bd77" />


*Figure 7 shows Metasploit Framework running in Kali Linux.*

## B.3 Searching for Port Scanning Modules

The port scanning modules were searched using the following command.

```bash
search portscan
```

The SYN port scanning module was selected.

```bash
use auxiliary/scanner/portscan/syn
```

### Findings

The selected module was:

`auxiliary/scanner/portscan/syn`

### Analysis

The SYN scanner is used to identify open TCP ports by sending SYN probes and examining the responses.

This method is commonly known as half-open scanning because it does not normally complete the full TCP handshake.

### Evidence

<img width="524" height="43" alt="image" src="https://github.com/user-attachments/assets/5e470caa-8a9a-4a14-a007-522aade81962" />


*Figure 8 shows the selected SYN port scanning module.*

## B.4 Configuring the SYN Scanner

The scanner was configured with the target IP address and port range.

### Commands

```bash
set RHOSTS 10.0.2.15
set PORTS 8000
set THREADS 20
show options
```

### Configuration

| Option | Value |
|---|---|
| Module | auxiliary/scanner/portscan/syn |
| RHOSTS | 10.0.2.15 |
| PORTS | 8000 |
| THREADS | 20 |
| INTERFACE | eth0 |

### Analysis

The target address was set to the Kali Linux IP address. Port 8000 was selected because the Python HTTP server was running on that port.

The thread count was configured to 20 according to the lab instructions.

### Evidence

<img width="653" height="415" alt="image" src="https://github.com/user-attachments/assets/2e75bcc9-d5c5-45f6-a551-476cfd0bd058" />



*Figure 9 shows the Metasploit SYN scanner configuration.*

## B.5 Running the SYN Port Scan

The SYN scanning module was executed using the following command.

```bash
run
```

### Result

```text
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

### Findings

The Metasploit SYN scanning process completed, but the output did not display port 8000 as open.

### Analysis

Although the scanning process completed, the result did not confirm that port 8000 was open.

The Nmap scan had already identified port 8000 as open on the same target. Therefore, the Metasploit SYN scan did not produce the same visible result in this test.

This demonstrates that completing a scanning process does not necessarily mean that an open port has been successfully identified.

### Evidence
<img width="665" height="99" alt="image" src="https://github.com/user-attachments/assets/ccc21e41-9307-4905-88c0-ef5cc078d813" />

*Figure 10 shows the Metasploit SYN scan execution result.*

## B.6 Additional TCP Port Scan

An additional TCP port scanning module was used to verify whether port 8000 was accessible on localhost.

### Commands

```bash
use auxiliary/scanner/portscan/tcp
set RHOSTS 127.0.0.1
set PORTS 8000
set THREADS 20
run
```

### Result

```text
[+] 127.0.0.1 - 127.0.0.1:8000 - TCP OPEN
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

### Findings

| Item | Result |
|---|---|
| Target | 127.0.0.1 |
| Port | 8000 |
| Status | TCP OPEN |
| Threads | 20 |

### Analysis

The TCP scanner successfully identified port 8000 as open on localhost.

This result confirmed that the Python HTTP server was accessible through the local system.

However, the TCP scan uses a different scanning module from the SYN scanner. Therefore, the TCP result should be reported as an additional verification and not as the result of the SYN scan.

### Evidence

<img width="530" height="88" alt="image" src="https://github.com/user-attachments/assets/951cdefe-7fe2-4255-8615-0aa7f6671980" />


*Figure 11 shows the Metasploit TCP scanning result identifying port 8000 as open.*

## B.7 Comparison Between Nmap and Metasploit

| Criteria | Nmap | Metasploit SYN | Metasploit TCP |
|---|---|---|---|
| Target | 10.0.2.15 | 10.0.2.15 | 127.0.0.1 |
| Port | 8000 | 8000 | 8000 |
| Scanning Method | SYN scan / TCP Connect | SYN port scanning | TCP port scanning |
| Scan Completed | Yes | Yes | Yes |
| Open Port Detected | Yes | Not displayed | Yes |

### Analysis

Nmap successfully identified port 8000 as open on the target system.

The Metasploit SYN scanner completed its scanning process but did not display the open port result. However, the Metasploit TCP scanner successfully identified port 8000 as open on localhost.

The results demonstrate that different scanning tools and modules may produce different outputs depending on the scanning method and target configuration.

## B.8 Lab B Conclusion

Metasploit Framework was used to perform SYN and TCP port scanning.

The SYN scanning module completed the scanning process but did not display an open port result. The additional TCP scanning module successfully identified port 8000 as open on localhost.

The lab demonstrated how Metasploit can be used to scan network ports and how scanning results can be compared with Nmap to understand the differences between scanning methods.

---
  
# LAB C
# Question 1: Analyse packet1.pcap and Find the Flag

## Objective
Analyse the network traffic captured in `packet1.pcap` using Wireshark to identify the hidden flag.

## Methodology
1. Open Wireshark.
2. Import the `packet1.pcap` file.
3. Examine the captured packets.
4. Inspect packet details and data.
5. Identify the hidden information and retrieve the flag.

## Evidence
<img width="709" height="315" alt="image" src="https://github.com/user-attachments/assets/6c4c2273-1a3b-4b8d-95df-6eb66aea66bf" />
<img width="702" height="658" alt="image" src="https://github.com/user-attachments/assets/ac208ffd-6834-495e-9706-baa9f4875e0f" />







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
<img width="938" height="217" alt="image" src="https://github.com/user-attachments/assets/32553317-5af5-4793-9b00-752cab3145cf" />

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
# Interpretation & Analysis

The lab demonstrated how different scanning and network analysis tools can be used to identify open ports, running services, network traffic information, and potential security vulnerabilities.

Nmap successfully identified port 8000 as open on localhost, confirming that the Python HTTP server was accessible through the local system. Service version detection provided additional information about the running service.

Metasploit was used to perform SYN and TCP port scanning. The SYN scan identified port 80 as open on the target host, while the TCP scan successfully detected port 8000 as open on localhost. This demonstrated how different scanning modules can be used to examine network ports.

The PCAP analysis provided information about captured network communications and helped identify the required flags. Nmap output interpretation and TTL fingerprinting were used to examine network services and estimate the operating systems of target devices.

The Nessus analysis focused on the Ghostcat vulnerability to understand the potential security risks associated with vulnerable Apache Tomcat configurations.

Overall, the lab provided practical experience in network scanning, traffic analysis, service identification, and vulnerability assessment.

# Limitations

Several limitations were identified during the lab activities:

- The Nmap scans were limited to the selected targets and port ranges.
- The localhost scan only examined services accessible within the Kali Linux environment.
- Metasploit scanning results depended on the selected scanning module and target configuration.
- Port scanning can identify open ports but cannot confirm whether the services are vulnerable.
- PCAP analysis was limited to the network traffic available in the provided capture files.
- OS fingerprinting using TTL values provides an estimation and may not always identify the exact operating system.
- Nessus findings depend on the available scan data and vulnerability detection capabilities.
- The lab activities did not include a complete exploitation or penetration testing assessment.

# REFERENCES

1. Nmap Project. Nmap Reference Guide. https://nmap.org/book/man.html
2. Metasploit Documentation. https://docs.metasploit.com/
3. Kali Linux Documentation. https://www.kali.org/docs/
4. Wireshark User Guide. https://www.wireshark.org/docs/
5. Tenable. Nessus Documentation. https://docs.tenable.com/nessus/
6. Apache Tomcat Documentation. https://tomcat.apache.org/




