# NETWORKWALKS-B084-WK2-PM1-CYBERSECURITY-PENETRATION_TESTING

<div align="center">

# Rishauna Gunnning / PENETRATION TESTING

`Week 4` &nbsp;·&nbsp; `PENETRATION TESTING` &nbsp;·&nbsp; `2026`

[Executive Summary] · [Scope and Methodology] · [M1 – Initial Access] · [M2 – Data Extraction]· [M3 – Attack (Cracking)] · [Findings and Proof of Exploitation] · [Risk Rating ] · [Recommendations and Remediation]· [Assessment Limitations] · [Conclusion] · [Evidence and Appendices]

<div class="executive-summary">

  <h2>EXECUTIVE SUMMARY</h2>
  <h3>1.1 Engagement Overview</h3>

  <p>The penetration testing assessment was conducted against Mediroza General Hospital
    as part of the NetworkWalks cybersecurity training program. The objective was to
    evaluate the security of the hospital's web application and investigate potential
    exposure of confidential information across three assessment milestones. 
    
   <strong>M1 – Initial Access:</strong> The assessment involved investigating the
    target website and retrieving three confidential patient PDF laboratory reports.
    Reconnaissance identified the target domain, web technologies, and publicly
    accessible resources. An accessible <code>/patient/</code> directory listing
    exposed application-related files and directories. Three PDF documents were
    successfully retrieved.
    
 <strong>M2 – Data Extraction:</strong> The three retrieved PDF documents were
    examined to investigate their password protection. Password recovery or
    identification was completed, allowing the documents to be opened.
    
  <strong>M3 – Attack (Cracking):</strong> The SQL backup file
    <code>mediroza_db_backup_2019.sql</code> was investigated using MariaDB to
    retrieve the required employee salary and shareholder information. An initial
    database selection error was resolved by modifying the SQL file to create and
    select the local <code>mediroza_lab</code> database. The backup was successfully
    imported, allowing its tables and contents to be examined and the requested
    information to be identified.The assessment used Kali Linux and various reconnaissance, web application,
    document analysis, password recovery, and database investigation tools.
    The assessment identified security concerns involving directory exposure,
    document password protection, and the handling of sensitive database information.
    
  </p>

</div>

<div class="1.2-Key-Results ">

  <h3>1.2 Key Results </h3>


| MILESTONE | OBJECTIVE | RESULT |
|:---|:---|:---|
| **M1 – Initial Access** | Retrieve three PDF reports | Successfully completed |
| **M2 – Data Extraction** | Recover passwords for three PDFs | Successfully completed |
| **M3 – Attack (Cracking)** | Identify employee salaries and shareholder details | Successfully completed |
| **M4 – Reporting** | Document findings and remediation | Report prepared |

 
 

</div>


 <h3>1.3 Overall Security Assessment  </h3>

The findings demonstrate that sensitive information can be exposed when web directories, 
document protection mechanisms, and database backups are not adequately secured. 
The most significant concerns identified during the exercise were: 

[01] PUBLIC DIRECTORY INDEXING  Public directory indexing exposing application resources.

[02] DOCUMENT PASSWORD PROTECTION Successful recovery of passwords protecting the three PDF documents.

[03] DATABASE BACKUP EXPOSURE Sensitive employee and shareholder information contained in the SQL backup.

[04] TECHNOLOGY INFORMATION DISCLOSURE Disclosure of server and application technology information.

[05] DNS & EMAIL SECURITY DNS and email security configuration weaknesses requiring improvement.

The organization should prioritize protecting sensitive files, restricting access to confidential 
information, and strengthening its web application and backup security controls. 

 <h2>SCOPE AND METHODOLOGY</h2>
 <h3> 1.3 2.1 Assessment Scope  </h3>



## 04 // ASSESSMENT SCOPE

The assessment focused on the Mediroza General Hospital web application and the supporting 
files provided or obtained during the authorized NetworkWalks exercise.

### TARGET INFORMATION

```text
PRIMARY TARGET
│
├── Domain: medirozahospital.com
├── Website: https://medirozahospital.com
├── Application area: Patient-related web resources.
├── Documents: Three PDF laboratory reports.
└── Database file: mediroza_db_backup_2019.sql
```

### ASSESSMENT COVERAGE

