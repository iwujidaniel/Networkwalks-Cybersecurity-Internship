# M2 – Password-Protected PDF Assessment Methodology

## 1. Objective
To assess the password protection applied to three training PDF documents supplied for the Mediroza General Hospital web application security assessment.

## 2. Scope
The assessment covered:
- `patient_report_1.pdf`
- `patient_report_2.pdf`
- `patient_report_3.pdf`

The exercise was limited to the supplied training documents and approved assessment environment.

## 3. Tools Used
- Kali Linux
- Networkwalks Hash Calculator
- Networkwalks Password Cracker
- John the Ripper (Jumbo)
- RockYou wordlist
- PDF utilities

## 4. Methodology

### Step 1: PDF Identification
Identified the three supplied PDF files and confirmed that they were password-protected.

### Step 2: Hash Extraction
Used the PDF option in the Networkwalks Hash Calculator to extract password-verification hashes from the training PDFs. The extracted hashes used the `$pdf$` format.

### Step 3: Password Auditing
Submitted the extracted hashes to the Networkwalks Password Cracker and tested available wordlist candidates, including the RockYou wordlist.

### Step 4: Verification and Content Review
Successfully recovered the passwords for Report 1 and Report 2. Opened the documents and reviewed their contents for the assessment. Sensitive-looking content was redacted in the evidence prepared for publication.

### Step 5: Third PDF Assessment
Extracted the hash for Report 3 and attempted password recovery using the available wordlists and John the Ripper. The password was not recovered during the assessment.

## M2 – Password-Protected PDF Assessment

Assessed three password-protected training PDF documents as part of the Week 4 security assessment.

### Activities Completed
- Extracted PDF password hashes using the Networkwalks Hash Calculator.
- Conducted wordlist-based password auditing using the Networkwalks Password Cracker.
- Successfully recovered passwords for Reports 1 and 2.
- Reviewed and redacted the contents of the two recovered PDFs.
- Extracted the hash for Report 3 and attempted recovery, but the password was not recovered with the available wordlists.

### Results
- PDFs assessed: 3
- Hashes extracted: 3
- Passwords recovered: 2
- Passwords not recovered: 1

### Documentation and Evidence
- [M2 Methodology](Week-04-Password-Protected-PDF-Assessment/M2-Methodology.md)
- [M2 PDF Password Audit Report](Week-04-Password-Protected-PDF-Assessment/M2-PDF-Password-Audit-Report.md)
- [Redacted PDF Evidence and Screenshots](Week-04-Password-Protected-PDF-Assessment/)

### Key Learning
The exercise demonstrated how weak PDF passwords can be exposed through offline wordlist-based attacks and highlighted the importance of strong, unique passwords and secure document handling.


## 5. Results

| Document | Hash Extraction | Password Recovery |
|---|---|---|
| Report 1 | Successful | Successful |
| Report 2 | Successful | Successful |
| Report 3 | Successful | Unsuccessful |

## 6. Limitations
- The available wordlists did not recover the password for Report 3.
- The John the Ripper attempt did not produce a recovered password.
- The results do not establish that Report 3's password is impossible to recover.

## 7. Security Recommendations
- Use strong, unique passwords for protected documents.
- Avoid relying on PDF password protection as the only safeguard for confidential information.
- Restrict access to sensitive documents through appropriate authentication and authorisation controls.
- Store and share password-protected documents securely.
- Review document access and password-management practices periodically.

## 8. Conclusion
The assessment demonstrated successful hash extraction and password recovery for two of the three supplied training PDFs. The third PDF remained protected after the attempted wordlist-based audit. The exercise highlighted the importance of strong password selection and layered document security.

**Assessment:** Networkwalks Cybersecurity Internship – Week 4  
**Batch:** B084A  
## Week 4 – Mediroza General Hospital Security Assessment

### M1 – Reconnaissance and Web Application Assessment
- [M1 Reconnaissance Report](Week-04-Reconnaissance-and-Web-Assessment/WK4-Mediroza-M1-Reconnaissance-Report.md)
- [M1 Screenshots and Evidence](Week-04-Reconnaissance-and-Web-Assessment/Screenshots/)

### M2 – Password-Protected PDF Assessment
- [M2 Methodology](Week-04-Password-Protected-PDF-Assessment/M2-Methodology.md)
- [M2 PDF Password Audit Report](Week-04-Password-Protected-PDF-Assessment/M2-PDF-Password-Audit-Report.md)
- [M2 Screenshots and Evidence](Week-04-Password-Protected-PDF-Assessment/Screenshots/)

### M3 – Database Analysis
- [M3 Database Analysis Report](Week-04-Database-Analysis/WK4-Mediroza-M3-Database-Analysis-Report.md)
- [M3 Screenshots and Evidence](Week-04-Database-Analysis/Screenshots/)

### M4 – Final Consolidated Penetration Testing Report
- [M4 Final Report](Week-04-Password-Protected-PDF-Assessment/M4-Final-Penetration-Test-Report.md)
