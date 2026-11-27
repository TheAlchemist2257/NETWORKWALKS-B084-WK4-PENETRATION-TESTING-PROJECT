# NETWORKWALKS-B084-WK4-PENETRATION-TESTING-REPORT
### Footprinting, Scanning, Gaining Access, Maintaining Access, Data Extraction, and Password Cracking phases

**W4-PM-FINAL  |  CYBERSECURITY  |  NETWORKWALKS**

| Report Information | Detail |
|---|---|
| **Pentester Name (Cybersecurity Professional)** | **Oguntade Samuel** |
| **Program/Batch** | B084-Networkwalks |
| **Date** | 27 November 2026 |
| **Modules completed** | W2-PM4 (Penetration testing)|
| **Client** | Mediroza General Hospital |
| **Permission secured from client?** | Yes |
| **Assessment target** | medirozahospital.com |
| **Target URL** |	https://medirozahospital.com |
| **Assessment type** |	Black-box penetration test |
| **Duration** |	5 days |
| **Conducted by** |	Networkwalks |
| **Platform** |	Kali Linux |
| **Report status** |	Assessment report |
| **Classification** |	Confidential |

# 1. Liability Disclaimer

## Ethical Use and Legal Disclaimer

All activities documented here have been performed exclusively on systems and devices that I personally own or for which I have obtained explicit written authorization to conduct testing.
The materials presented are intended strictly for educational, research, and cybersecurity training purposes. They must not be used for any unlawful activity or unauthorized access to computer systems, networks, or devices.
The instructor, authors, and Networkwalks accept no responsibility or liability for any misuse of the knowledge, techniques, or information provided in these materials. Every individual is solely responsible for their actions and how they apply the knowledge acquired.

Please be aware that unauthorized access to computer systems is a criminal offence in many jurisdictions, regardless of whether damage, data loss, or disruption occurs. Violations may result in criminal prosecution, substantial fines, loss of employment, and a permanent criminal record.

**Always act ethically, obtain proper authorization, and comply with applicable laws and regulations when conducting cybersecurity activities.**


---

# 2. Executive Summary

## 2.1 Overview

An authorised external black-box penetration test against Mediroza General Hospital's web infrastructure, targeting https://medirozahospital.com.

The primary objective was to identify security weaknesses that could allow an external attacker to gain unauthorised access to restricted information and evaluate the effectiveness of the security controls protecting the hospital's web application.

The assessment was conducted over five days and involved reconnaissance, web technology fingerprinting, DNS enumeration, HTTP header analysis, directory enumeration, authentication testing, SQL injection testing, and document security analysis.

During the assessment, SQL injection was used to gain access to patient records, demonstrating a weakness in the application's handling of database queries and the protection of sensitive information. Directory enumeration using DIRB was also performed to identify exposed directories and potential locations containing additional information.

The assessment further included examination of retrieved PDF documents and password-recovery exercises using Networkwalks security tools.

The findings indicate that weaknesses in application security and access control could expose confidential healthcare and organisational information to unauthorised parties.


# 2.2 Key Assessment Outcomes
The following activities were undertaken:

- Reconnaissance and identification of the target's publicly exposed infrastructure.
- Identification of technologies and services associated with the target domain.
- Enumeration of DNS records and domain registration information.
- Identification of accessible directories and potential information exposure using DIRB.
- SQL injection testing resulting in access to patient records.
- Examination of retrieved PDF documents and their encryption.
- Investigation of potential exposure of employee salary and shareholder information.
  
**Overall assessment:** The reported successful SQL injection and access to patient records represent a serious confidentiality risk requiring immediate investigation and remediation.

## 2.3 Business Impact

The identified weaknesses could have significant consequences for the hospital, including:

- Exposure of confidential patient medical information.
- Violation of patient privacy and data protection obligations.
- Unauthorised access to internal organisational documents.
- Exposure of employee financial information.
- Potential disclosure of shareholder information.
- Reputational damage and loss of patient confidence.
- Financial and regulatory consequences.


---

# 3. Introduction

## 3.1 Background

