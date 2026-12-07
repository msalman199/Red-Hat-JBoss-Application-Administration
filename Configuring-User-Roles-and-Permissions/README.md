<div align="center">

# 🛂 Configuring Security Realms and RBAC in JBoss EAP / WildFly

![JBoss EAP](https://img.shields.io/badge/JBoss%20EAP-WildFly-CC0000?style=for-the-badge&logo=redhat&logoColor=white)
![RBAC](https://img.shields.io/badge/RBAC-Least%20Privilege-2ea44f?style=for-the-badge)
![Security Realms](https://img.shields.io/badge/Security-Realms-0A66C2?style=for-the-badge)
![Linux](https://img.shields.io/badge/Linux-Administration-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Al Nafi](https://img.shields.io/badge/Al%20Nafi-Cloud%20Lab-0A66C2?style=for-the-badge)

**Implement role-based access control with four permission levels for secure application server management**

</div>

---

## 📑 Table of Contents

- [📖 Overview](#-overview)
- [🏆 Key Accomplishments](#-key-accomplishments)
- [🛡️ MITRE ATT&CK Mapping](#️-mitre-attck-mapping)
- [🔑 Key Concepts](#-key-concepts)
- [💡 Why This Matters](#-why-this-matters)
- [🌍 Real-World Applications](#-real-world-applications)
- [🏁 Conclusion](#-conclusion)

---

## 📖 Overview

In this lab, you configured **security realms** and **role-based access control (RBAC)** in JBoss EAP/WildFly by editing the `domain.xml` configuration file. You created multiple user accounts with different role assignments using both the `add-user` script and the management CLI, and validated each role's permissions through the web console and CLI.

---

## 🏆 Key Accomplishments

In this lab, you have successfully:

- ✅ Configured security realms and RBAC in JBoss EAP/WildFly by editing the `domain.xml` configuration file
- ✅ Created multiple user accounts with different role assignments using both the `add-user` script and management CLI
- ✅ Implemented role-based access control with four distinct permission levels: **SuperUser**, **Administrator**, **Operator**, and **Monitor**
- ✅ Tested and validated that each role has appropriate access permissions through both web console and CLI interfaces
- ✅ Applied security best practices for enterprise application server management

---

## 🛡️ MITRE ATT&CK Mapping

| Technique ID | Technique | Relevance to This Lab |
|--------------|-----------|-----------------------|
| **T1078** | Valid Accounts | Role-scoped accounts limit what a compromised management account can do |
| **T1098** | Account Manipulation | Restricting higher-privilege roles reduces unauthorized changes to accounts and permissions |
| **T1548** | Abuse Elevation Control Mechanism | Least-privilege role separation limits privilege escalation within the management interfaces |

---

## 🔑 Key Concepts

| Concept | Description |
|---------|-------------|
| **Security Realm** | Configuration in `domain.xml` governing authentication for management access |
| **RBAC** | Role-based access control assigning permissions through roles |
| **SuperUser** | Highest of the four permission levels |
| **Administrator** | Administrative permission level |
| **Operator** | Operational permission level |
| **Monitor** | Monitoring-level permission level |
| **`add-user` Script** | Utility for creating user accounts with role assignments |
| **Management CLI** | Command-line interface for creating users and validating role access |
| **Principle of Least Privilege** | Users have access only to the functions their job requires |

---

## 💡 Why This Matters

Role-based access control is crucial for enterprise security. It ensures that users only have access to the functions they need for their job responsibilities, following the principle of least privilege. This reduces security risks and helps maintain compliance with organizational policies and regulatory requirements.

---

## 🌍 Real-World Applications

The skills learned in this lab are directly applicable to:

- 🏭 Managing production JBoss EAP/WildFly environments
- 📜 Implementing security policies in enterprise applications
- 🎓 Preparing for Red Hat JBoss Application Administration certification
- 👥 Designing secure multi-user application server environments

---

## 🏁 Conclusion

You now have the knowledge to implement comprehensive user role management in JBoss EAP/WildFly environments, ensuring secure and controlled access to critical application server management functions.

---

<div align="center">

![Al Nafi](https://img.shields.io/badge/Powered%20by-Al%20Nafi-0A66C2?style=for-the-badge)

</div>