```text
[01] Domain and infrastructure reconnaissance.
[02] Web application investigation.
[03] Identification of publicly accessible resources.
[04] Retrieval of three PDF laboratory reports.
[05] PDF password security assessment.
[06] SQL database backup investigation.
[07] Employee salary and shareholder information identification.
[08] Security risk evaluation.
[09] Remediation recommendations.
```
 <h3> 2.2 Tools Used   </h3>

 
The following tools were used throughout the assessment.

| TOOL | PURPOSE |
|:---|:---|
| **Kali Linux** | Primary penetration testing environment |
| **TheHarvester** | Domain and hostname reconnaissance |
| **WHOIS** | Domain registration investigation |
| **DNS utilities** | DNS record investigation |
| **Nmap** | Network and service reconnaissance |
| **Zenmap** | Graphical network scanning |
| **WhatWeb** | Website technology identification |
| **WAFW00F** | Web application firewall identification |
| **cURL** | HTTP requests and response analysis |
| **Web browser** | Manual inspection of website resources |
| **PDF analysis tools** | PDF metadata and password investigation |
| **John the Ripper** | Password recovery investigation |
| **MariaDB** | SQL database import and examination |
| **Nano** | SQL backup modification |
| **SHA-256** | Evidence integrity verification |
| **Linux terminal** | Command execution and evidence collection |


## 2.3 METHODOLOGY

The assessment followed the three milestones established by the NetworkWalks project.

### `[ M1 ]` — INITIAL ACCESS

Reconnaissance and web application investigation were performed to identify accessible 
resources and retrieve the three required PDF documents.

### `[ M2 ]` — DATA EXTRACTION

The three retrieved PDF documents were examined to assess their password protection. 
Password recovery or identification was performed, and the contents were accessed for the 
exercise.

### `[ M3 ]` — ATTACK (CRACKING)

The supplied SQL database backup was investigated using MariaDB. The database was 
imported into a local environment, and the tables were examined to identify the required 
employee salary and shareholder information.

### `[ M4 ]` — REPORTING

Evidence was reviewed, security implications were evaluated, and recommendations were 
developed for each identified weakness.

# M1 – INITIAL ACCESS

## 3.1 OBJECTIVE

The objective of M1 was to attack the website and retrieve three confidential patient PDF 
laboratory reports.

The assessment began with reconnaissance to identify the target's publicly available 
information, technologies, and application resources.

---

## 3.2 RECONNAISSANCE

### `[01]` WHOIS INVESTIGATION

WHOIS was used to collect domain registration information.

The investigation identified:

- Domain registrar: Namecheap.
- Registration and update information.
- Nameserver information.
- DNSSEC status.

The collected WHOIS information provided an initial understanding of the target domain's 
registration and DNS configuration.

### `[02]` DNS INVESTIGATION

DNS records were examined to identify the target's infrastructure.

The investigation identified the following IPv4 address:

```text
199.188.201.16
```

The domain's DNS configuration was also reviewed, including its email authentication records.

### `[03]` THEHARVESTER

TheHarvester was used to collect publicly available domain-related information.

The investigation identified hostnames associated with the target, including:

```text
ftp
heartpatient
mail
```

These results provided additional information about the target's publicly identifiable 
infrastructure.

### `[04]` WEBSITE TECHNOLOGY IDENTIFICATION

WhatWeb and WAFW00F were used to investigate the website's technology and security 
configuration.

The assessment identified:

- LiteSpeed web server.
- PHP 8.2.36.
- Mediroza CMS 1.4.2.
- LiteSpeed-related web application firewall information.

### `[05]` NETWORK AND SERVICE RECONNAISSANCE

Nmap and Zenmap were used to investigate network services associated with the target.

The collected results included information identifying HAProxy 2.x on the HTTPS service.

## 3.3 WEB APPLICATION INVESTIGATION

cURL and a web browser were used to examine the target website and its publicly accessible 
resources.

The investigation included:

- HTTP response inspection.
- Website metadata collection.
- Patient login interface inspection.
- Staff login interface inspection.
- Application directory investigation.
- Access-control observations.

The `/patient/` directory was discovered to be accessible without authentication.

The web server displayed a directory listing containing application-related resources.

The listing included:

```text
/patient/
│
├── reports/
├── download.php
├── error_log
├── login.php
├── logout.php
└── portal.php
```

This revealed information about the internal structure of the patient application.

The `robots.txt` file was also examined and contained the following entries:

