## **Description:** 
Incorrect access control in the UART/Serial interface on the LB-LINK BL-W1210M v2.0 router allows attackers to access the root terminal without authentication

## **Impact:**
The LB-LINK BL-W1210M router has a critical security flaw that could be exploited with direct access, potentially leading to data breaches. Immediate remediation is advised. 

### **Mitigation:**
> * Regularly update firmware to patch security flaws.
> * Restrict router access to authorized personnel only.

### **POC:**
Our test device provided the following log output during boot after hitting the Enter key:  

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router/assets/173128884/ac3613ab-5ab3-4ede-9f1c-f0353a116433)
`Figure: Incorrect Access Control`
