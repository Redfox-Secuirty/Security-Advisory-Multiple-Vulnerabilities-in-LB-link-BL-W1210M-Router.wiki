## **Description:**
An issue in the LB-LINK BL-W1210M v2.0 router allows attackers to bypass password complexity requirements and set single digit passwords for authentication. This vulnerability can allow attackers to access the router via a brute-force attack. 

## **Impact:**
The LB-LINK BL-W1210M router’s security vulnerability due to weak password protocols could lead to unauthorized access and data compromise.

### **Mitigation:**
> * Enforce complex password requirements and regular password updates.
> * Integrate multi-factor authentication to add an extra level of protection.

### **POC:**
The LB-link BL-W1210M router’s weak authentication, allowing Base64 credential cracking, poses a serious security risk.

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router/assets/173128884/d4129d79-9fce-46a7-982e-282b05baf62b)
`Figure: Password Policy Bypass`

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-LB-link-BL-W1210M-Router/assets/173128884/d352711a-2181-4bb4-a38a-98c65d282e1c)
`Figure: Inconsistent Password Policy`
