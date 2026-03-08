# 🚀 Enterprise Campus Network Lab (CCNA / CCNP Style)

This project demonstrates a **2-Tier Enterprise LAN Architecture** built in Cisco Packet Tracer.
The lab integrates multiple enterprise technologies including **routing, redundancy, security, and services**.

---

## 🏗 Network Architecture

This topology follows a **2-Tier LAN design**:

* **Core / Distribution Layer**
* **Access Layer**

The design provides **high availability, redundancy, and scalability** similar to real enterprise networks.

---

## ⚙️ Technologies Implemented

### 🔁 Routing Protocols

* **OSPF** – Internal dynamic routing between network devices
* **BGP** – Simulated ISP / external routing

### 🛡 Redundancy

* **HSRP (Hot Standby Router Protocol)**
  Provides default gateway redundancy for VLAN networks.

### 🧩 Layer 2 Technologies

* **VLAN segmentation**
* **VTP (VLAN Trunking Protocol)**
* **EtherChannel (LACP)** for link aggregation
* **802.1Q Trunking**

### 🌐 Network Services

* **DHCP Server** – Dynamic IP assignment for VLANs
* **DNS Server** – Name resolution inside the network
* **PAT (Port Address Translation)** – Internet access for internal networks

### 🔐 Security

* **Access Control Lists (ACL)**
  Used to filter and control network traffic between segments.

### ☎ Voice Network

* **Cisco VoIP Phones**
* Voice VLAN implementation
* IP phone connectivity through access switches

---

## 📡 Key Features

✔ Enterprise **2-Tier campus design**
✔ **Gateway redundancy** using HSRP
✔ **Dynamic routing** with OSPF
✔ **External routing simulation** using BGP
✔ **Link aggregation** using EtherChannel
✔ **Centralized VLAN management** via VTP
✔ **Network address translation (PAT)**
✔ **DHCP & DNS services**
✔ **Voice over IP infrastructure**

---

## 🖥 Lab Topology

![Network Topology](ss.png)

---

## 🎯 Purpose of This Lab

This project was created to:

* Practice **enterprise network design**
* Test **multiple Cisco technologies together**
* Prepare for **CCNA / CCNP level networking scenarios**
* Understand **real-world campus network architecture**

---

## 🛠 Tools Used

* **Cisco Packet Tracer**
* Cisco IOS devices (Routers, Layer 3 Switches)
* VoIP Phones

---

## 📌 Future Improvements

* Add **Wireless LAN Controller (WLC)**
* Implement **AAA authentication**
* Add **network monitoring (SNMP / NetFlow)**
* Improve **QoS for VoIP traffic**

---

## 👨‍💻 Author

**Yasas Sanjaya**
Networking & Cybersecurity Student

---
