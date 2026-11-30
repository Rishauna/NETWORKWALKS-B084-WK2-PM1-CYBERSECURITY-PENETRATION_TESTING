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
