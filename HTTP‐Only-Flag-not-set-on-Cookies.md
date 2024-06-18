## **Description:** 
The HTTP-Only Flag not being set on the “sysauth” cookie vulnerability in the LB-LINK BL W1210M router exposes users to the risk of session hijacking and unauthorized access to their accounts. The web application does not set the HTTP-only flag on “sysauth” cookie.

The HTTP Only flag is a security measure that instructs web browsers to prevent client-side scripts (e.g., JavaScript) from accessing the cookie via the “document.cookie” property. When this flag is not set, the cookie becomes vulnerable to script injection attacks, allowing malicious scripts to read and exfiltrate sensitive information stored in the cookies.

## **Impact:**
LB-LINK BL-W1210M router vulnerability allows an attacker to use malicious scripts to steal the cookies which do not have HTTP-Only Flag set, compromising the confidentiality and integrity of user accounts. 

### **Mitigation:**
> * Set the HTTP-only flag on the “sysauth” cookie to prevent client-side script access.
> * Regularly review security policies and ensure all cookies have the flag set.
> * Conduct security testing and educate developers about secure coding practices.

### **POC:**
The HTTP-Only flag is not being set on the authentication cookies in the web application after an administrator logs in:

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router/assets/173128884/6be66977-1430-4d4b-bbcf-a62fd09e5ee2)
`Figure : HTTP-Only flag not set on "sysauth" Cookie`

