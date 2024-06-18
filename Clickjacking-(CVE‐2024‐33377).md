## **Description:** 
LB-LINK BL-W1210M v2.0 was discovered to contain a “clickjacking” vulnerability via the Administrator login page. Attackers can cause victim users to perform arbitrary operations via interaction with crafted elements on the web page.

## **Impact:**
The LB-LINK BL-W1210M router’s vulnerability can mislead users via a transparent iframe, leading to unintended server redirection and potential security breaches. 

### **Mitigation:**
> * Apply anti-clickjacking measures, such as X-Frame-Options headers.
> * Educate users on safe browsing practices to prevent deceptive clicks.

### **POC:**
Any unauthenticated user can load the administrator log in page in an i-frame:

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router/assets/173128884/fb6dfde3-7960-4e5c-9fad-8206a3a53d7e)
`Figure: Clickjacking`
