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
