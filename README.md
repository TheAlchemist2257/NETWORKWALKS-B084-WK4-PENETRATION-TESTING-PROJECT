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




# 3. Tools Used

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

# 4. Activities Performed

## 4.1 Footprinting & Reconnaissance

I conducted a reconnaissance assessment of the **networkwalks.com** domain using six Kali Linux tools: **whois, whatWeb, nslookup, curl, Wafw00f, and dnsrecon**. Each tool served a specific purpose in gathering and analyzing different categories of publicly available information about the target, providing insights into its domain registration details, web technologies, DNS records, HTTP responses, web application firewall (WAF) presence, and overall DNS infrastructure.

I began by using **whois** to retrieve publicly available domain registration details and identify the domain's associated name servers. The results provided useful insights into the domain's registration information and aspects of its hosting infrastructure.

Next, I used **whatweb** to identify the technologies and software components powering the website. The scan revealed the use of **WordPress 7.1.4** and **WP Download Manager 3.3.76**, alongside other technical details publicly exposed by the website.

I used **nslookup** to perform a DNS lookup and resolve the domain name to its corresponding IP address. The query returned **192.232.216.135** as the resolved IP address.

I used **Curl** with the `-I` option to retrieve and examine the website's HTTP response headers. This provided additional insights into the web server's responses and revealed the availability of the WordPress REST API endpoint, `/wp-json/`.

I used **Nslookup** to query the Domain Name System (DNS) and determine the IP address associated with the target domain. The lookup successfully resolved `networkwalks.com` to **192.232.216.135**.

Finally, I used **DNSRecon** to perform DNS enumeration and gather additional information about the domain's DNS infrastructure. The results revealed details about its name servers, mail servers, SPF/TXT records, service records, and associated DNS software information.

## 4.2 Network Scanning with Zenmap

For the second activity, I used **Zenmap** to conduct network discovery and scanning within my local network. The exercise involved identifying my local IP address and subnet, discovering active hosts, determining their corresponding IP and MAC addresses, and generating a network topology to visualize the discovered devices.

I began by executing the Windows `ipconfig` command to determine my local IP address and LAN subnet. I then entered the identified subnet into **Zenmap** and selected the **Ping Scan** option to discover and identify active hosts within the local network.

The results identified three live hosts:

- `10.236.222.56`
- `10.236.222.239`
- `10.236.222.241`
  
The  results also included three MAC addresses.

After completing the scan, I opened the **Topology** section in Zenmap, enabled the legend and saved the network topology in PDF format as required by the practical task.


# 5. Risk Analysis / Impact

Based on the information collected during the footprinting and network scanning activities, I identified the following potential risks.

| **\#** | **Risk / Finding**                           | **Evidence / Observation**                                  | **Potential Impact**                                                                                            | **Risk Level** |
|--------|----------------------------------------------|-------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|----------------|
| 1      | Web technology information exposed           | WhatWeb identified WordPress and WP Download Manager        | Attackers may use exposed technology/version information to identify software requiring further security review | **● Medium**   |
| 2      | Server IP address identifiable               | Nslookup resolved the domain to `192.232.216.135`           | Provides information about the network location of the web service                                              | **● Low**      |
| 3      | HTTP technical information exposed           | Curl returned HTTP response headers and exposed `/wp-json/` | May assist technology fingerprinting and further enumeration                                                    | **● Low**      |
| 4      | WAF technology identifiable                  | Wafw00f identified ModSecurity (SpiderLabs)                 | Reveals information about the web application’s security architecture                                           | **● Low**      |
| 5      | DNS infrastructure information exposed       | DNSRecon identified DNS, mail and service-related records   | DNS information can help build a broader infrastructure profile                                                 | **● Medium**   |
| 6      | Multiple live hosts visible on local network | Zenmap identified four live hosts in the example network    | Unknown or unauthorized devices may potentially be present on a network                                         | **● Medium**   |

**Risk level key:** ● Critical ● Medium ● Low

The risks above are observations from the footprinting and scanning exercises, not confirmed vulnerabilities.