This report documents a comprehensive black-box penetration testing and vulnerability assessment of Mediroza General Hospital's web infrastructure, with the primary objective of identifying security weaknesses that could potentially expose sensitive organisational and patient information to unauthorised access.

The assessment focused on the publicly accessible web application hosted at https://medirozahospital.com. The engagement was conducted under written authorisation provided by the client and was designed to simulate the activities of an external attacker with no prior knowledge of the organisation's internal systems, application architecture, or security controls.

The assessment involved reconnaissance, identification of exposed entry points, examination of authentication mechanisms, analysis of application input handling, and controlled exploitation of identified vulnerabilities to demonstrate their potential security impact.

Particular attention was given to the confidentiality of sensitive healthcare information and organisational data, including patient laboratory reports, employee salary records, and shareholder information.

## 3.2 Assessment Objectives

The assessment had the following objectives:

- Identify publicly accessible information and potential attack surfaces.
- Discover exposed directories, files, and application entry points.
- Evaluate authentication and access control mechanisms.
- Identify SQL injection vulnerabilities and determine their potential impact.
- Investigate whether confidential patient reports could be accessed without appropriate authorisation.
- Examine the encryption and password protection of retrieved PDF documents.
- Investigate potential exposure of employee salary and shareholder information.
- Document findings and provide appropriate remediation recommendations.


---

# 4. SCOPE AND RULES OF ENGAGEMENT

## 4.1 Scope

The engagement was restricted to the following authorised target:

| **Item** | **Description** |
|---|---|
| **Client** | Mediroza General Hospital |
| **Domain** | medirozahospital.com |
| **URL** | https://medirozahospital.com |
| **Testing type** | External black-box |
| **Duration** | Five days |
| **Authorisation** | Written permission granted |


---

# 5. METHODOLOGY

## 5.1 Testing Approach

The assessment followed a structured penetration testing methodology consisting of four major milestones.

**Milestone 1: Initial Access**

The initial stage focused on identifying the target's attack surface and investigating potential weaknesses in the web application.

Activities included:

- Domain reconnaissance.
- Web technology fingerprinting.
- DNS enumeration.
- HTTP response analysis.
- Web application firewall detection.
- Directory enumeration.
- SQL injection testing.

The objective was to identify weaknesses that could allow access to restricted patient information.

**Milestone 2: Data Extraction and Document Security**

This stage focused on examining the retrieved PDF laboratory reports.

Activities included:

- Inspecting PDF document properties.
- Identifying encryption and password protection.
- Using Networkwalks Hash Calculator where applicable.
- Conducting authorised password-recovery exercises using Networkwalks Password Cracker.

The objective was to assess whether the document protection mechanisms adequately protected confidential information.

**Milestone 3: Sensitive Information Exposure**

This stage focused on analysing information obtained during the assessment to identify additional security exposures.

The investigation targeted:

- Hospital employee salary information.
- Hospital shareholder details.
- Sensitive information embedded in retrieved documents and their metadata.
- Potentially exposed directories and files.

**Milestone 4: Reporting**

The final stage involved documenting the assessment, analysing the security implications of validated findings, classifying risks, and providing remediation recommendations.


---

# 6. Tools Used

The table below lists each tool used in this report and its purpose.

| Tool | Purpose |
|---|---|
| Kali Linux           | Operating systems used for reconnaissance activities             |
| WHOIS                | Find domain registration details (owner, dates, name servers).   |
| whatweb              | Fingerprint web technologies (server, CMS, plugins, IP).         |
| nslookup             | Resolve the domain name to its IP address using DNS.             |
| curl -I              | Read the HTTP response headers of the website.                   |
| wafw00f              | Detect whether a Web Application Firewall protects the site.     |
| dnsrecon             | Enumerate all DNS records (NS, MX, SPF, TXT, SRV).               |
| dirb                 | Scan hidden files and directories on web servers through dictionary-based brute-forcing |
| Networkwalks Hash Calculator      | Hash generation and calculation           |
| Networkwalks Password Cracker     | Password recovery and cracking exercises  |
| SQL Injection testing     | Evaluating database input handling and identifying weaknesses that could permit unauthorised data access.SQL Injection testing  |


