<div align="center">

# ⚖️ JBoss EAP Load Balancing with Apache: Sticky Sessions & Failover

### Reverse Proxy Load Balancing Across Two Standalone JBoss EAP Instances

![JBoss EAP](https://img.shields.io/badge/JBoss-EAP-CC0000?style=for-the-badge&logo=redhat&logoColor=white)
![Apache HTTP Server](https://img.shields.io/badge/Apache-HTTP%20Server-D22128?style=for-the-badge&logo=apache&logoColor=white)
![Load Balancing](https://img.shields.io/badge/Load-Balancing-0A66C2?style=for-the-badge)
![Sticky Sessions](https://img.shields.io/badge/Sticky-Sessions-2E7D32?style=for-the-badge)
![Failover](https://img.shields.io/badge/Failover-Verified-F57C00?style=for-the-badge)
![Al Nafi](https://img.shields.io/badge/Al%20Nafi-Lab-1F2937?style=for-the-badge)

</div>

---

## 📑 Table of Contents

- [📖 Overview](#-overview)
- [🏆 Key Accomplishments](#-key-accomplishments)
- [🧠 Key Concepts](#-key-concepts)
- [🌍 Real-World Applications](#-real-world-applications)
- [✅ Conclusion](#-conclusion)

---

## 📖 Overview

In this lab, students stood up two independent JBoss EAP standalone server instances sharing a single distributable web application, then placed Apache HTTP Server in front of them as a reverse proxy load balancer with sticky sessions enabled. Along the way, students verified request distribution, session affinity, and failover behavior using simple HTTP tools.

---

## 🏆 Key Accomplishments

- ✅ **Stood up two independent JBoss EAP standalone server instances** sharing a single distributable web application
- ✅ **Placed Apache HTTP Server in front of them** as a reverse proxy load balancer with sticky sessions enabled
- ✅ **Verified load distribution**: fresh requests are distributed across both backends
- ✅ **Verified session affinity**: a client with a session cookie remains pinned to a single server
- ✅ **Verified failover**: killing one backend causes Apache to correctly and immediately redirect all traffic to the surviving server with no failed requests

---

## 🧠 Key Concepts

| Concept | Description |
|---------|-------------|
| **JBoss EAP Standalone Instance** | An independent JBoss EAP server; two were run side by side as backends |
| **Distributable Web Application** | A single web application shared across both backend servers |
| **Apache HTTP Server** | The proxy layer placed in front of the backends |
| **Reverse Proxy Load Balancer** | Apache distributing incoming requests across multiple backend servers |
| **Sticky Sessions (Session Affinity)** | A client with a session cookie stays pinned to a single server |
| **Failover** | Traffic is redirected to the surviving server when a backend is killed |

---

## 🌍 Real-World Applications

These are the core mechanics behind production load-balanced JBoss EAP deployments: multiple stateless-entry-point servers, a proxy layer that understands session affinity, and observable failover behavior that can be verified with simple HTTP tools rather than specialized infrastructure.

---

## ✅ Conclusion

By combining two standalone JBoss EAP instances with an Apache reverse proxy using sticky sessions, you built and verified a load-balanced setup that distributes new requests, preserves session affinity, and fails over to the surviving server without failed requests.

---

<div align="center">

![Al Nafi](https://img.shields.io/badge/Powered%20by-Al%20Nafi-1F2937?style=for-the-badge)

</div>