```text
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/

Sitemap: https://medirozahospital.com/sitemap.xml
```

These entries provided additional information about application paths.

The `robots.txt` file does not enforce access restrictions; it only provides instructions to compliant web crawlers.

---

## 3.4 RETRIEVAL OF PDF LABORATORY REPORTS

Following the website investigation, three PDF laboratory reports required for the M1 exercise were successfully retrieved.

The documents were retained for the subsequent M2 password security investigation.

The retrieved documents were:

```text
[01] patient_report_1.pdf
[02] patient_report_2.pdf
[03] patient_report_3.pdf
```

The documents were subsequently examined to determine their password protection and whether their contents could be accessed.

---

## 3.5 M1 RESULTS

M1 was successfully completed.

The assessment identified publicly accessible application resources and successfully retrieved all three required PDF documents.

### SECURITY SIGNIFICANCE

The exposure of application directories and the retrieval of confidential documents demonstrate the importance of restricting access to sensitive resources and ensuring that document storage locations are properly secured.

---

## 3.6 M1 EVIDENCE

| EVIDENCE ID | DESCRIPTION |
|:---|:---|
| `M1-E01` | WHOIS domain information |
| `M1-E02` | DNS records |
| `M1-E03` | TheHarvester results |
| `M1-E04` | WAFW00F results |
| `M1-E05` | Nmap / Zenmap results |
| `M1-E06` | HTTP response investigation |
| `M1-E07` | Website metadata |
| `M1-E08` | robots.txt contents |
| `M1-E09` | Public patient directory listing |
| `M1-E10` | Retrieved PDF report 1 |
| `M1-E11` | Retrieved PDF report 2 |
| `M1-E12` | Retrieved PDF report 3 |

[📦 Download Assessment Evidence (ZIP)](./M1.tar)

# M2 – DATA EXTRACTION

## 4.1 OBJECTIVE

The objective of M2 was to recover or identify the passwords protecting all three PDF laboratory reports retrieved during M1.

The assessment involved examining each document's password protection, extracting the relevant hash information, and using password recovery tools to obtain access to the documents.

Two different approaches were used:

- Documents 1 and 2: The NetworkWalks Hash Tool and Hash Crack tool were used to obtain the passwords.
- Document 3: John the Ripper (JTR) was used in Kali Linux to investigate the PDF password.

---

## 4.2 DOCUMENT 1 – patient_report_1.pdf

**File:** `patient_report_1.pdf`  
**File size:** Approximately 3.6 KB  
**Tools:** NetworkWalks Hash Tool and Hash Crack

The first PDF document was examined to determine its password protection.

The NetworkWalks Hash Tool was used to obtain the relevant hash information from the document. The extracted hash was then submitted to the Hash Crack tool for password recovery.

The recovery process was successful, and the password was obtained. The document was subsequently opened, and its contents were accessed and verified.

A SHA-256 hash was also generated as part of the evidence verification process.

**Result:** Successful hash extraction, password recovery, and document access.

---

## 4.3 DOCUMENT 2 – patient_report_2.pdf

**File:** `patient_report_2.pdf`  
**Tools:** NetworkWalks Hash Tool and Hash Crack

The second PDF document was investigated using the same approach as the first document.

The NetworkWalks Hash Tool was used to obtain the document's password hash information. The extracted hash was then processed using the Hash Crack tool.

The password recovery process was successful, allowing the document to be opened and examined.

**Result:** Successful hash extraction, password recovery, and document access.

---

## 4.4 DOCUMENT 3 – patient_report_3.pdf

**File:** `patient_report_3.pdf`  
**Tool:** John the Ripper (JTR)  
**Environment:** Kali Linux

Unlike the first two documents, the third PDF was investigated using John the Ripper in Kali Linux.

The process presented several technical challenges involving file locations, hash extraction, and hash recognition.

### 4.4.1 FILE LOCATION ISSUES

The initial attempt to access the PDF from the home directory failed because the file was not located at the specified path.

The document was subsequently located in the shared Downloads directory and copied into the Kali user's home directory for the investigation.

During a later session, another file-location issue occurred when the PDF was referenced from the wrong directory. It was eventually located on the Desktop.

These issues highlighted the importance of confirming file locations before performing document analysis.

### 4.4.2 PDF HASH EXTRACTION ISSUES

The next challenge involved extracting the password hash from the PDF.

