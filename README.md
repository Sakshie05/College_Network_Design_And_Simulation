# College Campus Network Design and Simulation

## Project Overview

Designed and simulated a college campus network using Cisco Packet Tracer, connecting four departments through a VLAN-based network architecture.

The network uses departmental segmentation, Router-on-a-Stick inter-VLAN routing, IEEE 802.1Q trunking, and DHCP-based automatic IP allocation.

The project demonstrates practical networking concepts, network configuration, connectivity testing, and troubleshooting.

## Objectives

- Design a hierarchical network for a college campus.
- Create separate VLANs for different departments.
- Configure inter-VLAN communication using Router-on-a-Stick.
- Implement DHCP for automatic IP configuration.
- Configure trunk links between switches.
- Test connectivity and troubleshoot network failures.

## Technologies and Tools

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switches
- IPv4 Addressing and Subnetting
- VLANs
- IEEE 802.1Q Trunking
- DHCP
- Router-on-a-Stick

## Network Architecture

The simulated college network consists of:

- 1 Router (Cisco 2911)
- 1 Core Switch (Cisco 2960)
- 4 Departmental Access Switches (Cisco 2960)
- 8 End Devices (PCs)

### Departments

1. Computer Science and Engineering (CSE)
2. Electronics and Communication Engineering (ECE)
3. Mechanical Engineering
4. Administration

Each department has its own VLAN and IP subnet, providing logical network segmentation.

## VLAN and IP Addressing Plan

| Department     | VLAN ID | Network Address | Default Gateway |
| -------------- | ------- | --------------- | --------------- |
| CSE            | 10      | 192.168.10.0/24 | 192.168.10.1    |
| ECE            | 20      | 192.168.20.0/24 | 192.168.20.1    |
| Mechanical     | 30      | 192.168.30.0/24 | 192.168.30.1    |
| Administration | 40      | 192.168.40.0/24 | 192.168.40.1    |

Subnet mask: `255.255.255.0`

## Key Network Configurations

### 1. VLAN Configuration

Created four VLANs to logically separate the college departments.

### 2. Inter-VLAN Routing

Implemented Router-on-a-Stick using four router subinterfaces:

- GigabitEthernet0/0.10
- GigabitEthernet0/0.20
- GigabitEthernet0/0.30
- GigabitEthernet0/0.40

Each subinterface uses IEEE 802.1Q encapsulation and acts as the default gateway for its respective VLAN.

### 3. Trunk Configuration

Configured 802.1Q trunk links between the core switch and departmental switches, allowing VLAN traffic to travel between network segments.

### 4. DHCP Configuration

Configured four DHCP pools on the router to automatically assign IP addresses to connected PCs.

The DHCP configuration provides:

- IP addresses
- Subnet masks
- Default gateways
- DNS server information

Eight PCs successfully received their DHCP assignments.

## Testing and Validation

The network was tested using Cisco IOS commands and PC command-line utilities.

| Test                                       | Result     |
| ------------------------------------------ | ---------- |
| DHCP assignment to all 8 PCs               | Successful |
| PC-to-default-gateway connectivity         | Successful |
| Same-VLAN communication                    | Successful |
| CSE-to-ECE communication                   | Successful |
| ECE-to-Mechanical communication            | Successful |
| Mechanical-to-Administration communication | Successful |

Connectivity was verified using the `ping` command.

## Network Troubleshooting

Three network failures were deliberately simulated and resolved.

### Scenario 1: Incorrect Default Gateway

- Changed a PC's default gateway to an incorrect address.
- Verified that communication within the same subnet still worked.
- Identified failure when communicating with another subnet.
- Restored the correct gateway using DHCP.

### Scenario 2: Incorrect VLAN Assignment

- Assigned a CSE PC's switch port to the wrong VLAN.
- Observed gateway connectivity failure.
- Identified the incorrect access VLAN.
- Restored the correct VLAN assignment.

### Scenario 3: Trunk Configuration Failure

- Removed VLAN 10 from the allowed VLAN list on the CSE switch trunk.
- Observed communication failure.
- Identified the missing VLAN from the trunk configuration.
- Restored the allowed VLAN list.

These scenarios demonstrate practical network diagnosis and troubleshooting.

## Project Screenshots

### 1. Network Topology

<img width="1597" height="630" alt="01_Network_Topology png" src="https://github.com/user-attachments/assets/7c437822-d183-4d6c-895f-18f861624a86" />


### 2. VLAN Configuration

<img width="742" height="288" alt="02_VLAN_Configuration png" src="https://github.com/user-attachments/assets/15a7da1d-1d22-4348-b02d-112f9ee17d88" />


### 3. Trunk Configuration

<img width="700" height="441" alt="03_Trunk_Configuration png" src="https://github.com/user-attachments/assets/f6c21afd-d7b0-4605-a77f-ddd0496243c3" />


### 4. Router Subinterfaces

<img width="706" height="172" alt="04_Router_Subinterfaces png" src="https://github.com/user-attachments/assets/0f7184f0-9275-4214-99db-e90da9b4710f" />


### 5. DHCP Assignments

<img width="702" height="182" alt="05_DHCP_Assignments png" src="https://github.com/user-attachments/assets/e0f1158f-1677-4955-ac49-bc5eefc474d2" />


## How to Run the Project

1. Install Cisco Packet Tracer.
2. Download or clone this repository.
3. Open `College_Network_Design.pkt` in Cisco Packet Tracer.
4. Explore the network topology and device configurations.
5. Open the router and switch CLI tabs to inspect the configurations.
6. Use PC command prompts to perform connectivity tests.

## Key Learning Outcomes

- Understanding practical network architecture and design.
- Implementing VLAN-based network segmentation.
- Configuring inter-VLAN routing.
- Working with DHCP and IPv4 addressing.
- Configuring access ports and trunk links.
- Diagnosing gateway, VLAN, and trunk configuration errors.
- Verifying connectivity using networking commands.

## Conclusion

Successfully designed, configured, tested, and documented a simulated college campus network with four departments, eight end devices, four VLANs, inter-VLAN routing, and automatic IP address allocation.

The project provided hands-on experience in network design, configuration, validation, and troubleshooting using Cisco Packet Tracer.
