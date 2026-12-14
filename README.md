# Bank-Network-Project

This project demonstrates how to build a simple bank network connecting one main office and two branch offices using Cisco switches, VLANs, and VLSM subnetting.

The configuration will use:

- Cisco 2960 switches.
- PCs
- VLANs for network segmentation.
- VLSM to divide one major network efficiently.
- Trunk links to connect the three offices.
- Access ports to connect computers to the correct VLAN.
- Static IP addressing.

## 1. Network topology
We will create three locations:

1. Main Office (Headquarters).
2. Branch Office 1.
3. Branch Office 2.

The main office switch will connect to the two branch switches using trunk links.

## Devices required

| Device | Quantity |
| :--- | :---: |
| Cisco 2960 switches | 3 |
| PCs – Main Office | 5 |
| PCs – Branch 1 | 3 |
| PCs – Branch 2 | 2 |
| Copper straight-through cables | 10 |
| Copper crossover cables | 2 |

Switch names
| Location | Switch name |
| :--- | :---: |
| Main Office | SW-HQ |
| Branch 1 | SW-BR1 |
| Branch 2 | SW-BR2 |

# 2. IP addressing and VLSM subnetting
We will start with one major network:

## 192.168.10.0/24

We will divide this network into three smaller subnets using VLSM.

## Host requirements
We assume:

- Main Office: 50 hosts.
- Branch 1: 25 hosts.
- Branch 2: 12 hosts.

Allocate the largest subnet first to avoid wasting addresses.

## VLSM subnet allocation

| Location | Required hosts | Subnets | Subnet mask |
| :--- | :---: | :---: | :---: |
| Main Office – VLAN 10 | 50 | 192.168.10.0/26 | 255.255.255.192 |
| Branch 1 – VLAN 20 | 25 | 192.168.10.64/27 | 255.255.255.224 |
| Branch 2 – VLAN 30 | 12 | 192.168.10.96/28 | 255.255.255.240 |

## Detailed subnet calculations
| Details | Main Office | Branch 1 | Branch 2 |
| :--- | :---: | :---: | :---: |
| Network address | 192.168.10.0 | 192.168.10.64 | 192.168.10.96 |
| First usable IP | .1 | .65 | .97 |
| Last usable IP | .62 | .94 | .110 |
| Broadcast address | .63 | .95 | .111 |
| Subnet mask | /26 | /27 | /28 |
| Total usable hosts | 62 | 30 | 14 |

The three subnets use 112 addresses in total, including their network and broadcast addresses, leaving the remaining portion of the original /24 available for future expansion.

## 3. VLAN allocation

Each office will have its own VLAN.

| VLAN ID | VLAN name | Location | Network |
| --- | --- | --- | --- |
| 10 | MAIN_OFFICE | Headquarters | 192.168.10.0/26 |
| 20 | BRANCH_1 | Branch 1 | 192.168.10.64/27 |
| 30 | BRANCH_2 | Branch 2 | 192.168.10.96/28 |

## 4. Physical connections in Packet Tracer

Connect the devices as follows:

| From | Port | To | Port |
| --- | --- | --- | --- |
| SW-HQ | GigabitEthernet 0/1 | SW-BR1 | GigabitEthernet 0/1 |
| SW-HQ | GigabitEthernet 0/2 | SW-BR2 | GigabitEthernet 0/1 |
| SW-HQ | Fa0/1–Fa0/5 | HQ PCs | FastEthernet |
| SW-BR1 | Fa0/1–Fa0/3 | Branch 1 PCs | FastEthernet |
| SW-BR2 | Fa0/1–Fa0/2 | Branch 2 PCs | FastEthernet |

## 4. Configure IP addresses on computers
### Main Office computers

| Computer | IP address | Subnet mask |
| --- | --- | --- |
| HQ-PC1 | 192.168.10.1 | 255.255.255.192 |
| HQ-PC2 | 192.168.10.2 | 255.255.255.192 |
| HQ-PC3 | 192.168.10.3 | 255.255.255.192 |
| HQ-PC4 | 192.168.10.4 | 255.255.255.192 |
| HQ-PC5 | 192.168.10.5 | 255.255.255.192 |

### Branch 1 computers

| Computer | IP address | Subnet mask |
| --- | --- | --- |
| BR1-PC1 | 192.168.10.65 | 255.255.255.224 |
| BR1-PC2 | 192.168.10.66 | 255.255.255.224 |
| BR1-PC3 | 192.168.10.67 | 255.255.255.224 |

### Branch 2 computers

| Computer | IP address | Subnet mask |
| --- | --- | --- |
| BR2-PC1 | 192.168.10.97 | 255.255.255.240 |
| BR2-PC2 | 192.168.10.98 | 255.255.255.240 |
