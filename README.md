# 🌐 Mediroza General Hospital Black-Box Web Application Penetration Testing Assessment


## 📌 Project Overview

This project involved conducting a black-box penetration testing and vulnerability assessment as part of a practical cybersecurity training exercise provided by **Networkwalks**.

The assessment focused on reconnaissance, identifying web application entry points, analysing password-protected PDF documents, examining file metadata and investigating sensitive information exposure.

##  🔎 Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| WHOIS | Domain information gathering |
| DIG | DNS enumeration |
| cURL | HTTP requests and response inspection |
| Burp Suite | HTTP traffic interception and analysis |
| ExifTool | PDF metadata extraction |
| qpdf | PDF decryption and encryption verification |
| John the Ripper | Password recovery practice |
| Mousepad | SQL backup inspection |

## 💻 Milestone 1 – Initial Reconnaissance

The first milestone focused on gathering information about the target website and identifying potential entry points.

### Activities Performed

- Conducted WHOIS enumeration to gather domain registration information.
- Performed DNS enumeration to identify A and MX records.
- Retrieved and inspected the website's homepage source code.
- Identified staff and patient login pages.
- Examined `robots.txt` and the website sitemap.
- Inspected login forms and HTTP responses using cURL.
- Used Burp Suite to capture and analyse website traffic.

### Key Observations

- Identified the `/staff/login.php` and `/patient/login.php` endpoints.
- Discovered `/patient/`, `/staff/` and `/old/` paths in `robots.txt`.
- Examined the website's authentication form structure.
- Identified `/old/` as a path relevant to further investigation.

## 💻 Milestone 2 – PDF Discovery and Password Recovery

The second milestone focused on examining three password-protected patient laboratory reports.

### Activities Performed

- Identified three PDF files: `patient_report_1.pdf`, `patient_report_2.pdf` and `patient_report_3.pdf`.
- Worked with PDF password extraction and recovery tools.
- Installed qpdf in Kali Linux.
- Used qpdf to decrypt a password-protected PDF.
- Verified the decrypted file's encryption status.

### Key Learning Outcomes

- Understanding PDF password protection.
- Practising password recovery techniques.
- Using qpdf to decrypt PDF documents.
- Understanding the importance of strong document passwords.

## 💻 Milestone 3 – Deep Reconnaissance and Critical Data Exposure

The third milestone focused on analysing the retrieved files and investigating further information exposure.

### Activities Performed

- Used ExifTool to extract metadata from the unlocked PDF.
- Examined the PDF Author and Comments metadata fields.
- Identified an internal reference to a database backup in the `/old/` directory.
- Connected the metadata clue to the `/old/` path previously discovered during reconnaissance.
- Examined the `mediroza_db_backup_2019.sql` database backup provided in the exercise.
- Identified the `staff` and `shareholders` database tables.
- Analysed employee job titles, departments and monthly salary information.
- Examined shareholder names, share percentages and share classes.
- Correlated the PDF metadata author identifier with a matching staff record.

### Key Finding

The PDF metadata contained an internal comment referencing a database backup location. Further examination of the SQL backup revealed staff and shareholder information.

This demonstrated how exposed document metadata and improperly protected database backups can lead to sensitive information disclosure.

## Findings Summary

| ID | Finding | Location | Risk |
|---|---|---|---|
| F1 | Username enumeration | `patient/login.php` | Medium |
| F2 | SQL injection authentication bypass | `patient/login.php` | Critical |
| F3 | Patient PDF reports accessible after login bypass | Patient portal / reports | High |
| F4 | Weak PDF passwords | `patient_report_*.pdf` | High |
| F5 | Sensitive metadata in a patient PDF | `patient_report_3.pdf` | Medium |
| F6 | Legacy backup directory with directory listing enabled | `/old/` | Critical |
| F7 | Staff and shareholder data exposed in a plain-text database backup | SQL database backup | Critical |


## Skills Developed

- Information gathering and reconnaissance.
- DNS and domain enumeration.
- Web application inspection.
- HTTP traffic analysis.
- Authentication and access-control assessment.
- PDF password recovery and decryption.
- File metadata analysis.
- SQL database backup analysis.
- Identification of information-disclosure vulnerabilities.
- Technical documentation and penetration testing reporting.

## Conclusion

Through these three milestones, I gained practical experience using cybersecurity tools to investigate a web application, analyse protected documents and trace information exposure across different sources of evidence.

The project strengthened my understanding of how reconnaissance, file analysis and vulnerability assessment work together during a penetration testing engagement.

## Disclaimer

This project was provided by **Networkwalks for educational and practical cybersecurity training purposes only**.

This repository documents the learning activities and findings from the training exercise. No confidential patient records, personal identification numbers, employee contact details, passwords or unredacted database backups should be published.
