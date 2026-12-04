
# Lab 4 — Active Activity (Web Penetration Test)

**Name:** NUR ALEA BATRISYIA BINTI MOHD FADZLY  
**Class / Section:** L01-B03 
**Course:** BCSS  
**Date:** 19/11/2026  
**Submission Due:** 20/11/2026

> **Scope & Authorization:** All testing was performed against a deliberately vulnerable training application (DVWA) running locally in a Docker container on my own machine. No third-party, production, or unauthorized system was tested.

---

## 1. Target Setup (Victim)

| Item | Value |
|---|---|
| Application | Damn Vulnerable Web Application (DVWA) |
| Docker Image | `vulnerables/web-dvwa` |
| Deployment | Docker container |
| Host OS | Debian Linux (inside container) |
| Web Server | Apache |
| Database | MariaDB / MySQL |
| Web Process User | `www-data` |
| URL / Port | `http://127.0.0.1:8080` |
| Security Level | Low |

### Setup Command

```bash
sudo docker run -d -p 8080:80 vulnerables/web-dvwa
```

The application was accessed through the local browser. The database was initialized using the DVWA Setup page, and the security level was set to Low before testing.

### Evidence

<img width="624" height="488" alt="image" src="https://github.com/user-attachments/assets/1f2dd416-5e5f-4338-9999-87828804b680" />

<img width="456" height="452" alt="image" src="https://github.com/user-attachments/assets/06b5edd9-7eac-4c79-a436-a4f4ec6d3f81" />


---

## 2. Attacker Host (Own Host)

| Item | Value |
|---|---|
| Machine / OS | Kali Linux on WSL2 |
| Host Machine | Windows Desktop |
| Shell | ZSH |
| Target URL | `http://127.0.0.1:8080` |
| Tools Used | Browser, Docker, John the Ripper |

### Evidence

<img width="636" height="505" alt="image" src="https://github.com/user-attachments/assets/4a550a98-5d61-42f7-af1c-ea93067566bc" />


---

## 3. Methodology

The penetration test was conducted using the following steps:

1. **Setup:** Deployed DVWA in a Docker container, initialized the database, and configured the security level to Low.
2. **Testing:** Tested selected web vulnerability modules using manual payloads.
3. **Exploitation:** Attempted to exploit the identified vulnerabilities and observed the application responses.
4. **Credential Testing:** Extracted password hashes through SQL Injection and tested them using John the Ripper with the RockYou wordlist.
5. **Evidence Collection:** Captured screenshots of the payloads, results, and successful exploitation for the report.

---

## 4. Findings

### Finding 1 — OS Command Injection (Critical)

**Location:** Command Injection module (`/vulnerabilities/exec/`), Ping a device field.

**Description:**

The application accepts user input and passes it to an operating system command without proper sanitization. This allows additional commands to be executed through the input field.

**Payload:**

```bash
127.0.0.1; whoami
```

**Result:**

The application returned the ping result followed by:

```text
www-data
```

This confirms that the additional operating system command was executed under the web server account.

**Impact:**

An attacker may execute arbitrary operating system commands with the privileges of the web server process. This may allow unauthorized access to files, sensitive information, and further compromise of the system.

**Evidence:**

<img width="446" height="416" alt="image" src="https://github.com/user-attachments/assets/c11d5580-5379-4fcb-a8d5-b30d8d79f025" />


---

### Finding 2 — SQL Injection (Critical)

**Location:** SQL Injection module (`/vulnerabilities/sqli/`), User ID field.

**Description:**

The application directly includes user input in an SQL query without proper parameterization. This allows the input to modify the logic of the SQL statement.

**Payload:**

```sql
1' OR '1'='1
```

**Result:**

The application returned multiple user records instead of a single record.

The following users were displayed:

| First Name | Surname |
|---|---|
| admin | admin |
| Gordon | Brown |
| Hack | Me |
| Pablo | Picasso |
| Bob | Smith |

This confirms that the SQL query can be manipulated through the input field.

**Impact:**

An attacker may access database information without proper authorization. Depending on the vulnerability and database permissions, SQL Injection may also allow modification or deletion of data.

**Evidence:**

<img width="637" height="478" alt="image" src="https://github.com/user-attachments/assets/77871947-1be8-4275-92e3-7fd6d09fe668" />


---

### Finding 3 — Weak Password Storage (Unsalted MD5) (High)

**Location:** SQL Injection module and the application's `users` database table.

**Description:**

