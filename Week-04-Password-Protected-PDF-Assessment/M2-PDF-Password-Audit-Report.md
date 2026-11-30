# M2 – PDF Password Audit Report

## 1. Overview
This assessment examined the password protection of three training PDF documents obtained during the authorised Week 4 security assessment.

## 2. Findings

### Report 1
- PDF hash successfully extracted.
- Password successfully recovered using the Networkwalks Password Cracker.
- Document opened and reviewed.
- Redacted evidence saved as `pdf1`.

### Report 2
- PDF hash successfully extracted.
- Password successfully recovered using the Networkwalks Password Cracker.
- Document opened and reviewed.
- Redacted evidence saved as `pdf2`.

### Report 3
- PDF hash successfully extracted.
- Password recovery attempted using the available wordlists.
- John the Ripper recognised the PDF hash format, but no password was recovered.
- Further testing was not completed.

## 3. Results Summary

| Metric | Result |
|---|---:|
| PDFs assessed | 3 |
| Hashes extracted | 3 |
| Passwords recovered | 2 |
| Passwords not recovered | 1 |
| Recovery success rate | 66.7% |

## 4. Security Implications
The successful recovery of two PDF passwords demonstrates that password-protected documents may be vulnerable to offline wordlist-based password guessing when passwords are weak or included in available candidate lists.

The unsuccessful recovery of Report 3 does not prove that its password is secure; it only indicates that the tested candidates did not recover it.

## 5. Recommendations
1. Use long, unique, unpredictable passwords for sensitive PDF documents.
2. Avoid common words, predictable patterns and reused passwords.
3. Use secure access controls and encryption for confidential documents.
4. Do not publish recovered passwords or unredacted hashes.
5. Review document protection practices regularly.

## 6. Conclusion
Two of the three supplied training PDFs were successfully opened following password recovery. The third remained protected after the available testing. The assessment demonstrates the value of strong passwords and layered document security.

**Project:** Networkwalks Cybersecurity Internship – Week 4  
**Batch:** B084A  
**Module:** M2 – Password-Protected PDF Assessment
