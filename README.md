# VLAN Trunking

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-blue)
![Domain](https://img.shields.io/badge/Domain-Network%20Engineering-blue)
![Technology](https://img.shields.io/badge/Technology-802.1Q-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Project Overview

This project demonstrates the implementation of VLAN trunking between two Cisco Layer 2 switches using Cisco Packet Tracer.

The network consists of two departments, HR and Accounts, distributed across two switches. IEEE 802.1Q trunking enables communication between devices belonging to the same VLAN across different switches while maintaining departmental network isolation.

## Project Objectives

- Configure VLANs across multiple switches.
- Configure access ports for end devices.
- Establish an IEEE 802.1Q trunk link.
- Restrict allowed VLANs on the trunk.
- Enable same-VLAN communication across switches.
- Maintain isolation between different VLANs.
- Verify network connectivity using ping tests.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco 2960-24TT Switches
- Cisco IOS CLI
- IEEE 802.1Q VLAN Trunking
- IPv4 Addressing
- ICMP Connectivity Testing

## Network Topology

![Network Topology](VLAN-Trunking/screenshots/network-topology.png)

### Network Devices

| Device | Quantity |
|---|---:|
| Cisco 2960-24TT Switch | 2 |
| End Devices (PCs) | 4 |
| Copper Straight-Through Cable | 4 |
| Copper Cross-Over Cable | 1 |

## VLAN Configuration

| VLAN ID | Department | Network |
|---|---|---|
| 10 | HR | 192.168.10.0/24 |
| 20 | Accounts | 192.168.20.0/24 |

## IP Addressing Table

| Device | Department | IP Address | Subnet Mask |
|---|---|---|---|
| PC0 | HR | 192.168.10.11 | 255.255.255.0 |
| PC1 | Accounts | 192.168.20.11 | 255.255.255.0 |
| PC2 | HR | 192.168.10.12 | 255.255.255.0 |
| PC3 | Accounts | 192.168.20.12 | 255.255.255.0 |

## Switch Port Assignment

| Switch | Interface | Mode | VLAN |
|---|---|---|---|
| Switch0 | Fa0/1 | Access | 10 |
| Switch0 | Fa0/2 | Access | 20 |
| Switch0 | Gi0/1 | Trunk | 10,20 |
| Switch1 | Fa0/1 | Access | 10 |
| Switch1 | Fa0/2 | Access | 20 |
| Switch1 | Gi0/1 | Trunk | 10,20 |

## Configuration Commands

The following configuration was applied to both switches.

```text
enable
configure terminal

vlan 10
name HR
exit

vlan 20
name ACCOUNTS
exit

interface fastEthernet 0/1
switchport mode access
switchport access vlan 10
exit

interface fastEthernet 0/2
switchport mode access
switchport access vlan 20
exit

interface gigabitEthernet 0/1
switchport mode trunk
switchport trunk allowed vlan 10,20
exit

end
copy running-config startup-config
```

## VLAN Verification

### Switch0

![Switch0 VLAN Configuration](VLAN-Trunking/screenshots/switch0-vlan-configuration.png)

### Switch1

![Switch1 VLAN Configuration](VLAN-Trunking/screenshots/switch1-vlan-configuration.png)

## Trunk Verification

The trunk configuration was verified using:

```text
show interfaces trunk
```

Both switches were configured to carry VLAN 10 and VLAN 20 through the GigabitEthernet0/1 interface.

### Switch0 Trunk Configuration

![Switch0 Trunk Configuration](VLAN-Trunking/screenshots/switch0-trunk-configuration.png)

### Switch1 Trunk Configuration

![Switch1 Trunk Configuration](VLAN-Trunking/screenshots/switch1-trunk-configuration.png)

## Connectivity Testing

### Before Trunk Configuration

Communication between devices belonging to the same VLAN on different switches failed before trunking was configured.

![Before Trunk Ping Test](VLAN-Trunking/screenshots/before-trunk-ping-test.png)

### After Trunk Configuration

| Source | Destination | Expected Result | Actual Result | Packet Loss |
|---|---|---|---|---|
| PC0 | PC2 | Successful | Successful | 0% |
| PC1 | PC3 | Successful | Successful | 0% |
| PC0 | PC1 | Failed | Failed | 100% |

### Test 1: HR Department Connectivity

Successful communication between HR devices across different switches.

![HR Ping Test](VLAN-Trunking/screenshots/hr-ping-test.png)

### Test 2: Accounts Department Connectivity

Successful communication between Accounts devices across different switches.

![Accounts Ping Test](VLAN-Trunking/screenshots/accounts-ping-test.png)

### Test 3: Inter-VLAN Connectivity

Communication between HR and Accounts failed as expected because inter-VLAN routing was not configured.

![Inter-VLAN Ping Test](VLAN-Trunking/screenshots/inter-vlan-ping-test.png)

## Project Files

- [Cisco Packet Tracer Project](VLAN-Trunking/Project_04_VLAN_Trunking.pkt)
- [Switch0 Configuration](VLAN-Trunking/switch0-configuration.txt)
- [Switch1 Configuration](VLAN-Trunking/switch1-configuration.txt)
- [Project Screenshots](VLAN-Trunking/screenshots)

## Skills Demonstrated

- Network topology design
- Multi-switch network configuration
- VLAN creation and management
- Access port configuration
- IEEE 802.1Q trunking
- Allowed VLAN management
- IPv4 addressing
- Network connectivity verification
- Cisco IOS CLI
- Technical documentation

## Future Enhancements

- Inter-VLAN routing
- Router-on-a-Stick configuration
- DHCP configuration
- Access Control Lists (ACLs)
- Enterprise network design

## Conclusion

This project successfully demonstrates VLAN trunking across multiple switches. Devices belonging to the same VLAN can communicate across switches while different VLANs remain isolated without inter-VLAN routing.

## Author

**Rohit Pandit**

Aspiring Network Engineer