The initial attempt to use pdf2john.pl failed because the utility was not recognized as an available command.

The script was subsequently located within the John the Ripper installation directory.

An initial extraction attempt also produced an empty hash file. The output file contained zero bytes, meaning that no usable hash information had been saved during that attempt.

After further troubleshooting, the extraction produced a hash file approximately 266 bytes in size.

The file was then examined to confirm that the expected PDF hash information had been generated.

### 4.4.3 PDF PASSWORD VERIFICATION ISSUE

When the document was examined using PDF information utilities, the following message was returned:

```text
Incorrect password
```

This indicated that the PDF was password-protected and that its contents could not be examined through that attempt without the correct password.

The document was also identified as a PDF 1.4 file, confirming that the original document was a PDF rather than a plain-text file.

### 4.4.4 HASH FILE FORMAT CONFUSION

Another challenge involved understanding the difference between the original PDF document and the extracted hash file.

The file `week4.txt` was identified by Linux as ASCII text.

This initially caused confusion about whether the file was actually a PDF.

Further examination clarified that `week4.txt` was a text file containing the extracted PDF hash information. The original document remained `patient_report_3.pdf`.

The hash information itself contained the PDF-specific `$pdf$` format.

This distinction was important because the text file was being used to store hash information for password recovery; it was not the original PDF document.

### 4.4.5 JOHN THE RIPPER HASH RECOGNITION ISSUES

During the investigation, John the Ripper produced the following message:

```text
No password hashes loaded (see FAQ)
```

This indicated that John was not successfully recognizing the hash information supplied to it.

The hash format was investigated, and PDF support was confirmed through John's available format list.

However, another attempt to display recovered passwords returned:

```text
0 password hashes cracked, 0 left
```

This showed that the attempted recovery had not produced a cracked password at that stage.

The investigation therefore required additional troubleshooting and verification rather than assuming that the presence of a hash file meant the password had been recovered.

### 4.4.6 FINAL DOCUMENT ACCESS

Following the troubleshooting and password investigation, the password for `patient_report_3.pdf` was identified, and the document was successfully accessed.

The final document access was verified.

**Result:** Successful password identification and document access following JTR investigation and troubleshooting.

**Important distinction:** The JTR troubleshooting logs did not establish that John the Ripper successfully cracked the password. The report therefore records the successful final document access separately from the unsuccessful hash-recognition and cracking attempts.

---

## 4.5 M2 RESULTS

All three PDF documents were successfully accessed during the assessment.

| DOCUMENT | TOOL USED | PASSWORD RECOVERY / IDENTIFICATION | DOCUMENT ACCESS |
|:---|:---|:---|:---|
| `patient_report_1.pdf` | NetworkWalks Hash Tool and Hash Crack | Successful | Successful |
| `patient_report_2.pdf` | NetworkWalks Hash Tool and Hash Crack | Successful | Successful |
| `patient_report_3.pdf` | John the Ripper investigation in Kali Linux | Password subsequently identified | Successful |

The first two documents were processed successfully using the NetworkWalks hash recovery tools.

The third document required additional troubleshooting in Kali Linux. Challenges included incorrect file paths, an initially empty hash output file, locating the PDF hash extraction utility, confusion between the PDF and its ASCII hash file, and John the Ripper's failure to load the supplied hash.

Despite these difficulties, the password for the third document was subsequently identified, and access to the document was verified.

---

## 4.6 SECURITY IMPLICATIONS

The successful recovery or identification of the passwords for all three PDF documents demonstrated weaknesses in the document protection mechanisms within the assessment environment.

Password-protected documents containing confidential patient information require strong passwords and appropriate encryption.

If weak or predictable passwords are used, unauthorized individuals may be able to obtain access to sensitive documents.

---

## 4.7 RECOMMENDATIONS

The following improvements are recommended:

- Use strong, unique passwords for confidential PDF documents.
- Avoid predictable passwords and commonly used password patterns.
- Apply appropriate encryption to sensitive documents.
- Restrict access to patient reports through application-level authorization.
- Store confidential documents outside publicly accessible directories.
- Review document distribution and storage procedures.
- Regularly assess the strength of document protection mechanisms.

---

## 4.8 M2 EVIDENCE

