# NETWORKWALKS-B084-WK2-PM1-CYBERSECURITY-PENETRATION_TESTING

<div align="center">

# Rishauna Gunnning / PENETRATION TESTING

`Week 4` &nbsp;·&nbsp; `PENETRATION TESTING` &nbsp;·&nbsp; `2026`

[Executive Summary] · [Scope and Methodology] · [M1 – Initial Access] · [M2 – Data Extraction]· [M3 – Attack (Cracking)] · [Findings and Proof of Exploitation] · [Risk Rating ] · [Recommendations and Remediation]· [Assessment Limitations] · [Conclusion] · [Evidence and Appendices]

</div>
<h2 align="center">EXECUTIVE SUMMARY</h2>

### 1.1 Engagement Overview


This penetration testing assessment was conducted against Mediroza General Hospital as part 
of the NetworkWalks cybersecurity training programme. 
The primary objective was to evaluate the security of the hospital's web application and 
investigate potential exposure of confidential information through three practical assessment 
milestones. 
The engagement consisted of three main activities: 
● M1 – Initial Access: Investigate the target website and retrieve three confidential patient 
PDF laboratory reports. 
● M2 – Data Extraction: Investigate and recover the password protection on all three 
retrieved PDF documents. 
● M3 – Attack (Cracking): Investigate the hospital's SQL database backup and retrieve 
the required employee salary and shareholder information. 
The assessment was conducted using Kali Linux and several reconnaissance, web application, 
document analysis, password recovery, and database investigation tools. 
During M1, reconnaissance activities identified information about the target domain, web 
technologies, and publicly accessible application resources. An accessible /patient/ 
directory listing was identified, exposing several application-related files and directories. The 
three PDF reports required for the exercise were successfully retrieved. 
During M2, all three PDF documents were investigated. Password recovery or identification was 
successfully completed, and the documents were opened for examination. 
During M3, a database backup named mediroza_db_backup_2019.sql was investigated 
using MariaDB. The SQL file initially encountered a database selection error. This was resolved 
by modifying the SQL file to create and select a local database named mediroza_lab. The 
backup was successfully imported, and the database tables and their contents were displayed. 
The required employee salary and shareholder information was successfully identified. 
The assessment demonstrated weaknesses involving directory exposure, document password 
protection, and the handling of sensitive database information.
