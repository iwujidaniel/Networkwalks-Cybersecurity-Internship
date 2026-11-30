
**Result:**

`v=spf1 +a +mx +ip4:199.188.201.7 +ip4:199.188.201.38 include:spf.web-hosting.com ~all`

**Observation:**
- An SPF (Sender Policy Framework) record is published for the domain.
- The record authorises the domain's A and MX records, two specified IPv4 addresses, and an included SPF mechanism.
- The `~all` mechanism indicates a soft-fail policy for senders not authorised by the preceding mechanisms.

**Security consideration:** The SPF policy was documented for further review. The presence of `~all` alone does not establish a vulnerability.
### 3.6 NS Records

**Command:** `dig medirozahospital.com NS`

**Identified nameservers:**
- `dns1.namecheaphosting.com`
- `dns2.namecheaphosting.com`

**Observation:** Two authoritative nameservers were identified. Both use the Namecheap Hosting nameserver domain.

### 3.7 SOA Record

**Command:** `dig medirozahospital.com SOA`

**Observed values:**

| Parameter | Value |
|---|---|
| Primary nameserver | dns1.namecheaphosting.com |
| Responsible-party field | cpanel.tech.namecheap.com |
| Serial number | 1791748523 |
| Refresh | 86400 seconds |
| Retry | 7200 seconds |
| Expire | 3600000 seconds |
| Minimum | 86400 seconds |
| TTL | 21600 seconds |# WEEK 4 — MEDIROZA GENERAL HOSPITAL
...........## M1: Initial Access — Passive Reconnaissance Report
**Project:** Penetration Testing and Vulnerability Assessment  
**Training Provider:** Networkwalks  
**Internship Batch:** B084A  
**Target Domain:** `medirozahospital.com`  
**Assessment Type:** Black-box penetration testing  
**Phase:** M1 — Initial Access / Reconnaissance  
**Analyst:** Iwuji Daniel M.  
**Date:** 22 November 2026

---

## 1. Executive Summary

This phase involved passive reconnaissance of the authorised training target, `medirozahospital.com`. The objective was to identify publicly available domain registration and DNS configuration information that could support subsequent assessment activities.

WHOIS and DNS queries were used to collect domain information, identify the resolved IPv4 address, examine mail infrastructure, and review publicly published DNS records.

The DNS queries completed successfully, returning `NOERROR` responses. One IPv4 address, two authoritative nameservers, three MX records, an SPF TXT record, and an SOA record were identified.

No vulnerability was confirmed during this passive reconnaissance phase. The findings provide a foundation for further in-scope assessment.

## 2. Scope and Methodology

**Authorised target:** `https://medirozahospital.com`

Activities performed:

- WHOIS domain registration lookup.
- DNS A record enumeration.
- DNS CNAME lookup for the `www` hostname.
- DNS MX record enumeration.
- DNS TXT record inspection.
- DNS NS record enumeration.
- DNS SOA record inspection.

**Tools used:**
- Kali Linux
- WHOIS
- DIG (DNS lookup utility)
- Google Public DNS (`8.8.8.8`)

**Rules of engagement:**
- Testing restricted to the authorised training target.
- No social engineering.
- No denial-of-service testing.
- No testing outside the agreed scope.
- Any unexpected real personal or confidential information must be protected and reported to the instructor.

## 3. Findings and Observations

### 3.1 WHOIS Reconnaissance

WHOIS information was retrieved successfully.

Three screenshots document the command output:

- `WK4-Mediroza-M1-01-WHOIS-Reconnaissance-Part1.png`
- `WK4-Mediroza-M1-02-WHOIS-Reconnaissance-Part2.png`
- `WK4-Mediroza-M1-03-WHOIS-Reconnaissance-Part3.png`

No personal registrant details were observed in the reviewed output.

### 3.2 DNS A Record

**Command:** `dig medirozahospital.com`

**Result:**
- DNS status: NOERROR
- IPv4 address: `199.188.201.16`
- TTL: 14,400 seconds

**Observation:** The domain resolved successfully to one IPv4 address in the observed response.

### 3.3 WWW CNAME Record

**Command:** `dig www.medirozahospital.com`

**Result:**
- `www.medirozahospital.com` resolves through a CNAME.
- CNAME destination: `medirozahospital.com`
- Final IPv4 address: `199.188.201.16`

**Observation:** The `www` hostname is configured as an alias of the root domain.

### 3.4 MX Records

**Command:** `dig medirozahospital.com MX`

**Identified mail servers:**

| Priority | Mail server |
|---|---|
| 5 | mx1-hosting.jellyfish.systems |
| 10 | mx2-hosting.jellyfish.systems |
| 20 | mx3-hosting.jellyfish.systems |

**Observation:** Three mail exchange records were identified, each with a different priority. Lower numerical priority indicates the preferred mail server during normal mail delivery.

### 3.5 TXT Records — SPF Policy

**Command:** `dig medirozahospital.com TXT`


**Observation:** The SOA record provides administrative and timing information for the domain's DNS zone. No vulnerability was established from these values alone.
## 4. Risk Rating

