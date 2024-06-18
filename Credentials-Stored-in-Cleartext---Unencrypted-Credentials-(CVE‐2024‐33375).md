## **Description:** 
LB-LINK BL-W1210M v2.0 was discovered to store user credentials in plaintext within the router's firmware.

## **Impact:**
The LB-LINK BL-W1210M router’s vulnerability involves storing credentials in plaintext, which may lead to unauthorized access and data risks. Urgent remediation is recommended.

### **Mitigation:**
> * Ensure encryption of all sensitive data, including credentials.
> * Regularly audit and monitor access logs for unauthorized attempts.

### **POC:**
LB-LINK routers’ storage of USER1 and USER2 credentials in plaintext poses a significant security threat. Immediate measures are required to prevent unauthorized access and ensure data protection.

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router/assets/173128884/29afcafb-65db-42f1-bd69-89b9615aaa52)
`Figure: Credentials stored in Cleartext`

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router/assets/173128884/a7ea089c-dd00-4b30-991f-73ca39041b62)
`Figure: Unencrypted Credentials`
