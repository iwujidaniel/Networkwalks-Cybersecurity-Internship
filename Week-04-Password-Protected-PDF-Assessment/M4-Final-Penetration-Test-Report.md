# M4 – Final Penetration Testing Report

**Project:** Mediroza General Hospital Security Assessment  
**Programme:** Networkwalks Cybersecurity Internship  
**Batch:** B084A  
**Analyst:** Iwuji Daniel M.  
**Assessment Date:** November 2026

## 1. Executive Summary

This report consolidates the findings from the four modules of the Week 4 security assessment of Mediroza General Hospital.

The assessment covered reconnaissance, web application security observations, password-protected PDF auditing and analysis of a supplied database backup.

The assessment identified security concerns involving publicly accessible backup data, directory listing exposure, document password strength and web application security configuration.

## 2. Scope and Authorisation

The assessment was conducted as part of the Networkwalks cybersecurity internship exercise on the designated training target:

`https://medirozahospital.com`

Activities were limited to the assigned assessment scope and supplied training materials.

No denial-of-service testing or social engineering was performed.

## 3. Tools and Methodology

Tools and techniques used included:

- Kali Linux
- WHOIS and DNS lookup utilities
- WAFW00F
- Burp Suite
- Web browser and HTTP inspection
- Networkwalks Hash Calculator
- Networkwalks Password Cracker
- John the Ripper
- PDF utilities
- SQL database backup inspection and analysis

The assessment followed four modules:

- **M1:** Reconnaissance and initial web application security assessment.
- **M2:** Password-protected PDF assessment.
- **M3:** Database backup analysis.
- **M4:** Consolidation of findings, risk assessment and recommendations.

## 4. Key Findings

### Finding 1: Publicly Accessible Database Backup

**Severity: High**

A database backup file was discovered in the publicly accessible `/old/` directory.

The backup contained staff and shareholder records, including sensitive-looking staff information and salary data.

Analysis identified:
- 30 staff records.
- 10 shareholder records.
- Staff salary information.
- Shareholder ownership information.

**Risk:** Public exposure of database backups can result in unauthorised access to confidential organisational information.

**Recommendation:**
- Remove database backups from publicly accessible directories.
- Store backups outside the web root.
- Restrict backup access through appropriate access controls.
- Review backup storage and retention practices.
- Rotate credentials if any exposed credentials are identified.

### Finding 2: Public Patient Directory Listing

**Severity: Medium**

The `/patient/` directory displayed a publicly accessible directory listing containing application files and directories, including `login.php`, `portal.php`, `download.php`, `logout.php`, `reports/` and `error_log`.

A direct request to `/patient/reports/` returned HTTP 403 Forbidden.

**Risk:** Directory listing may expose application structure and assist further reconnaissance. Public exposure of error logs could reveal sensitive technical information.

**Recommendation:**
- Disable directory indexing.
- Restrict access to error logs.
- Ensure patient reports are protected by authentication and authorisation.
- Review file permissions and download handlers.

### Finding 3: Patient Portal Authentication Observation

**Severity: Potential High – Further Validation Required**

During the assigned login assessment, a SQL injection-style input was associated with apparent access to the patient portal and the listing of three password-protected PDF documents.

However, the behaviour was not independently reproduced and conclusively validated as SQL injection during this assessment.

**Risk:** If SQL injection authentication bypass is confirmed, an attacker could potentially gain unauthorised access to protected application functionality.

**Recommendation:**
- Review authentication queries and database interaction.
- Use parameterised SQL statements.
- Apply server-side input handling.
- Implement secure session management.
- Conduct controlled validation of the suspected authentication weakness.

### Finding 4: HTTP Security Header Hardening

**Severity: Low – Configuration Improvement**

Inspection of the captured HTTP response identified several security headers that were not observed, including:

- Content-Security-Policy
- X-Frame-Options
- X-Content-Type-Options
- Strict-Transport-Security

The captured session cookie included the Secure attribute. HttpOnly and SameSite were not observed in the response inspected.

**Risk:** Missing security headers may reduce protection against certain browser-based attacks.

**Recommendation:**
- Configure appropriate security response headers.
- Review session cookie attributes.
- Enforce HTTPS throughout the application.

### Finding 5: Password-Protected PDF Documents

**Severity: Medium – Password Strength Concern**

Three supplied training PDF documents were assessed.

- Report 1: Password successfully recovered.
- Report 2: Password successfully recovered.
- Report 3: Password hash extracted, but password not recovered using the available tested wordlists.

**Risk:** Weak document passwords may be susceptible to offline wordlist-based guessing.

**Recommendation:**
- Use long, unique and unpredictable passwords.
- Avoid common words and predictable patterns.
- Protect confidential documents using layered access controls.
- Store and share password-protected documents securely.

## 5. Database Analysis – M3

The supplied database backup was examined without importing it into the live database.

The analysis identified:

| Metric | Result |
|---|---:|
| Staff records | 30 |
| Total monthly payroll | ZAR 2,027,000 |
| Average monthly salary | ZAR 67,566.67 |
| Highest monthly salary | ZAR 160,000 |
| Lowest monthly salary | ZAR 19,000 |
| Shareholder records | 10 |
| Total ownership | 100% |
| Total shares | 1,000,000 |
| Largest ownership | 18% |
| Smallest ownership | 4% |

The findings demonstrate the level of organisational information exposed through the publicly accessible database backup.

## 6. Overall Risk Assessment

The most significant confirmed concern was the publicly accessible database backup containing staff and shareholder information.

The patient directory listing also exposed application structure. The suspected authentication weakness requires further validation before it can be treated as a confirmed SQL injection vulnerability.

The PDF assessment demonstrated successful recovery of two document passwords, while the third remained unrecovered.

## 7. Consolidated Recommendations

1. Remove sensitive database backups from public web directories.
2. Disable directory indexing across sensitive application directories.
3. Restrict access to application logs and confidential documents.
4. Review and strengthen authentication mechanisms.
5. Use parameterised queries to prevent SQL injection.
6. Apply appropriate HTTP security headers.
7. Strengthen PDF password requirements.
8. Review access permissions and session management.
9. Conduct periodic security assessments and remediation reviews.

## 8. Limitations

- The suspected authentication bypass was not independently confirmed through a complete technical validation.
- The third PDF password was not recovered using the available tested wordlists.
- The database analysis was limited to the supplied backup file.
- Findings reflect the application behaviour and evidence observed during the assessment period.

## 9. Conclusion

The Week 4 assessment demonstrated practical experience in reconnaissance, web application security inspection, password-protected document auditing and database analysis.

The assessment identified a publicly exposed database backup, directory listing exposure, security configuration weaknesses and document password concerns.

Remediation of the identified issues, followed by a verification assessment, is recommended to improve the security of the application and protect confidential organisational information.

**End of Report**

**Networkwalks Cybersecurity Internship – Batch B084A**