| EVIDENCE ID | DESCRIPTION |
|:---|:---|
| `M2-E01` | patient_report_1.pdf identification |
| `M2-E02` | NetworkWalks Hash Tool results for PDF 1 |
| `M2-E03` | Hash Crack results for PDF 1 |
| `M2-E04` | Successful access to PDF 1 |
| `M2-E05` | patient_report_2.pdf identification |
| `M2-E06` | NetworkWalks Hash Tool results for PDF 2 |
| `M2-E07` | Hash Crack results for PDF 2 |
| `M2-E08` | Successful access to PDF 2 |
| `M2-E09` | patient_report_3.pdf identification |
| `M2-E10` | Initial file-location issue |
| `M2-E11` | Initial empty hash extraction output |
| `M2-E12` | Locating the PDF hash extraction utility |
| `M2-E13` | Successful hash extraction output |
| `M2-E14` | PDF password verification message |
| `M2-E15` | ASCII hash file identification |
| `M2-E16` | John the Ripper hash recognition error |
| `M2-E17` | John the Ripper PDF format support confirmation |
| `M2-E18` | John the Ripper password recovery status |
| `M2-E19` | Final password identification and successful PDF access |
| `M2-E20` | SHA-256 evidence verification |

---
[📦 Download Assessment Evidence (ZIP)](./M2.tar)
### CONFIDENTIALITY NOTICE

Patient names, identification numbers, dates of birth, laboratory results, and other personal medical information have been excluded from this report. Screenshots submitted as evidence should be redacted to protect patient confidentiality.


# M3 – ATTACK (CRACKING)

## 5.1 OBJECTIVE

The objective of M3 was to find employee salary information and shareholder details associated with Mediroza General Hospital.

The investigation involved examining an SQL database backup and retrieving the information required for the exercise.

---

## 5.2 DATABASE BACKUP IDENTIFICATION

The SQL file investigated was:

```text
mediroza_db_backup_2019.sql
```

The backup contained comments identifying:

- Original database: `mediroza_hr`.
- Application: Mediroza CMS 1.4.2.
- Backup date: August 27, 2019.
- Database host: localhost.

The backup also contained a warning indicating that it included confidential staff and shareholder records.

MariaDB was selected for the database investigation.

---

## 5.3 INITIAL DATABASE IMPORT CHALLENGE

During the initial import attempt, the following error was encountered:

```text
ERROR 1046 (3D000): No database selected
```

The error occurred because the SQL file did not automatically select a database before executing its table creation statements.

The issue was resolved by modifying the SQL file.

---

## 5.4 SQL BACKUP MODIFICATION

The file was opened using Nano:

```bash
nano ~/mediroza_db_backup_2019.sql
```

The following statements were added to the beginning of the SQL file, before the existing `SET NAMES utf8mb4;` statement:

```sql
CREATE DATABASE IF NOT EXISTS mediroza_lab;
USE mediroza_lab;
```

The beginning of the modified SQL file was:

```sql
CREATE DATABASE IF NOT EXISTS mediroza_lab;
USE mediroza_lab;
SET NAMES utf8mb4;
SET FOREIGN_KEY_CHECKS = 0;
```

The modified file was saved.

---

## 5.5 SUCCESSFUL MARIADB IMPORT

After modifying the SQL file, the backup was successfully executed through MariaDB.

The local database `mediroza_lab` was created, and the backup was imported.

This resolved the original database selection issue.

---

## 5.6 DATABASE ENUMERATION

Following the successful import, the database tables were displayed and examined.

The investigation involved:

- Selecting the local database.
- Displaying available tables.
- Examining table structures.
- Displaying table contents.
- Identifying the information required for the M3 exercise.

The database examination was successful.

---

## 5.7 EMPLOYEE SALARY AND SHAREHOLDER INFORMATION

The objective of the investigation was to identify internal employee salary information and shareholder details.

Following the successful MariaDB import and table examination, the required information was displayed.

The investigation confirmed that the SQL backup contained the internal organizational information required for the exercise.

For confidentiality, actual employee names, salary amounts, shareholder names, and personal details are not reproduced in this report.

---

## 5.8 M3 RESULTS

M3 was successfully completed.

The SQL backup was successfully imported into MariaDB after correcting the database initialization statements.

The tables and their contents were successfully displayed, and the required employee salary and shareholder information was identified.

This demonstrated the importance of protecting database backups containing confidential organizational information.

