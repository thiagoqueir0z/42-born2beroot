## 🔒 Project: Born2beroot

### Overview

`Born2beroot` is a foundational Systems Administration project focused on setting up and configuring a secure **Debian 13 (Trixie)** server from scratch inside a Virtual Machine.

This project demonstrates proficiency in **Linux security hardening**, user management, network configuration, and volume management, preparing the environment for future service deployment.

---

### 🛠️ Key Skills Demonstrated

* **Partitioning & Volume Management:**
    * Setup and configuration of Logical Volume Manager (**LVM**) on the primary partition.
* **Operating System Installation:**
    * Installation of the **Debian 13 (Trixie)** system with minimal configuration.
* **User & Privilege Management:**
    * Creation of a standard user with robust password policies.
    * Configuration and secure usage of the **Sudo** command to grant administrative privileges safely.
* **Network Security:**
    * Installation and configuration of the **UFW (Uncomplicated Firewall)** to restrict incoming traffic and manage ports.
    * Configuration of **SSH** for secure remote access (Port 4242).
* **System Hardening:**
    * Implementation of security policies, including configuration of `AppArmor`.

---

### 🚀 Configuration Details

| Component | Configuration | Note |
| :--- | :--- | :--- |
| **Operating System** | **Debian 13 (Trixie)** | Minimal Install |
| **Virtual Machine** | VirtualBox | Network configuration set to NAT/Bridged |
| **User Access** | Standard User created with Sudo access. | Root login disabled for security. |
| **SSH Port** | 4242 | Default port 22 changed for security. |
| **Firewall (UFW)** | Active and configured. | Only ports 4242 (SSH) and 80/443 (HTTP/S - future use) are generally open. |
| **Volume Management** | LVM | Configured for dynamic resizing of partitions. |