---

# 7. TECHNICAL ASSESSMENT AND FINDINGS

## 7.1 Reconnaissance and Information Gathering

**Objective:** Identify publicly accessible information associated with the target domain.

I conducted a reconnaissance assessment using **whois, whatWeb, nslookup, curl, Wafw00f, and dnsrecon**. The purpose was to understand the target's publicly visible infrastructure, identify technologies in use, and determine potential entry points for further testing.

I began by using **whois** to retrieve publicly available domain registration details and identify the domain's associated name servers. The results provided useful insights into the domain's registration information and aspects of its hosting infrastructure.

![whois output](1.png)

Next, I used **whatweb** was used to fingerprint the target website and identify technologies exposed through its web interface. The information gathered was intended to help identify the application's technology stack and potential areas requiring further security assessment.

![whois output](2.png)

I used **nslookup** and **DNSRecon** to perform a DNS lookup, examine the target's DNS configuration, and resolve the domain name to its corresponding IP address. The query returned **199.188.201.16** as the resolved IP address.

![whois output](3.png)

![whois output](4.png)

I used **Curl** with the `-I` option to retrieve and examine the website's HTTP response headers. This provided additional insights into the web server's responses and revealed Server information, redirect behaviour, Security-related HTTP headers, and other potentially sensitive response information.

![whois output](5.png)

Finally, I used Wafw00f was used to determine whether the target application was protected by a detectable Web Application Firewall. The purpose was to understand the security controls exposed by the application during external testing. A WAF detection result alone does not establish whether the application is secure or vulnerable.

![whois output](6.png)


The reconnaissance phase provided an initial understanding of the target's publicly exposed web infrastructure and established the foundation for subsequent application security testing.

---

# 8. VULNERABILITY ASSESSMENT

For the second activity, I used **Zenmap** to conduct network discovery and scanning within my local network. The exercise involved identifying my local IP address and subnet, discovering active hosts, determining their corresponding IP and MAC addresses, and generating a network topology to visualize the discovered devices.


## 8.1 Finding 01: SQL Injection Vulnerability

<Severity: CRITICAL>

**Vulnerability category:** Injection
**Affected component:** Web application input/database interaction
**Testing method:** SQL injection testing
**Status:** Successfully exploited.

During the assessment, I SQL conducted  injection testing against the target web application. The testing identified a weakness in the application's handling of database input, which allowed access to patient records.

This demonstrated that the application's database interaction did not adequately prevent unauthorised manipulation of database queries.

The successful exploitation of this vulnerability demonstrates a serious risk to the confidentiality of hospital information.

Potential consequences include:

- Unauthorised access to patient records.
- Exposure of confidential laboratory information.
- Potential disclosure of other database records, depending on database permissions.
- Potential modification or deletion of information if the vulnerable functionality permits such operations.
- Violation of patient confidentiality and data protection requirements.

**Security Impact**

The successful exploitation of this vulnerability demonstrates a serious risk to the confidentiality of hospital information.

Potential consequences include:

- Unauthorised access to patient records.
- Exposure of confidential laboratory information.
- Potential disclosure of other database records, depending on database permissions.
- Potential modification or deletion of information if the vulnerable functionality permits such operations.
- Violation of patient confidentiality and data protection requirements.

**Evidence**

![whois output](7.png)

![whois output](8.png)

**Risk Rating**

**Critical**

The vulnerability was assigned a critical rating because the exploitation resulted in access to confidential patient information.

**Recommendations**

- Use parameterised SQL queries and prepared statements.
- Avoid constructing SQL queries through direct string concatenation.
- Implement server-side input validation.
- Apply least-privilege permissions to database accounts.
- Implement secure error handling to prevent database information disclosure.
- Conduct a code review of all database-interacting application components.
- Introduce database activity monitoring and alerting.
- Perform a retest after remediation.
  

## 8.2 Finding 02: Exposed Directories and Information Disclosure

<Severity: HIGH — provisional>