The application stores passwords using unsalted MD5 hashes. MD5 is not suitable for secure password storage because it is fast to calculate and does not provide sufficient resistance against password cracking.

**Method:**

First, SQL Injection was used to retrieve usernames and password hashes from the `users` table.

The extracted hashes were then tested using John the Ripper with the RockYou wordlist.

**Command:**

```bash
john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt
```

To display the recovered passwords:

```bash
john --show --format=raw-md5 hashes.txt
```

**Result:**

All five password hashes were successfully cracked.

| Username | Recovered Password |
|---|---|
| admin | password |
| gordonb | abc123 |
| 1337 | charley |
| pablo | letmein |
| smithy | password |

The final output showed:

```text
5 password hashes cracked, 0 left
```

**Impact:**

If an attacker obtains the password database, weak password hashing makes it easier to recover the original passwords. Recovered passwords may also be used to access other accounts if users reuse the same passwords.

**Evidence:**

<img width="453" height="300" alt="image" src="https://github.com/user-attachments/assets/8978041e-1661-4f67-adcf-4d7102eca4f9" />

<img width="665" height="485" alt="image" src="https://github.com/user-attachments/assets/1a366f20-38d8-4091-9300-71078d3ee464" />

<img width="652" height="258" alt="image" src="https://github.com/user-attachments/assets/fbfd65ab-9567-4a5a-a50d-8313dca616b8" />

---

### Finding 4 — Reflected Cross-Site Scripting (XSS) (High)

**Location:** XSS (Reflected) module (`/vulnerabilities/xss_r/`).

**Description:**

The application reflects user input into the web page without proper output encoding. This allows injected JavaScript to execute in the browser.

**Payload:**

```html
<script>alert('XSS')</script>
```

**Result:**

A JavaScript alert popup displaying `XSS` appeared successfully in the browser.

This confirms that the input was interpreted as executable JavaScript instead of being displayed as plain text.

**Impact:**

An attacker may execute malicious scripts in a victim's browser. Depending on the application's security controls, this may lead to session theft, unauthorized actions, or manipulation of the page content.

**Evidence:**

<img width="644" height="428" alt="image" src="https://github.com/user-attachments/assets/08b9ff46-cca8-4e28-af5c-fc98149fb46a" />


---

## 5. Limitations

- Testing was conducted using DVWA at the Low security level.
- Only selected vulnerability modules were tested.
- The testing was conducted in a local Docker environment and does not represent a real production system.
- The findings were verified through manual testing and observed application responses.
- Other vulnerability modules, including CSRF, File Upload, File Inclusion, and other XSS variants, were not exhaustively tested.
- The impact of each vulnerability may differ depending on the security controls and configuration of a real system.

---

## 6. Interpretation & Analysis

The testing identified several weaknesses in the DVWA application.

First, Command Injection showed that user input could be used to execute additional operating system commands. This is a serious issue because an attacker may gain access to the web server environment and perform unauthorized activities using the privileges of the web process.

Second, SQL Injection allowed the application to return multiple user records by manipulating the SQL query. This shows that the application does not properly separate user input from SQL commands.

Third, the extracted password hashes were successfully cracked using John the Ripper and the RockYou wordlist. This demonstrates that using a weak password hashing algorithm can make password recovery easier when the database is exposed.

Finally, Reflected XSS allowed JavaScript to execute in the browser through user input. This may affect users who access a vulnerable page and can lead to further browser-based attacks.

Overall, the findings show that improper input handling and weak password storage can create serious security risks. Although the testing was conducted in a deliberately vulnerable application, the same types of weaknesses may also occur in real web applications.

### Recommended Remediations

| Finding | Recommended Fix |
|---|---|
| Command Injection | Avoid passing user input to shell commands. Use safe APIs and strict allow-list validation. |
| SQL Injection | Use parameterized queries or prepared statements and apply least-privilege database permissions. |
| Weak Password Storage | Use a slow, salted password hashing algorithm such as bcrypt or Argon2. |
| Reflected XSS | Apply proper output encoding and validate user input according to its context. |

---

## 7. References

- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP Command Injection: https://owasp.org/www-community/attacks/Command_Injection
- OWASP SQL Injection: https://owasp.org/www-community/attacks/SQL_Injection
- OWASP Cross-Site Scripting: https://owasp.org/www-community/attacks/xss/
- OWASP Password Storage Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- Damn Vulnerable Web Application (DVWA): https://github.com/digininja/DVWA
- John the Ripper: https://www.openwall.com/john/

---

