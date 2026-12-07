<div align="center">

# 📝 Scripting Profile and Server Group Configuration in JBoss EAP `domain.xml`

![JBoss EAP](https://img.shields.io/badge/JBoss%20EAP-7.4-CC0000?style=for-the-badge&logo=redhat&logoColor=white)
![Python](https://img.shields.io/badge/Python-ElementTree-3776AB?style=for-the-badge&logo=python&logoColor=white)
![XML](https://img.shields.io/badge/XML-xmllint-FF6600?style=for-the-badge)
![Linux](https://img.shields.io/badge/Linux-Administration-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Al Nafi](https://img.shields.io/badge/Al%20Nafi-Cloud%20Lab-0A66C2?style=for-the-badge)

**Safely automate domain configuration changes with Python scripts, `xmllint`, and the JBoss management CLI**

</div>

---

## 📑 Table of Contents

- [📖 Overview](#-overview)
- [🏆 Key Accomplishments](#-key-accomplishments)
- [🔑 Key Concepts](#-key-concepts)
- [🌍 Real-World Applications](#-real-world-applications)
- [🏁 Conclusion](#-conclusion)

---

## 📖 Overview

In this lab, you examined the structure of **profiles** and **server groups** inside a JBoss EAP 7.4 `domain.xml` file, then used targeted Python scripts built on `xml.etree.ElementTree` to safely add a custom profile, modify its logging configuration, and bind it to a newly created server group. You validated each change with `xmllint` and confirmed the final result using the JBoss EAP management CLI against a running domain controller, then restored the environment to its original state.

---

## 🏆 Key Accomplishments

In this lab, you have successfully:

- ✅ Examined the structure of profiles and server groups inside a JBoss EAP 7.4 `domain.xml` file
- ✅ Used targeted Python scripts built on `xml.etree.ElementTree` to safely add a custom profile, modify its logging configuration, and bind it to a newly created server group
- ✅ Validated each change with `xmllint`
- ✅ Confirmed the final result using the JBoss EAP management CLI against a running domain controller
- ✅ Restored the environment to its original state
- ✅ Practiced a scripted, repeatable approach to domain configuration management
- ✅ Learned to diagnose two of the most common failures in this workflow: namespace mismatches between scripts and configuration files, and orphaned profile references between server groups and profile definitions

---

## 🔑 Key Concepts

| Concept | Description |
|---------|-------------|
| **`domain.xml`** | JBoss EAP domain configuration file containing profiles and server groups |
| **Profile** | Named set of subsystem configurations, including logging, referenced by server groups |
| **Server Group** | Logical grouping of servers bound to a profile |
| **`xml.etree.ElementTree`** | Python library used to script targeted, safe edits to the XML configuration |
| **`xmllint`** | Command-line tool used to validate each XML change |
| **Management CLI** | JBoss EAP tool used to confirm the final configuration against a running domain controller |
| **Namespace Mismatch** | Common failure where scripts and configuration files disagree on XML namespaces |
| **Orphaned Profile Reference** | Common failure where a server group references a profile that is not defined |

---

## 🌍 Real-World Applications

| Application | Description |
|-------------|-------------|
| 🤖 **Automated configuration changes** | Apply scripted, repeatable changes to production JBoss EAP domains |
| 🛡️ **Error-free editing** | Avoid the risk of manual editing errors in `domain.xml` |
| ✔️ **Validated change workflow** | Validate every change before and after applying it to a running domain controller |

---

## 🏁 Conclusion

Through this process you practiced a scripted, repeatable approach to domain configuration management, and you learned to diagnose two of the most common failures in this workflow: namespace mismatches between scripts and configuration files, and orphaned profile references between server groups and profile definitions. These skills translate directly to safely automating configuration changes in production JBoss EAP domains without risking manual editing errors.

---

<div align="center">

![Al Nafi](https://img.shields.io/badge/Powered%20by-Al%20Nafi-0A66C2?style=for-the-badge)

</div>