No confirmed security vulnerability was identified during this passive reconnaissance phase.

| Finding | Assessment |
|---|---|
| WHOIS information | Informational |
| DNS A record | Informational |
| WWW CNAME record | Informational |
| MX records | Informational |
| SPF TXT record | Informational — further review may be warranted |
| NS records | Informational |
| SOA record | Informational |

**Overall risk rating:** No confirmed vulnerability identified during M1 passive reconnaissance.

These observations should not be interpreted as evidence that the target is free from vulnerabilities. Further authorised assessment may reveal additional security issues.

## 5. Evidence and Supporting Files

**DNS evidence:**
- `WK4-Mediroza-M1-DNS-A-Record.txt`
- `WK4-Mediroza-M1-WWW-DNS-Record.txt`
- `WK4-Mediroza-M1-MX-Records.txt`
- `WK4-Mediroza-M1-TXT-Records.txt`
- `WK4-Mediroza-M1-NS-Records.txt`
- `WK4-Mediroza-M1-SOA-Record.txt`

**Screenshots:**
- `WK4-Mediroza-M1-01-WHOIS-Reconnaissance-Part1.png`
- `WK4-Mediroza-M1-02-WHOIS-Reconnaissance-Part2.png`
- `WK4-Mediroza-M1-03-WHOIS-Reconnaissance-Part3.png`
- `WK4-Mediroza-M1-04-Reconnaissance-Report-Part1.png`
- `WK4-Mediroza-M1-05-Reconnaissance-Report-Part2.png`
- `WK4-Mediroza-M1-06-Reconnaissance-Report-Part3.png`
- `WK4-Mediroza-M1-07-Reconnaissance-Report-Part4.png`
- `WK4-Mediroza-M1-08-Reconnaissance-Report-Part5.png`
- `WK4-Mediroza-M1-09-Reconnaissance-Report-Part6.png`

## 6. Limitations

- This phase focused on passive reconnaissance and publicly available domain information.
- No intrusive exploitation or vulnerability confirmation was performed.
- DNS and WHOIS observations represent the information returned at the time of testing.
- The assessment did not establish the security of the target's internal network, web application, or hosting environment.
- Further testing must remain within the written authorisation and agreed rules of engagement.

## 7. Conclusion

The M1 passive reconnaissance phase successfully collected and documented WHOIS and DNS information for the authorised training target, `medirozahospital.com`.

The assessment identified the domain's IPv4 address, WWW CNAME configuration, mail exchange servers, SPF policy, authoritative nameservers, and SOA information.

No confirmed vulnerability was established during this phase.

The collected information and supporting evidence provide a foundation for subsequent assessment activities, subject to the authorised project scope and instructor-approved testing procedures.

**End of M1 Passive Reconnaissance Report.**

### 3.8 Robots.txt Inspection

**URL:** `https://medirozahospital.com/robots.txt`

The robots.txt file returned the following directives:

- `/patient/`
- `/staff/`
- `/old/`

The file also identified the sitemap location:

`https://medirozahospital.com/sitemap.xml`

**Observation:** The robots.txt file publicly identifies paths that search engine crawlers are asked not to access. These directives do not enforce access restrictions and do not establish a vulnerability.

### 3.9 Sitemap Inspection

**URL:** `https://medirozahospital.com/sitemap.xml`

Four publicly listed pages were identified:

- `index.html`
- `about.html`
- `doctors.html`
- `contact.html`

**Observation:** The sitemap provides information about the website's publicly listed pages. The Patient Portal and Staff Login paths were not included in the observed sitemap.

### 3.10 Public Website Page Inspection

The four pages identified in the sitemap were examined through a web browser.

**About page:**
- Hospital history and establishment date.
- Hospital capacity and specialist information.
- Medical departments and stated accreditation.

**Doctors page:**
- Doctors' names.
- Medical specialisations.
- No clickable individual doctor profiles were identified during inspection.

**Contact page:**
- Hospital address.
- Email address.
- Telephone number.
- Opening hours.

**Homepage:**
- Main website navigation and publicly accessible hospital information were previously inspected.

**Security observation:** The reviewed pages displayed publicly accessible organisational and contact information. No confirmed vulnerability was established from these observations.


### Additional Screenshots — Public Website Reconnaissance

- `WK4-Mediroza-M1-13-Robots-Txt-Reconnaissance.png`
- `WK4-Mediroza-M1-14-Sitemap-Reconnaissance.png`
- `WK4-Mediroza-M1-15-About-Page-Reconnaissance.png`
- `WK4-Mediroza-M1-16-Doctors-Page-Reconnaissance.png`
- `WK4-Mediroza-M1-17-Contact-Page-Reconnaissance.png`



### Patient Portal and Homepage Screenshots
- WK4-Mediroza-M1-10-Homepage-Landing-Page.png
- WK4-Mediroza-M1-11-Patient-Portal-Login.png
- WK4-Mediroza-M1-12-Empty-Login-Validation.png