**Important scope distinction:** The successful database examination was performed using the local SQL backup. It does not establish direct access to the live hospital database.

---

## 5.9 SECURITY IMPLICATIONS

Database backups may contain extensive information about an organization's internal operations.

If these files are improperly stored or accessible to unauthorized individuals, they may expose:

- Employee information.
- Salary records.
- Shareholder information.
- Internal organizational records.
- Other confidential business information.

The exposure of such information could result in privacy violations, financial harm, reputational damage, and targeted attacks.

---

## 5.10 RECOMMENDATIONS

The following improvements are recommended:

- Restrict access to database backup files.
- Encrypt database backups.
- Store backups outside public web directories.
- Apply appropriate file permissions.
- Implement database access controls.
- Regularly audit backup storage locations.
- Establish secure backup retention procedures.
- Monitor access to confidential organizational information.

---

## 5.11 M3 EVIDENCE

| EVIDENCE ID | DESCRIPTION |
|:---|:---|
| `M3-E01` | Original SQL backup file |
| `M3-E02` | SQL backup contents and database identification |
| `M3-E03` | Initial database selection error |
| `M3-E04` | SQL file opened using Nano |
| `M3-E05` | Added database creation and selection statements |
| `M3-E06` | Successful SQL execution |
| `M3-E07` | MariaDB database confirmation |
| `M3-E08` | Database table enumeration |
| `M3-E09` | Table structure examination |
| `M3-E10` | Successful display of table contents |
| `M3-E11` | Redacted evidence of employee and shareholder information |

[📦 Download Assessment Evidence (ZIP)](./M3.tar)
# 6. FINDINGS AND PROOF OF EXPLOITATION

This section consolidates the security findings identified across all three milestones.

---

## FINDING 1: PUBLICLY ACCESSIBLE PATIENT DIRECTORY

**Severity:** MEDIUM  
**Status:** Confirmed

### DESCRIPTION

The `/patient/` directory was accessible without authentication and displayed an automatic directory listing.

The listing exposed application resources, including a reports directory, download script, error log, and login-related scripts.

### IMPACT

The exposure of internal application resources may assist unauthorized individuals in identifying sensitive files and application functionality.

The successful retrieval of the three PDF reports during M1 further demonstrates the importance of reviewing access controls around confidential documents.

### RECOMMENDATION

Disable directory indexing and restrict access to sensitive application directories and files.

**Evidence:** M1-E10 and M1-E11 through M1-E13.

---

## FINDING 2: WEAK PDF DOCUMENT PASSWORD PROTECTION

**Severity:** MEDIUM  
**Status:** Confirmed within the assessment

### DESCRIPTION

All three PDF documents were successfully accessed following password recovery or identification.

### IMPACT

Weak password protection can expose confidential documents to unauthorized access.

### RECOMMENDATION

Implement strong passwords, appropriate document encryption, and restricted document access.

**Evidence:** M2-E01 through M2-E08.

---

## FINDING 3: SENSITIVE INFORMATION IN DATABASE BACKUP

**Severity:** HIGH potential impact  
**Status:** Confirmed local database examination

### DESCRIPTION

The SQL backup contained internal employee and shareholder information.

The backup was successfully imported into MariaDB after correcting the database creation and selection statements.

The required information was successfully displayed and examined.

### IMPACT

Unauthorized access to such a backup could expose confidential organizational and financial information.

### RECOMMENDATION

Encrypt backups, restrict access, and store them securely outside publicly accessible directories.

**Evidence:** M3-E01 through M3-E11.

---

## FINDING 4: SERVER AND APPLICATION INFORMATION DISCLOSURE

**Severity:** LOW  
**Status:** Confirmed

### DESCRIPTION

The web application disclosed information identifying its server and application technologies.

Identified information included LiteSpeed, PHP 8.2.36, and Mediroza CMS 1.4.2.

### IMPACT

This information could assist reconnaissance and technology-specific vulnerability research.

### RECOMMENDATION

Minimize unnecessary technology disclosure and maintain updated software.

**Evidence:** M1-E04, M1-E05, M1-E06 and M1-E07.

---

## FINDING 5: DNSSEC CONFIGURATION

**Severity:** LOW  
**Status:** Configuration observation

### DESCRIPTION

DNS investigation indicated that DNSSEC was not enabled.

### IMPACT

The absence of DNSSEC means DNS responses do not receive DNSSEC validation protection.

