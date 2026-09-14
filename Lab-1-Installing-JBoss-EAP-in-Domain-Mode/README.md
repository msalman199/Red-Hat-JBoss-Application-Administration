<div align="center">

# ☕ Installing and Configuring JBoss EAP in Domain Mode

![JBoss EAP](https://img.shields.io/badge/JBoss%20EAP-EC1C24?style=for-the-badge&logo=redhat&logoColor=white)
![Red Hat](https://img.shields.io/badge/Red%20Hat-EE0000?style=for-the-badge&logo=redhat&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white)

</div>

---

## 📖 Table of Contents

- [📋 Overview](#-overview)
- [🎯 Key Achievements](#-key-achievements)
- [💡 Why This Matters](#-why-this-matters)
- [📚 Key Concepts](#-key-concepts)
- [🏁 Conclusion](#-conclusion)

---

## 📋 Overview

This lab covered installing **JBoss EAP** on Linux and standing up a **managed domain** — the centralized configuration and control model used to administer multiple application server instances.

---

## 🎯 Key Achievements

In this lab, you have successfully:

- 📦 Installed JBoss EAP on a Linux system with proper directory structure and permissions
- 🔐 Configured domain mode with management users and appropriate settings
- ▶️ Started JBoss EAP in domain mode using the `domain.sh` script
- ✅ Verified the installation through multiple methods, including web console, CLI, and process monitoring
- 🧠 Understood key domain mode concepts, including domain controller, host controller, and server groups

---

## 💡 Why This Matters

Domain mode is essential for enterprise environments where you need to manage multiple application server instances centrally. This configuration provides scalability, centralized management, and simplified deployment processes that are crucial for production enterprise applications. Understanding domain mode prepares you for real-world JBoss EAP administration scenarios and is a fundamental skill for the **Red Hat JBoss Application Administration** certification.

---

## 📚 Key Concepts

| Concept | Description |
|---|---|
| **JBoss EAP** | Red Hat's enterprise Java application server, built on the WildFly project |
| **Domain Mode** | A centralized management model where one domain controller administers multiple host controllers and server groups |
| **Domain Controller** | The central management authority for a managed domain, holding the domain-wide configuration |
| **Host Controller** | The process on each physical/virtual host that manages the server instances running on that host and communicates with the domain controller |
| **Server Group** | A named collection of server instances across hosts that share the same configuration and deployments |
| **Management User** | An authenticated account used to administer the server via the web console or CLI |
| **`domain.sh`** | The startup script used to launch JBoss EAP in domain mode |
| **Standalone vs. Domain Mode** | Standalone mode runs a single independent server instance; domain mode centrally manages many instances as one logical unit |

---

## 🏁 Conclusion

The skills learned in this lab form the foundation for advanced JBoss EAP administration tasks, including clustering, load balancing, and enterprise application deployment strategies.

<div align="center">

**Made with ❤️ for Al Nafi Training Labs**

![Al Nafi](https://img.shields.io/badge/Al%20Nafi-Training%20Labs-blue?style=for-the-badge)

</div>