The practical exercises focused primarily on reconnaissance, information gathering, and network host discovery. No exploitation activities or vulnerability testing were conducted during these two modules.

It is important to note that the disclosure of software versions, IP addresses, or DNS records does not inherently indicate the existence of a security vulnerability. Additional authorized security assessments and validation would be necessary to determine whether any actual vulnerabilities are present.

# 6. Recommendations

Based on the observations from these activities, I recommend the following security improvements:

1.  **Review publicly exposed technology information**  
    Organizations should conduct regular assessments of publicly exposed information relating to their web technologies, content management systems (CMS), and installed plugins.

2.  **Keep software updated**  
    CMS platforms, plugins and other web technologies should be regularly updated and reviewed against current security advisories.

3.  **Review HTTP headers**  
    HTTP response headers should be periodically assessed to identify and minimize the disclosure of unnecessary technical information about the web server and application.

4.  **Review DNS records regularly**  
    DNS records should undergo periodic reviews to ensure that only essential information and authorized services are accessible to the public.

5.  **Properly configure and monitor the WAF**  
    Ensure that the Web Application Firewall (WAF), identified as ModSecurity, remains enabled and properly configured to help detect and mitigate common web-based attacks.

6.  **Perform regular internal network discovery**  
    Organizations should conduct regular network scans to identify active devices and maintain visibility into connected assets within their network infrastructure.

7.  **Investigate unknown devices**  
    Any unfamiliar or unexpected devices identified during network scans should be promptly investigated and verified to ensure they are authorized to access the network.

8.  **Maintain network documentation**  
    Network topology diagrams and device inventories should be properly documented and periodically updated to maintain an accurate record of the network infrastructure.

9.  **Perform security testing with authorization**  
    Reconnaissance and network scanning activities must be conducted exclusively on systems and networks for which explicit authorization has been obtained.

# 7. Conclusion

As part of Week 2 of my Cybersecurity and Ethical Hacking internship, I successfully completed hands-on exercises focused on footprinting, reconnaissance, and network scanning.

During the footprinting exercise, I utilized six Kali Linux tools to gather and analyze publicly available information about the target domain. Through this activity, I gained practical experience using WHOIS to retrieve domain registration details, WhatWeb to identify web technologies, Nslookup to resolve domain names to IP addresses, Curl to examine HTTP response headers, Wafw00f to detect Web Application Firewalls (WAFs), and DNSRecon to enumerate DNS records and gather further information about the domain's infrastructure.

During the network scanning exercise, I utilized **Zenmap** to examine my local network configuration and identify active hosts. I also gathered information about the discovered devices, including their corresponding IP and MAC addresses, and generated a network topology to visualize the structure of the local network.

These exercises reinforced my understanding of the importance of information gathering in cybersecurity. They demonstrated that, even without attempting to exploit a system, security professionals can obtain valuable insights into a target environment by systematically analyzing publicly available information, technical details, and network responses.

I also gained a better understanding of the importance of clear and structured technical documentation. An effective cybersecurity report should clearly outline the activities performed, the findings obtained, their security implications, the potential risks identified, and the recommended measures for mitigating those risks.

Finally, I reinforced my understanding that all reconnaissance and network scanning activities must be conducted within an explicitly authorized scope. Both exercises were carried out as part of the assigned educational cybersecurity laboratory activities.

# 8. Evidences Collected

*Screenshots collected as evidence during the activities :*

![whois output](1.png)

![whatweb output](3.png)

![nslookup output](4.png)

![curl output](5.png)

![wafw00f output](6.png)

![dnsrecon output](7.png)

![Zenmap scan and topology](8.png)

![Zenmap scan and topology](9.png)

[Topology Image and Pdf](https://github.com/TheAlchemist2257/NETWORKWALKS-B084-WK2-PM1-PM5-CYBERSECURITY-PENTESTING-REPORT/blob/main/topology.pdf)

#

*Prepared as part of the Networkwalks Cybersecurity and Ethical Hacking Internship — Week 2. This report documents the practical exercises, observations, and findings based on the activities performed and the supporting screenshots and exported network topology provided.*
