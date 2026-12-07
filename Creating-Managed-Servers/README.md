<div align="center">

# 🖧 Configuring Managed Servers in JBoss EAP Domain Mode

![JBoss EAP](https://img.shields.io/badge/JBoss%20EAP-Domain%20Mode-CC0000?style=for-the-badge&logo=redhat&logoColor=white)
![Managed Servers](https://img.shields.io/badge/Managed%20Servers-Host%20Controller-2ea44f?style=for-the-badge)
![Linux](https://img.shields.io/badge/Linux-Administration-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Al Nafi](https://img.shields.io/badge/Al%20Nafi-Cloud%20Lab-0A66C2?style=for-the-badge)

**Create, group, and start managed servers using host controllers and the JBoss CLI**

</div>

---

## 📑 Table of Contents

- [📖 Overview](#-overview)
- [🏆 Key Accomplishments](#-key-accomplishments)
- [🔑 Key Concepts](#-key-concepts)
- [💡 Why This Matters](#-why-this-matters)
- [🌍 Real-World Applications](#-real-world-applications)
- [🚀 Next Steps](#-next-steps)
- [🏁 Conclusion](#-conclusion)

---

## 📖 Overview

In this lab, you worked with **managed servers** in JBoss EAP domain mode. You configured server instances within host controllers, customized them with specific properties such as JVM settings and port offsets, added them to server groups, and started them using the `jboss-cli.sh` command-line interface.

---

## 🏆 Key Accomplishments

In this lab, you have successfully:

- ✅ Configured server instances within host controllers, learning how to create and customize managed server configurations with specific properties like JVM settings and port offsets
- ✅ Added servers to server groups and verified their configuration, understanding how server groups provide centralized management and configuration inheritance
- ✅ Started managed servers using the `jboss-cli.sh` command-line interface, mastering both individual server management and group-level operations
- ✅ Gained practical experience with JBoss EAP domain mode architecture, which is essential for enterprise-level application server management

---

## 🔑 Key Concepts

| Concept | Description |
|---------|-------------|
| **Managed Server** | A server instance configured within a host controller and controlled by the domain |
| **Host Controller** | Manages the server instances configured on a specific host |
| **Server Group** | Logical grouping of servers providing centralized management and configuration inheritance |
| **JVM Settings** | Per-server Java Virtual Machine configuration customized for a managed server |
| **Port Offset** | Property that shifts a managed server's ports so multiple servers can run on one host |
| **`jboss-cli.sh`** | Command-line interface used to start and manage servers individually or at the group level |
| **Domain Controller** | Central management point of the domain architecture |
| **Domain Mode** | JBoss EAP operating mode for managing multiple server instances centrally |

---

## 💡 Why This Matters

This knowledge is crucial for **Red Hat JBoss Application Administration** as it forms the foundation for managing multiple server instances in production environments. Understanding managed servers and server groups enables you to efficiently deploy, configure, and maintain large-scale JBoss EAP installations.

---

## 🌍 Real-World Applications

The skills you've developed in this lab directly apply to real-world scenarios where you need to manage multiple application server instances across different environments, ensuring consistent configuration and simplified administration through the domain controller architecture.

| Application | Description |
|-------------|-------------|
| 🏭 **Production environments** | Manage multiple server instances at scale |
| 🌐 **Multi-environment management** | Keep configuration consistent across different environments |
| 🎛️ **Simplified administration** | Administer servers centrally through the domain controller |

---

## 🚀 Next Steps

In upcoming labs, you'll learn about:

- 📦 Deploying applications to these managed servers
- ⚙️ Implementing advanced configuration management techniques across server groups

---

## 🏁 Conclusion

You can now create and customize managed servers, assign them to server groups, and start them with `jboss-cli.sh`, building the foundation for managing JBoss EAP at enterprise scale.

---

<div align="center">

![Al Nafi](https://img.shields.io/badge/Powered%20by-Al%20Nafi-0A66C2?style=for-the-badge)

</div>
