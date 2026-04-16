# ☕ Cafe Network VLAN Design (Enterprise-Level Simulation)

## 📌 Overview

This project demonstrates the design and implementation of a segmented enterprise-style cafe network using **Cisco Packet Tracer**. The network is structured with VLAN segmentation, inter-VLAN routing (Router-on-a-Stick), DHCP services, and a realistic physical topology.

The goal is to simulate a **real-world cafe / small enterprise network infrastructure** with proper isolation, scalability, and maintainability.

---

## 🧠 Network Architecture

### 🔹 VLAN Segmentation

| VLAN | Name     | Network         | Purpose            |
| ---- | -------- | --------------- | ------------------ |
| 10   | Misafir  | 192.168.10.0/24 | Guest users        |
| 20   | Personel | 192.168.20.0/24 | Staff devices      |
| 30   | Yönetim  | 192.168.30.0/24 | Management systems |

---

### 🔹 Core Components

* **Router (R1-Kafe)** → Inter-VLAN Routing + NAT
* **Switch (SW1-Kafe)** → VLAN segmentation + Trunking
* **DHCP Server / Router DHCP** → IP distribution
* **Access Point** → Wireless extension (optional)
* **End Devices** → Clients (PCs & Laptops)

---

## 🗺️ Network Diagram

### 📍 Logical Topology

![Logical Topology](/topology/10_Logical_Topology.png)

**Description:**

* Shows VLAN segmentation and device relationships
* Router-on-a-stick architecture is clearly visible
* Core (Router + Switch) and Access layer (clients) separation

---

### 📍 Physical Topology

![Physical Topology](/topology/11_Physical_Topology.png)

**Description:**

* Represents real-world rack layout
* Devices are physically organized (Router, Switch, Server)
* Cabling reflects structured enterprise deployment

---

## 📸 Key Test Screenshots

### 🔹 DHCP Assignment (Guest VLAN)

![DHCP Guest](/screenshots/01_DHCP_MisafirLaptop.png)

**Explanation:**

* Confirms that the guest laptop receives an IP from VLAN 10
* Validates DHCP pool and VLAN assignment

---

### 🔹 DHCP Assignment (Management VLAN)

![DHCP Management](/screenshots/02_DHCP_YonetimPC.png)

**Explanation:**

* Management PC receives correct IP from VLAN 30
* Confirms segmentation is working correctly

---

### 🔹 Gateway Connectivity Test

![Ping Gateway](/screenshots/03_Ping_Gateway_Misafir.png)

**Explanation:**

* Verifies communication between client and default gateway
* Ensures Layer 3 reachability

---

### 🔹 Inter-VLAN Routing Test

![Inter VLAN](/screenshots/04_InterVLAN_Ping.png)

**Explanation:**

* Demonstrates successful routing between VLANs
* Confirms router-on-a-stick configuration

---

### 🔹 Switch Management Access

![Switch Ping](/screenshots/05_Ping_Switch.png)

**Explanation:**

* Validates access to switch management interface (VLAN 30)

---

### 🔹 DHCP Binding Table

![DHCP Binding](/screenshots/07_DHCP_Binding.png)

**Explanation:**

* Shows all active DHCP leases
* Confirms multiple VLAN clients receiving IPs

---

### 🔹 VLAN Configuration Verification

![VLAN Config](/screenshots/08_VLAN_Config.png)

**Explanation:**

* Displays VLAN assignments and port mappings
* Ensures correct segmentation at Layer 2

---

### 🔹 Trunk Configuration

![Trunk Config](/screenshots/09_Trunk_Config.png)

**Explanation:**

* Confirms trunk link between switch and router
* Shows allowed VLANs (10,20,30)

---

## ⚙️ Configuration Details

### 🔸 Switch Configuration (SW1-Kafe)

* VLAN creation
* Access port assignment
* Trunk configuration (802.1Q)

```bash
vlan 10
 name Misafir
vlan 20
 name Personel
vlan 30
 name Yonetim

interface range fa0/1
 switchport mode access
 switchport access vlan 10

interface range fa0/2-5
 switchport mode access
 switchport access vlan 30

interface range fa0/6-11
 switchport mode access
 switchport access vlan 20

interface gig0/1
 switchport mode trunk
```

---

### 🔸 Router Configuration (R1-Kafe)

#### Router-on-a-Stick

```bash
interface g0/1.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface g0/1.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0

interface g0/1.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
```

---

### 🔸 DHCP Configuration

```bash
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp excluded-address 192.168.20.1 192.168.20.20
ip dhcp excluded-address 192.168.30.1 192.168.30.20

ip dhcp pool MISAFIR
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8

ip dhcp pool PERSONEL
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8

ip dhcp pool YONETIM
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 8.8.8.8
```

---

## 🧪 Testing & Validation

The network was validated using multiple test scenarios.

### ✔ DHCP Test

* Clients successfully received IP addresses from correct VLAN pools

### ✔ Gateway Connectivity

* Devices can reach their default gateway

### ✔ Inter-VLAN Routing

* Communication between VLANs verified via ICMP

### ✔ Switch Management

* Switch reachable via management VLAN (VLAN 30)

### ✔ Client-to-Client Communication

* Verified across VLANs (no ACL restriction yet)

---

## 📸 Test Evidence

All test screenshots are located in:

```
screenshots/
```

---

## 📄 Documentation

Detailed installation and configuration guide:

📄 [Kafe Ağ Kurulum Rehberi](/docs/kafe_ag_kurulum_rehberi_duzeltilmis.pdf)

---

## 🚀 Features

* VLAN-based segmentation
* Router-on-a-stick architecture
* DHCP configuration
* Trunking (802.1Q)
* Physical & logical topology modeling
* Scalable design

---

## 🔒 Future Improvements

* ACL implementation (Guest isolation)
* Firewall simulation
* Wireless VLAN segmentation
* Network monitoring (SNMP)

---

## 🏁 Conclusion

This project successfully simulates a **real-world enterprise network environment**, demonstrating strong understanding of:

* Layer 2 & Layer 3 networking
* Network segmentation
* Routing principles
* Infrastructure design

---

## 👩‍💻 Author

**Pınar Topuz**

---

## ⭐ If you like this project

Give it a star ⭐ on GitHub!