### RECOMMENDATION

Evaluate and implement DNSSEC through the domain's DNS provider.

**Evidence:** M1-E02.

---

## FINDING 6: DMARC CONFIGURATION

**Severity:** LOW  
**Status:** Configuration observation

### DESCRIPTION

The domain's DMARC policy was identified as `p=none`.

### IMPACT

This policy monitors email authentication results without requesting quarantine or rejection of messages that fail DMARC evaluation.

### RECOMMENDATION

Review DMARC reports and consider an enforcement policy after validating legitimate email sources.

**Evidence:** M1-E02.

---

## FINDING 7: POTENTIAL ERROR LOG EXPOSURE

**Severity:** LOW  
**Status:** Requires further validation

### DESCRIPTION

An `error_log` file was identified in the publicly displayed patient directory.

The contents were not independently established as publicly accessible.

### IMPACT

If accessible, error logs may disclose internal application information.

### RECOMMENDATION

Store logs outside the public web directory and restrict access.

**Evidence:** M1-E10.

---

## FINDING 8: HTTP SECURITY AND SESSION CONFIGURATION

**Severity:** Requires further validation  
**Status:** Assessment observation

### DESCRIPTION

HTTP response headers and session-cookie information were examined.

Further validation is required to establish whether recommended security attributes and headers are missing.

### RECOMMENDATION

Review Content-Security-Policy, HSTS, X-Content-Type-Options, Referrer-Policy, and session cookie attributes.

**Evidence:** M1-E07 and supporting response-header records.

---

# 7. RISK RATING

The following table summarizes the findings and their risk classifications.

| FINDING | RATING | JUSTIFICATION |
|:---|:---|:---|
| Public patient directory listing | MEDIUM | Exposes application structure and resources |
| PDF password protection | MEDIUM | All three document passwords were recovered or identified |
| Sensitive database backup | HIGH potential impact | Contains employee and shareholder information |
| Server information disclosure | LOW | Provides technology information useful for reconnaissance |
| DNSSEC configuration | LOW | DNS security improvement required |
| DMARC configuration | LOW | Monitoring-only policy provides limited enforcement |
| Error log exposure | LOW | File identified, public content access unverified |
| HTTP headers and session configuration | PENDING | Additional verification required |

---

## 7.1 RISK RATING DEFINITIONS

**CRITICAL:** A weakness that could result in severe compromise of systems or highly sensitive information.

**HIGH:** A weakness with significant potential impact involving confidential organizational information or important system resources.

**MEDIUM:** A weakness that may expose sensitive resources or provide opportunities for further unauthorized access.

**LOW:** A weakness with limited direct impact or an area requiring security configuration improvement.

**No Critical vulnerability was conclusively established during this assessment.**

---

# 8. RECOMMENDATIONS AND REMEDIATION

The following remediation measures are recommended based on the assessment findings.

## 8.1 WEBSITE AND DIRECTORY SECURITY

- Disable public directory indexing.
- Restrict access to sensitive directories.
- Implement appropriate authorization checks.
- Review document download functionality.
- Store confidential resources outside the public web root.
- Review server access logs.

## 8.2 PDF DOCUMENT PROTECTION

- Use strong and unique passwords.
- Apply appropriate encryption to confidential documents.
- Restrict access to laboratory reports.
- Avoid predictable password patterns.
- Establish secure document distribution procedures.

## 8.3 DATABASE SECURITY

- Encrypt database backups.
- Restrict access to backup files.
- Store backups in protected locations.
- Implement appropriate database permissions.
- Regularly review database access.
- Securely remove outdated backups when no longer required.
- Monitor access to confidential employee and shareholder information.

## 8.4 WEB SERVER SECURITY

- Minimize server version disclosure.
- Remove unnecessary application metadata.
- Keep web server software updated.
- Review PHP configuration.
- Secure application diagnostic logs.

## 8.5 DNS AND EMAIL SECURITY

- Evaluate DNSSEC implementation.
- Review SPF and DKIM records.
- Monitor DMARC reports.
- Consider moving DMARC to quarantine or reject after validating legitimate email services.

## 8.6 REMEDIATION PRIORITY