**Vulnerability category:** Security Misconfiguration / Information Disclosure
**Affected component:** Publicly accessible web directories
**Testing tool:** DIRB
**Status:** Directory enumeration performed.

DIRB was used to perform dictionary-based directory enumeration against the target website. The purpose was to discover directories and files that were not immediately visible through the normal website navigation.

The enumeration identified additional directory paths that were investigated for potentially exposed information.

This type of weakness can occur when sensitive files or administrative resources are made accessible without adequate authentication and authorisation controls.


**Evidence**

![whois output](9.png)

![whois output](10.png)

![whois output](11.png)


**Recommendations**

- Remove unnecessary publicly accessible files and directories.
- Disable directory listing where it is not required.
- Implement authentication and authorisation checks.
- Store sensitive files outside the public web root.
- Apply restrictive file and directory permissions.
- Review web server configuration.
- Monitor suspicious requests to sensitive paths.


## 8.3 Finding 03: Exposure of Confidential Patient Laboratory Reports

<Severity: CRITICAL>

**Vulnerability category:** Sensitive Information Exposure
**Affected information:** Patient laboratory reports
**Discovery method:** SQL injection and subsequent document retrieval
**Status:** successful access.

During the initial access phase, the assessment identified weaknesses that allowed access to patient records through SQL injection testing. The project milestone specifically involved locating and retrieving three confidential patient PDF laboratory reports.

The exposure demonstrates the potential failure of application-level access controls and database security mechanisms designed to protect sensitive healthcare information.

**Security Impact**

Unauthorised access to patient laboratory reports creates significant privacy and confidentiality risks.

**Evidence**

![whois output](16.png)

![whois output](13.png)

![whois output](14.png)

![whois output](15.png)

**Recommendations**

- Enforce server-side access controls on all patient documents.
- Implement role-based access control.
- Ensure patient records can only be accessed by authorised personnel.
- Use secure document storage mechanisms.
- Apply encryption at rest and in transit.
- Implement access logging and monitoring.
- Review database permissions and application authentication.
- Investigate whether any real patient data has been accessed by unauthorised parties.

## 8.4 Finding 04: Weak PDF Document Password Protection

<Severity: HIGH — pending validation>

**Vulnerability category:** Cryptographic Weakness / Weak Password Protection
**Affected component:** Retrieved PDF laboratory reports
**Tools:** Networkwalks Hash Calculator and Networkwalks Password Cracker
**Status:** Password-recovery testing conducted.

The second milestone involved examining the encryption and password protection applied to three retrieved PDF laboratory reports. I used  Networkwalks Hash Calculator and Networkwalks Password Cracker as part of the authorised document security exercises.

The objective was to evaluate whether the password protection applied to the documents provided adequate resistance against unauthorised access.

**Security Impact**

Weak document passwords may allow unauthorised individuals to access confidential information.

If password recovery is successful, the confidentiality provided by the document's password protection is significantly reduced.

**Evidence**

![whois output](17.png)

![whois output](18.png)

![whois output](16.png)

**Recommendations**

- Use strong, unique document passwords.
- Avoid predictable passwords and reused credentials.
- Apply modern encryption supported by the document format.
- Restrict document distribution.
- Store sensitive reports in authenticated document management systems.
- Implement additional access controls rather than relying solely on PDF passwords.

## 8.5 Finding 05: Potential Exposure of Employee Salary and Shareholder Information

<Severity: CRITICAL — if unauthorised access is validated>

**Vulnerability category:** Sensitive Organisational Information Disclosure
**Target information:** Employee salary records and shareholder details
**Discovery approach:** Analysis of retrieved documents, metadata, and exposed server information.

The third milestone focused on investigating potential exposure of sensitive organisational information. The assessment instructions identified employee salary information and shareholder details as specific targets of the investigation.

The investigation I carried out involved examining available information and document properties for evidence of additional sensitive data exposure.

**Security Impact**

Unauthorised access to employee salary information could result in Employee privacy violations.

**Evidence**

![whois output](19.png)

![whois output](20.png)

**Recommendations**

