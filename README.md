# Jack-Sessions-CVEs

This repository contains my public security advisories for vulnerabilities I have discovered and responsibly disclosed.  
All CVEs are assigned by MITRE or an authorized CNA and linked to their official records once public.  :)

## CVE-2025-50861 – Lotus Cars Android App Exported Component Access

**Summary:**  
The Lotus Cars Android application (`com.lotus.carsdomestic.intl`) version 1.2.8 contains an exported component, `PushDeepLinkActivity`, that is accessible without authentication or appropriate permission checks.  
This allows malicious apps or an attacker with ADB access to invoke internal app functionality.

**Vulnerability Type:**  
- Incorrect Access Control  
- Improper Export of Android Component  

**Attack Vector:**  
- Local (on-device malicious apps, or via ADB)  

**Impact:**  
- Unauthorized access to internal app activities  
- Potential denial of service or logic abuse  

**Affected Component:**  
- `PushDeepLinkActivity` in `AndroidManifest.xml`  

**Affected Version:**  
- `com.lotus.carsdomestic.intl` 1.2.8  

**References:**  
- [Lotus Cars](http://lotus.com)  
- [MITRE CVE Entry](https://www.cve.org/CVERecord?id=CVE-2025-50861) *(link active once public)*  

**Timeline:**  
- Discovered: Private research on personal device  
- Reported to vendor: [May 2025]  
- CVE Reserved: 2025-50861  

## CVE-2025-50862 – Lotus Cars Android App Insecure Data Backup

**Summary:**  
The Lotus Cars Android application (`com.lotus.carsdomestic.intl`) version 1.2.8 has the `allowBackup=true` setting enabled in its manifest.  
This configuration allows an attacker with ADB access to perform a full application data backup, potentially exposing sensitive user data.

**Vulnerability Type:**  
- Insecure Data Storage  

**Attack Vector:**  
- Local (ADB backup on rooted or debug-enabled devices)  

**Impact:**  
- Unauthorized exfiltration of sensitive data from the app  

**Affected Component:**  
- `AndroidManifest.xml` (`allowBackup=true`)  

**Affected Version:**  
- `com.lotus.carsdomestic.intl` 1.2.8  

**References:**  
- [Lotus Cars](http://lotus.com)  
- [MITRE CVE Entry](https://www.cve.org/CVERecord?id=CVE-2025-50862) *(link active once public)*  

**Timeline:**  
- Discovered: Rooted device analysis, no server interaction  
- Reported to vendor: [May 2025]  
- CVE Reserved: 2025-50862

  ### Author
**Jack Sessions**  
Security Researcher – Mobile Application Security, Digital Forensics, and Counterintelligence 
Contact: jackSessions@protonmail.com or Youtube @JackSessions
