# Enterprise Network Design and VLAN Segmentation

![Networking](https://img.shields.io/badge/Domain-Networking-blue)
![Cisco](https://img.shields.io/badge/Technology-Cisco%20Networking-049fd9)
![CCNA](https://img.shields.io/badge/Study-CCNA%20200--301-green)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange)

## 📌 Project Overview

This project focuses on designing and implementing an enterprise network using Cisco Packet Tracer.

The scenario represents a financial institution with four departments: Human Resources, Finance, IT, and Customer Service.

The objective is to improve network organization, segmentation, and communication by implementing Virtual Local Area Networks (VLANs) and inter-VLAN routing using the Router-on-a-Stick method.

## 🎯 Project Objectives

- Design an enterprise network topology.
- Create and configure multiple VLANs.
- Assign switch ports to appropriate VLANs.
- Configure IEEE 802.1Q trunking.
- Implement inter-VLAN routing.
- Configure IP addressing and default gateways.
- Verify network connectivity.
- Troubleshoot common switching and routing issues.

## 🛠️ Technologies and Tools

| Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation |
| VLAN | Network segmentation |
| IEEE 802.1Q | VLAN trunking |
| Router-on-a-Stick | Inter-VLAN routing |
| IPv4 | Network addressing |
| Cisco IOS | Device configuration |

## 🏗️ Network Architecture

The network consists of:

- 1 Cisco Router
- 1 Layer 2 Switch
- 4 End Devices
- 4 Departmental VLANs

### Network Topology

The router connects to the switch through a trunk link. Each department is assigned a separate VLAN, and router subinterfaces provide communication between VLANs.

> Add your actual Packet Tracer topology screenshot here after completing the lab.

## 🌐 IP Addressing Plan

| Department | VLAN ID | Network Address | Default Gateway |
|---|---:|---|---|
| Human Resources | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Finance | 20 | 192.168.20.0/24 | 192.168.20.1 |
| IT | 30 | 192.168.30.0/24 | 192.168.30.1 |
| Customer Service | 40 | 192.168.40.0/24 | 192.168.40.1 |

### End Device Configuration

| Device | IP Address | VLAN |
|---|---|---:|
| PC1 | 192.168.10.10 | 10 |
| PC2 | 192.168.20.10 | 20 |
| PC3 | 192.168.30.10 | 30 |
| PC4 | 192.168.40.10 | 40 |

Subnet Mask: `255.255.255.0`

## ⚙️ Implementation Steps

### 1. VLAN Creation

Create four VLANs on the Layer 2 switch:

- VLAN 10: HR
- VLAN 20: FINANCE
- VLAN 30: IT
- VLAN 40: CUSTOMER_SERVICE

### 2. Switch Port Assignment

Assign access ports to their respective departmental VLANs.

| Switch Port | VLAN |
|---|---:|
| Fa0/1 | 10 |
| Fa0/2 | 20 |
| Fa0/3 | 30 |
| Fa0/4 | 40 |

### 3. Trunk Configuration

Configure the switch-to-router connection as an IEEE 802.1Q trunk.

Allow VLANs 10, 20, 30, and 40 across the trunk.

### 4. Inter-VLAN Routing

Configure router subinterfaces for each VLAN using the Router-on-a-Stick method.

Each subinterface provides the default gateway for its respective department.

### 5. IP Address Configuration

Configure IPv4 addresses, subnet masks, and default gateways on all end devices.

## 🔍 Verification and Testing

The following Cisco IOS commands are used to verify the configuration.

**VLAN Verification**

```cisco
show vlan brief
```

**Trunk Verification**

```cisco
show interfaces trunk
```

**Interface Verification**

```cisco
show ip interface brief
```

**Routing Table Verification**

```cisco
show ip route
```

**Connectivity Testing**

```bash
ping 192.168.10.1
ping 192.168.20.10
ping 192.168.30.10
```

## 📂 Repository Structure

```text
enterprise-vlan-segmentation/
│
├── README.md
│
├── topology/
│   └── network-topology.png
│
├── configurations/
│   ├── router-config.txt
│   └── switch-config.txt
│
├── screenshots/
│   ├── vlan-configuration.png
│   ├── trunk-configuration.png
│   └── connectivity-tests.png
│
└── documentation/
    └── ip-addressing-plan.md
```

## 📚 Skills Demonstrated

- Enterprise Network Design
- VLAN Configuration and Segmentation
- Switch Port Configuration
- 802.1Q Trunking
- Inter-VLAN Routing
- IPv4 Addressing and Subnetting
- Cisco IOS Configuration
- Network Troubleshooting

## 🚀 Future Improvements

- Implement DHCP for automatic IP assignment.
- Configure Access Control Lists (ACLs).
- Introduce Spanning Tree Protocol (STP).
- Implement network redundancy.
- Add network monitoring and security controls.

## 👨‍💻 Author

**Beyene Bekele**

Information Systems Graduate | IT Infrastructure | Networking | Cloud & Linux

GitHub: [@Beyafab](https://github.com/Beyafab)

---

*Building practical networking skills through hands-on projects and continuous learning.*
