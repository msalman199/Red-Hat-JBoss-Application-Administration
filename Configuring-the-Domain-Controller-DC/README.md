# 🚀 JBoss EAP Domain Mode Configuration

![JBoss EAP](https://img.shields.io/badge/JBoss-EAP-red?style=for-the-badge&logo=redhat)
![Red Hat](https://img.shields.io/badge/Red_Hat-Enterprise_Linux-red?style=for-the-badge&logo=redhat)
![Java](https://img.shields.io/badge/Java-Enterprise-orange?style=for-the-badge&logo=openjdk)
![Domain Mode](https://img.shields.io/badge/Mode-Domain-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Lab-Completed-success?style=for-the-badge)

## 📌 Lab Overview

This hands-on lab focuses on configuring **JBoss Enterprise Application Platform (JBoss EAP) in Domain Mode**.

Domain Mode provides centralized management of multiple JBoss EAP server instances through a domain controller. It allows administrators to manage server configurations, application deployments, network settings, and server groups from a central management point.

In this lab, custom server profiles, socket binding groups, and server groups were configured to establish a centralized application server management environment.

---

## 🎯 Objectives

The main objectives of this lab were:

- ⚙️ Configure JBoss EAP in Domain Mode.
- 🖥️ Set up a Domain Controller.
- 📂 Understand and modify `domain.xml`.
- 🔧 Create custom server profiles.
- 🌐 Configure socket binding groups.
- 👥 Define and manage server groups.
- 🚀 Understand centralized management of multiple server instances.
- 📦 Prepare configurations for different application types.

---

## 🏗️ JBoss EAP Domain Mode Architecture

JBoss EAP Domain Mode uses a centralized management architecture.

### Core Components

| Component | Description |
|---|---|
| Domain Controller | Central management server responsible for managing the domain configuration. |
| Host Controller | Manages server instances running on an individual host. |
| Server Groups | Logical groups of servers that share common configurations and deployments. |
| Server Profiles | Define the services and subsystems enabled for server instances. |
| Socket Binding Groups | Define network interfaces and port assignments. |
| domain.xml | Stores the central domain configuration. |
| host.xml | Defines host-specific settings and server instances. |

### Architecture Diagram

```text
                JBoss EAP Domain
                       |
                       |
               Domain Controller
                       |
             Central Management
                       |
          +------------+------------+
          |                         |
     Host Controller 1         Host Controller 2
          |                         |
     +----+----+               +----+----+
     |         |               |         |
  Server 1  Server 2        Server 3  Server 4
     |         |               |         |
     +----+----+               +----+----+
          |                         |
     Server Groups             Server Groups
          |                         |
     Custom Profiles          Custom Profiles
          |                         |
     Socket Bindings           Socket Bindings
```

---

## ⚙️ Lab Implementation

### 1. Configure JBoss EAP Domain Mode

JBoss EAP provides Domain Mode for centrally managing multiple application server instances.

The primary domain configuration file is:

```bash
$JBOSS_HOME/domain/configuration/domain.xml
```

Navigate to the configuration directory:

```bash
cd $JBOSS_HOME/domain/configuration/
```

Open the domain configuration:

```bash
vim domain.xml
```

The `domain.xml` file contains configurations for:

- Server profiles
- Server groups
- Socket binding groups
- Management settings
- Application server subsystems

### 2. Set Up the Domain Controller

The Domain Controller manages the centralized configuration of the JBoss EAP domain.

Start JBoss EAP in Domain Mode:

```bash
$JBOSS_HOME/bin/domain.sh
```

For Windows:

```cmd
%JBOSS_HOME%\bin\domain.bat
```

The Domain Controller provides centralized management capabilities for the managed server instances.

### 3. Create Custom Server Profiles

Server profiles define which services and subsystems are available to application server instances.

Custom profiles can be configured in:

```bash
$JBOSS_HOME/domain/configuration/domain.xml
```

Example profile structure:

```xml
<profiles>
    <profile name="custom-web-profile">

        <!-- Web application services and subsystems
             are configured here. -->

    </profile>
</profiles>
```

**Benefits:**

- Separate configurations for different applications.
- Better resource management.
- Flexible application server customization.
- Simplified administration.

### 4. Configure Socket Binding Groups

Socket binding groups manage network ports and communication endpoints used by JBoss EAP services.

Example configuration structure:

```xml
<socket-binding-groups>
    <socket-binding-group
        name="custom-sockets"
        default-interface="public">

        <socket-binding
            name="http"
            port="8080"/>

        <socket-binding
            name="https"
            port="8443"/>

    </socket-binding-group>
</socket-binding-groups>
```

**Key Benefits:**

- Centralized port management.
- Flexible network configuration.
- Reduced port conflicts.
- Easier server administration.

### 5. Configure Server Groups

Server groups allow administrators to organize multiple server instances that share the same profile and deployment configuration.

Example structure:

```xml
<server-groups>

    <server-group
        name="web-server-group"
        profile="custom-web-profile">

        <socket-binding-group
            ref="custom-sockets"/>

    </server-group>

</server-groups>
```

**Server Group Advantages:**

- Centralized configuration management.
- Consistent application deployments.
- Simplified server administration.
- Easier scaling of application environments.

---

## 🔍 Important Configuration Files

| Configuration File | Purpose |
|---|---|
| `domain.xml` | Defines domain-wide configurations. |
| `host.xml` | Defines host controller and host-specific settings. |
| `standalone.xml` | Defines standalone server configuration. |
| `host-master.xml` | Example custom master host configuration. |
| `host-slave.xml` | Example custom slave host configuration. |

---

## 🧠 Key Concepts Learned

Through this lab, the following concepts were explored:

1. **Domain Mode:** Centralized management of multiple JBoss EAP instances.
2. **Domain Controller:** Central management authority for domain configuration.
3. **Server Profiles:** Customized application server configurations.
4. **Socket Binding Groups:** Centralized network port management.
5. **Server Groups:** Logical grouping of application server instances.
6. **Domain Configuration:** Managing enterprise application server environments through XML configuration.

---

## 🌟 Real-World Applications

JBoss EAP Domain Mode is useful in enterprise environments where organizations need to:

- 🏢 Manage multiple application servers centrally.
- 🚀 Deploy enterprise Java applications consistently.
- ⚙️ Maintain standardized server configurations.
- 🌐 Manage network ports across multiple instances.
- 📈 Scale application server environments.
- 🔐 Simplify infrastructure administration.

---

## 🏆 Lab Conclusion

In this lab, I successfully explored and configured **JBoss EAP Domain Mode**, gaining practical experience with centralized application server management.

The major achievements included:

- ✅ Configured JBoss EAP Domain Mode by editing `domain.xml`.
- ✅ Established a Domain Controller for centralized management.
- ✅ Created custom server profiles optimized for web applications.
- ✅ Defined socket binding groups for network configuration and port assignments.
- ✅ Configured server groups to organize servers with similar configurations.
- ✅ Developed an understanding of managing multiple JBoss EAP server instances within a domain.

This hands-on experience strengthened my understanding of **JBoss EAP administration, enterprise Java infrastructure, application server configuration, and centralized infrastructure management.**

---

## 👨‍💻 Author

**Hafiz Muhammad Salman**

☁️ Cloud DevOps Engineer | Linux Administrator

### 🔗 Connect With Me

- **GitHub:** https://github.com/msalman199
- **LinkedIn:** https://www.linkedin.com/in/muhammad-salman-519359350/

---

⭐ If you find this repository helpful, don't forget to give it a star!

**#JBossEAP #RedHat #Java #DomainMode #LinuxAdministration #DevOps #CloudComputing #EnterpriseJava #ApplicationServer #Automation**