### Patient Portal Login Form Source Inspection
- The login form uses the HTTP POST method and submits to `login.php`.
- The username field uses `name="username"` and the password field uses `name="password"`.
- Both fields have `autocomplete="off"`.
- No HTML `required` attribute was found during source inspection.
- No `fetch(` or `XMLHttpRequest` references were found in the page source.
- The observations indicate a conventional HTML form submission; no authentication vulnerability was established from this inspection.


#### Login Error Response Observation
- Submitting the login form with both fields empty displayed the message `Username not found`.
- The same response was observed during the earlier empty-form validation check.
- This response is documented as an authentication behaviour observation only. Username enumeration has not been confirmed because responses for valid and invalid usernames have not been compared.


#### Hidden Input Field Inspection
- The Patient Portal login page source was searched for HTML inputs using `type="hidden"`.
- No matching hidden input field was found.
- This is a source-level observation and does not establish whether the server uses other session or authentication mechanisms.


### WAF Detection – WAFW00F

WAFW00F v2.4.2 was used to fingerprint the web application firewall protecting the Mediroza website.

**Command executed:**
`wafw00f https://medirozahospital.com`

**Result:**
- Detected fingerprint: LiteSpeed Technologies WAF.
- Number of HTTP requests: 2.
- The result indicates that WAFW00F identified a LiteSpeed WAF fingerprint.

**Evidence:** WK4-Mediroza-M1-18-WAFW00F-Detection.png

**Assessment:** This is a WAF fingerprinting result. Further testing would be required to establish the effectiveness of its security rules.


### Confirmed Public Database Backup Exposure – `/old/`

During the authorised assessment, a publicly accessible directory listing exposed a database backup named:

`/old/mediroza_db_backup_2019.sql`

**Verification:**
- The backup was publicly retrievable over HTTPS.
- An HTTP HEAD request returned status `200 OK`.
- The response identified the content type as `text/x-sql`.
- The reported content length was 6,346 bytes.
- Following confirmation from the project instructor, the backup was downloaded for the training exercise.

**Contents identified:**
- `staff` table containing 30 training records.
- `shareholders` table containing 10 training records.
- The staff table includes fields for names, contact details, national identifiers and monthly salaries.
- The shareholders table includes ownership percentages, share quantities and share classes.

**Security impact:**

Public exposure of a database backup containing confidential staff and shareholder information could result in unauthorised disclosure of sensitive records.

**Risk rating:** High

**Evidence:**
- `WK4-Mediroza-M1-19-Old-Directory-Backup-Link.png`
- `WK4-Mediroza-M1-20-Old-Directory-Listing.png`

**Recommendation:**

Remove database backups from publicly accessible web directories. Store backups in access-controlled locations, restrict web-server access to sensitive files, and review backup-retention and access-control procedures.

**Assessment note:** The downloaded file was confirmed as a training dataset for this exercise. Individual record details are intentionally excluded from this report.
During inspection of the publicly accessible `/old/` directory, the directory-index page source contained a link referencing:

`/old/mediroza_db_backup_2019.sql`

**Observation:**
- The directory page was publicly accessible.
- Its HTML source contained a reference to a file named `mediroza_db_backup_2019.sql`.
- The filename suggests a potentially sensitive database backup.
- The file was not opened, accessed, or downloaded.

**Security significance:**
If the referenced backup is publicly retrievable and contains production data, it could expose sensitive information. Its accessibility and contents have not been verified.

**Preliminary risk:** Potentially High – pending verification by the authorised project coordinator.

**Evidence:** WK4-Mediroza-M1-19-Old-Directory-Backup-Link.png

**Recommendation:** Restrict public access to backup files, remove unnecessary backups from web-accessible directories, and verify their storage permissions and contents through an authorised process.

**Additional evidence:** WK4-Mediroza-M1-20-Old-Directory-Listing.png

---

### Patient Directory Listing and Access-Control Observation

During further reconnaissance, the publicly accessible `/patient/` directory was inspected.

**Observation 1 – Patient directory listing**

The server returned a directory-index page displaying the following entries:

- `reports/`
- `download.php`
- `login.php`
- `logout.php`
- `portal.php`
- `error_log`

The listing exposes application filenames and directory structure.

**Observation 2 – Patient reports directory**

A HEAD request to `/patient/reports/` returned:

- HTTP status: `403 Forbidden`
- Web server: LiteSpeed

Direct access to this directory was denied. Its contents were not retrieved.

**Security assessment:**

Public directory indexing exposes internal application structure and may assist further reconnaissance. The 403 response indicates that direct access to the reports directory is restricted.

**Preliminary risk:** Medium – directory information disclosure, pending broader assessment.

**Recommendations:**
1. Disable directory indexing on application directories.
2. Restrict access to server log files.
3. Ensure patient reports are protected by appropriate authentication and authorisation.
4. Review download handlers for proper access controls.

**Supporting evidence:**
- `WK4-Mediroza-M1-21-Patient-Directory-Listing.png`
- `WK4-Mediroza-M1-22-Patient-Reports-Access-Forbidden.png`