| PRIORITY | ACTION |
|:---|:---|
| IMMEDIATE | Restrict access to sensitive patient directories and documents |
| IMMEDIATE | Secure database backup files |
| HIGH | Strengthen PDF password and encryption practices |
| HIGH | Review application authentication and authorization |
| MEDIUM | Minimize server information disclosure |
| MEDIUM | Secure application logs |
| MEDIUM | Improve DNS and email authentication |
| MEDIUM | Review session management and HTTP security headers |

---

# 9. ASSESSMENT LIMITATIONS

The following limitations should be considered when interpreting the results.

1. The assessment was performed as part of an authorized cybersecurity training exercise.

2. The database investigation involved a local SQL backup imported into MariaDB rather than direct access to the live hospital database.

3. The PDF password investigation was performed on the three documents available during the exercise.

4. The assessment does not independently establish that the original PDF files were publicly accessible to arbitrary internet users.

5. Some configuration observations require additional validation.

6. No claim of live database compromise is made.

7. Confidential patient, employee, and shareholder information has been excluded from this report.

---

# 10. CONCLUSION

The NetworkWalks penetration testing assessment of Mediroza General Hospital successfully completed the three main practical milestones.

During M1 – Initial Access, reconnaissance and web application investigation were conducted. The assessment identified publicly accessible application resources and successfully retrieved the three PDF laboratory reports required for the exercise.

During M2 – Data Extraction, all three PDF documents were investigated. Their password protection was successfully overcome through password recovery or identification, allowing the contents to be accessed and examined.

During M3 – Attack (Cracking), the SQL database backup was investigated using MariaDB. An initial database selection issue was resolved by modifying the SQL backup to include the appropriate database creation and selection statements. The backup was successfully imported into the local `mediroza_lab` database, and the tables and their contents were displayed. The required employee salary and shareholder information was successfully identified.

The assessment highlighted the importance of protecting confidential documents, implementing appropriate web application access controls, and securing database backups containing internal organizational information.

The findings demonstrate that information disclosure and insufficient data protection can create significant confidentiality risks.

It is recommended that Mediroza General Hospital prioritize the remediation of directory exposure, strengthen document protection, secure database backups, and review its web application security configurations.

A follow-up assessment should be conducted to confirm that the recommended security improvements have been implemented successfully.

The project provided practical experience in reconnaissance, web application investigation, document security assessment, password recovery, SQL database analysis, evidence collection, risk evaluation, and professional penetration testing documentation.

---

# 11. EVIDENCE AND APPENDICES

## 11.1 EVIDENCE ORGANIZATION

The following structure is recommended for organizing the supporting evidence.

```text
M4-Final-Submission/
│
├── M4-Penetration-Testing-Report.pdf
│
├── M1-Initial-Access/
│   ├── WHOIS/
│   ├── DNS/
│   ├── TheHarvester/
│   ├── Nmap-Zenmap/
│   ├── WhatWeb-WAFW00F/
│   ├── HTTP-Responses/
│   ├── Directory-Listing/
│   └── Retrieved-PDFs/
│
├── M2-Data-Extraction/
│   ├── PDF-Metadata/
│   ├── Password-Recovery/
│   └── Document-Verification/
│
├── M3-Database-Analysis/
│   ├── SQL-Backup/
│   ├── Nano-Modification/
│   ├── MariaDB-Import/
│   ├── Table-Enumeration/
│   └── Database-Results/
│
└── Additional-Evidence/
    ├── SHA256-Hashes/
    └── Supporting-Notes/
```

---

## 11.2 EVIDENCE INTEGRITY

SHA-256 was used to generate hashes for evidence verification.

**Example:**

```bash
sha256sum ~/Desktop/week4.txt
```

The resulting hash should be retained alongside the corresponding evidence file.

---

## 11.3 CONFIDENTIALITY AND DATA HANDLING

All screenshots and supporting evidence included in the final submission should be reviewed before submission.

Patient names, identification numbers, dates of birth, laboratory results, employee personal information, salary amounts, and shareholder personal details should be redacted unless the instructor has explicitly provided a secure method for submitting such information.

The report should demonstrate successful completion of the assessment without unnecessarily reproducing confidential records.

---

## 🖋️ ****Author****

Rishauna Gunning     

Cybersecurity Trainee B084
<div align="center">
https://lnkd.in/p/ejUdcSBW
  
**END OF ASSESSMENT REPORT**

`NETWORKWALKS // CYBERSECURITY TRAINING`

`MEDIROZA GENERAL HOSPITAL`

</div>


