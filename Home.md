# Intro:

A brief summary of the OWASP Top 10:

# OWASP Top 10:
The OWASP Top 10 is a standard awareness document for developers and web application security. It represents a broad consensus about the most critical security risks to web applications [Read More](https://owasp.org/www-project-top-ten/).

## Top 10 Web App Security Risks:

- [A01:2021-Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) moves up from the fifth position; 94% of applications were tested for some form of broken access control. The 34 Common Weakness Enumerations (CWEs) mapped to Broken Access Control had more occurrences in applications than any other category.
- [A02:2021-Cryptographic Failures](https://owasp.org/Top10/A02_2021-Cryptographic_Failures/) shifts up one position to #2, previously known as Sensitive Data Exposure, which was broad symptom rather than a root cause. The renewed focus here is on failures related to cryptography which often leads to sensitive data exposure or system compromise.
- [A03:2021-Injection](https://owasp.org/Top10/A03_2021-Injection/) slides down to the third position. 94% of the applications were tested for some form of injection, and the 33 CWEs mapped into this category have the second most occurrences in applications. Cross-site Scripting is now part of this category in this edition.
- [A04:2021-Insecure Design](https://owasp.org/Top10/A04_2021-Insecure_Design/) is a new category for 2021, with a focus on risks related to design flaws. If we genuinely want to “move left” as an industry, it calls for more use of threat modeling, secure design patterns and principles, and reference architectures.
- [A05:2021-Security Misconfiguration](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/) moves up from #6 in the previous edition; 90% of applications were tested for some form of misconfiguration. With more shifts into highly configurable software, it’s not surprising to see this category move up. The former category for XML External Entities (XXE) is now part of this category.
- [A06:2021-Vulnerable and Outdated Components](https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/) was previously titled Using Components with Known Vulnerabilities and is #2 in the Top 10 community survey, but also had enough data to make the Top 10 via data analysis. This category moves up from #9 in 2017 and is a known issue that we struggle to test and assess risk. It is the only category not to have any Common Vulnerability and Exposures (CVEs) mapped to the included CWEs, so a default exploit and impact weights of 5.0 are factored into their scores.
- [A07:2021-Identification and Authentication Failures](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/) was previously Broken Authentication and is sliding down from the second position, and now includes CWEs that are more related to identification failures. This category is still an integral part of the Top 10, but the increased availability of standardized frameworks seems to be helping.
- [A08:2021-Software and Data Integrity Failures](https://owasp.org/Top10/A08_2021-Software_and_Data_Integrity_Failures/) is a new category for 2021, focusing on making assumptions related to software updates, critical data, and CI/CD pipelines without verifying integrity. One of the highest weighted impacts from Common Vulnerability and Exposures/Common Vulnerability Scoring System (CVE/CVSS) data mapped to the 10 CWEs in this category. Insecure Deserialization from 2017 is now a part of this larger category.
- [A09:2021-Security Logging and Monitoring Failures](https://owasp.org/Top10/A09_2021-Security_Logging_and_Monitoring_Failures/) was previously Insufficient Logging & Monitoring and is added from the industry survey (#3), moving up from #10 previously. This category is expanded to include more types of failures, is challenging to test for, and isn’t well represented in the CVE/CVSS data. However, failures in this category can directly impact visibility, incident alerting, and forensics.
- [A10:2021-Server-Side Request Forgery](https://owasp.org/Top10/A10_2021-Server-Side_Request_Forgery_%28SSRF%29/) is added from the Top 10 community survey (#1). The data shows a relatively low incidence rate with above average testing coverage, along with above-average ratings for Exploit and Impact potential. This category represents the scenario where the security community members are telling us this is important, even though it’s not illustrated in the data at this time.

# Course Sections:
## Injection:

- [SQL Injection](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-1-Injection(A1)-OWASP-Top-10)
- [Command Injection](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-2-Injection(A1)-Command-Injection)
- [XML & XPath Injection](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-3-Injection(A1)-XML-and-XPath-Injection)
- [PHP Code Injection](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-4-Injection(A1)-PHP-code-Injection)
- [Object Injection](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-5-Injection(A1)-PHP-Object-Injection)
- [SSI Injection](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-6-Injection(A1)-SSI-Injection)
- [LDAP Injection](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-7-Injection(A1)-LDAP-Injection)
- [HTML Injection](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-8-Injection(A1)-HTML-Injection)

## Broken Authentication:
- [Authentication And Session Management](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-9-Broken-Authentication-And-Session-Management(A2)-OWASP-Top10)

## XSS
- [Cross-site Scripting](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-10-And-11-Cross-Site-Scripting(XSS)(A3)-OWASP-Top-10)

## Direct Object Reference:
- [Insecure DOR](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-12-Insecure-Direct-Object-Reference(A4)-OWASP-Top10)

## Security Config:
- [Security Miss Config](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-13-Security-Misconfiguration(A5)-OWASP-Top-10)

## Data Exposure:
- [Sensitive Data Exposure](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-14-Sensitive-Data-Exposure(A6)-OWASP-Top-10)

## Function Level Access:
- [Missing Access](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-15-Missing-Function-Level-Access-Control(A7)-OWASP-Top-10)

## CSRF:
- [Cross-site Request Forgery](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-16-Cross-Site-Request-Forgery(A8)-OWASP-Top-10)

## Vulnerable Components:
- [Components](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-17-Commands-With-Known-Vulnerabilities(A9)-OWASP-top-10)

## Redirects & Forwards:
- [Redirects & Forwards](https://github.com/theoriginalvisagie/certified-secure-coder-php/wiki/Section-18-Unvalidated-Redirects-And-Forwards(A10)-OWASP-Top-10;)

# NB:

The categories has since been updated on the [OWASP](https://owasp.org/www-project-top-ten/) website. Please refer to it for the latest updates.

![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/8b6529eb-7288-41e4-a165-6eca16a9f019)
