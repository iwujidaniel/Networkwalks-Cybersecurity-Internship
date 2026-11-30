# M3 – Database Analysis Report

**Project:** Mediroza General Hospital Security Assessment  
**Programme:** Networkwalks Cybersecurity Internship  
**Batch:** B084A  
**Analyst:** Iwuji Daniel M.  
**Assessment Date:** November 2026

## 1. Introduction

This report documents the analysis of a database backup discovered during the Week 4 security assessment of Mediroza General Hospital.

The purpose was to examine the database structure, identify the types of information stored and perform basic staff salary and shareholder ownership analysis.

## 2. Objective

The objectives of this exercise were to:

- Examine the structure of the supplied SQL database backup.
- Identify database tables and their contents.
- Analyse staff salary information.
- Examine shareholder ownership distribution.
- Assess the security implications of publicly accessible database backups.

## 3. Scope

The analysis covered the supplied file:

`mediroza_db_backup_2019.sql`

Database identified in the backup:

`mediroza_hr`

Backup date:

`27 August 2019`

The SQL backup was inspected as a local file and was not imported into the live website database.

## 4. Tools Used

- Kali Linux
- Linux command-line utilities
- Text editor
- SQL backup inspection techniques
- Basic data analysis and calculations

## 5. Methodology

### Step 1: Database Backup Identification

Located and downloaded the SQL backup from the publicly accessible `/old/` directory during the assigned assessment.

### Step 2: Database Structure Inspection

Inspected the SQL file to identify database tables, column definitions and inserted records.

The backup contained two principal tables:

- `staff`
- `shareholders`

### Step 3: Staff Salary Analysis

Examined the staff table and calculated the total monthly payroll, average salary, highest salary and lowest salary.

### Step 4: Shareholder Ownership Analysis

Examined the shareholder table and calculated the total ownership percentage, total shares and ownership distribution.

### Step 5: Security Assessment

Reviewed the implications of exposing database backups containing organisational and financial information through a publicly accessible web directory.

## 6. Findings

### 6.1 Database Structure

The supplied backup contained two tables:

| Table | Description |
|---|---|
| staff | Staff information, including national identification and monthly salary fields |
| shareholders | Shareholder names, ownership percentages, shares held and share classes |

The database contained 30 staff records and 10 shareholder records.

### 6.2 Staff Salary Analysis

The following results were obtained from the staff records:

| Metric | Result |
|---|---:|
| Total staff records | 30 |
| Total monthly payroll | ZAR 2,027,000 |
| Average monthly salary | ZAR 67,566.67 |
| Highest monthly salary | ZAR 160,000 |
| Lowest monthly salary | ZAR 19,000 |

The analysis demonstrated that the backup contained detailed employee compensation information.

### 6.3 Shareholder Ownership Analysis

The shareholder table contained 10 records.

| Metric | Result |
|---|---:|
| Shareholder records | 10 |
| Total ownership | 100% |
| Total shares | 1,000,000 |
| Largest ownership percentage | 18% |
| Smallest ownership percentage | 4% |

The ownership percentages totalled 100%, representing the complete ownership distribution recorded in the supplied backup.

## 7. Security Findings

### Publicly Accessible Database Backup

**Severity: High**

The SQL backup was accessible through the publicly listed `/old/` directory.

The backup exposed organisational information, including staff and shareholder records, salary information and identification-related fields.

**Potential Impact:**

- Exposure of confidential employee information.
- Disclosure of organisational financial information.
- Potential privacy and regulatory consequences.
- Increased risk of identity-related fraud or targeted attacks.

**Recommendations:**

1. Remove database backups from publicly accessible directories.
2. Store backups outside the web root.
3. Restrict backup access using appropriate access controls.
4. Encrypt database backups at rest.
5. Implement secure backup retention and disposal procedures.
6. Review access logs to determine whether unauthorised downloads occurred.
7. Assess whether exposed information requires notification or remediation.

## 8. Limitations

- Analysis was limited to the supplied SQL backup.
- The backup was not imported into the live database.
- The analysis reflects the records contained in the August 2019 backup.
- No claim is made that the backup represents the organisation's current database.
- No live database modification was performed.

## 9. Conclusion

The database analysis identified significant organisational information stored in the publicly accessible SQL backup.

The examination covered 30 staff records and 10 shareholder records, providing insight into employee salary information and shareholder ownership distribution.

The most significant security concern was the exposure of the database backup through a public web directory.

The organisation should remove publicly accessible backups, implement stronger backup security controls and review its data protection practices.

**Networkwalks Cybersecurity Internship – Week 4**  
**Batch B084A**

**End of Report**