- Restrict access to employee and shareholder records.
- Apply role-based access control.
- Encrypt confidential organisational documents.
- Review public web directories for sensitive files.
- Implement data loss prevention controls.
- Monitor access to financial and corporate records.
- Conduct periodic exposure assessments.

---

# 9. MILESTONE RESULTS

| **Milestone** | **Assessment activity** | **Result** |
|---|---| --- |
| **M1: Initial Access** | Reconnaissance, directory enumeration and SQL injection testing | SQL injection reportedly provided access to patient records. |
| **M2: Data Extraction** | PDF encryption analysis and password recovery | Recovery testing conducted; individual file results require evidence. |
| **M3: Sensitive Data Exposure** | Investigation of salaries and shareholder information | Investigation objective established; exposure must be supported by evidence. |
| **M4: Reporting** | Documentation and remediation recommendations | Documented in this report. |


---

# 10. RISK ASSESSMENT

## 10.1 Severity Classification

Based on the information collected during the  assessment I used the following qualitative severity classifications.

| **Severity** | **Description** |
|---|---|
| **Critical** | Vulnerabilities that could result in severe compromise of sensitive information or critical systems. |
| **High** | Vulnerabilities that could result in significant unauthorised access or information disclosure. |
| **Medium** | Vulnerabilities that could provide limited access or require additional conditions for exploitation. |
| **Low** | Vulnerabilities with limited security impact. |
| **Informational** | Observations that provide useful security information but are not necessarily vulnerabilities. |


## 10.2 Summary of Findings

| **Finding** | **Severity** | **Validation status** |
|---|---|--- |
| **SQL Injection** | Critical | Successfully exploited|
| **Directory Exposure** | High, provisional | Enumeration performed succesfully|
| **Patient Report Exposure** | Critical | Successful access |
| **Weak PDF Password Protection** | High, provisional | Recovery successful |
| **Salary and Shareholder Exposure** | Critical, conditional | Successful unauthorised access |

---

# 11. REMEDIATION PLAN

The following remediation activities are recommended, prioritised by risk.

## 11.1 Immediate Actions

- Investigate and remediate the SQL injection vulnerability.
- Review database access permissions.
- Restrict access to patient records and laboratory reports.
- Review publicly accessible directories for sensitive documents.
- Investigate potential exposure of employee and shareholder records.
- Review server and application logs for suspicious access.

## 11.2 Short-Term Actions

- Conduct a secure code review of database interactions.
- Implement parameterised queries throughout the application.
- Strengthen authentication and authorisation mechanisms.
- Review PDF encryption and password policies.
- Configure secure HTTP response headers.
- Implement centralised logging and monitoring.

## 11.3 Long-Term Actions

- Establish a vulnerability management programme.
- Conduct periodic penetration tests.
- Implement secure software development practices.
- Provide application security training to developers.
- Establish data classification and handling policies.
- Implement regular security configuration reviews.
- Develop an incident response procedure for suspected data exposure.

---

# 12. Conclusion

As part of Week 2 of my Cybersecurity and Ethical Hacking internship, I successfully conducted a  penetration testing assessment of Mediroza General Hospital to evaluate the security of its publicly accessible web application and identify weaknesses that could expose confidential information.

The assessment involved reconnaissance, fingerprinting, DNS enumeration, HTTP header analysis, directory enumeration, SQL injection testing, and document security analysis.

The most significant reported finding was the successful exploitation of an SQL injection weakness, which resulted in access to patient records. This demonstrates a serious deficiency in the application's protection of sensitive healthcare information.

Directory enumeration also provided additional paths for investigation, while the document security assessment examined the effectiveness of PDF password protection.

The assessment highlights the importance of implementing secure database queries, appropriate access controls, secure document storage, and continuous security monitoring.

Mediroza General Hospital should prioritise remediation of the reported SQL injection vulnerability and investigate all potential exposure of confidential patient and organisational information.








#

*Prepared as part of the Networkwalks Cybersecurity and Ethical Hacking Internship — Week 4. This report documents the practical exercises, observations, and findings based on the activities performed and the supporting screenshots and exported network topology provided.*
