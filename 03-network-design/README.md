# ADS Enterprise Network Design

## Document Information

| Field | Details |
|---|---|
| Organization | Apex Distribution Solutions (ADS) |
| Document ID | ADS-NDD-001 |
| Project ID | NET-001 |
| Version | 1.0 |
| Author | Mason Wilson |
| Status | Draft |
| Classification | Public - Educational Simulation |

## 1. Purpose

This document establishes the physical and logical network architecture for Apex Distribution Solutions (ADS).

The network design is intended to support business operations while addressing the functional, security, and non-functional requirements established during the planning phase.

## 2. Design References

- [Business Requirements](../01-business-requirements/README.md)
- [Risk Assessment](../02-risk-assessment/README.md)
- [Risk Register](../02-risk-assessment/ADS-Risk-Register.xlsx)

## 3. Design Objectives

- Support 85 employees and 15 guest devices.
- Accommodate an anticipated 30% increase in network capacity requirements.
- Establish departmental network segmentation.
- Protect sensitive business resources.
- Provide centralized network services.
- Implement network redundancy where practical.
- Support secure remote administration.
- Reduce identified network security risks.

## 4. Design Environment

The enterprise network will be designed and simulated using Cisco Packet Tracer.

Security controls and technologies that cannot be fully implemented within the simulation environment will be documented as conceptual implementations or simulation limitations.

## 5. Network Architecture

### 5.1 Architecture Selection

ADS will implement a redundant two-tier enterprise network architecture, commonly referred to as a collapsed core architecture.

The architecture will consist of two primary layers:

- **Collapsed Core Layer:** Responsible for inter-VLAN routing, traffic aggregation, policy enforcement, and network redundancy.
- **Access Layer:** Responsible for connecting employee workstations, printers, wireless access points, and other network endpoints.

### 5.2 Design Justification

A two-tier architecture was selected based on the current size, operational requirements, and anticipated growth of ADS.

A three-tier architecture would introduce unnecessary equipment costs and administrative complexity for a single-facility organization of this size.

Redundant collapsed core switches are proposed to reduce the risk of facility-wide network disruption identified in risk scenario R-002.

### 5.3 Network Access Policy

ADS will implement a default-deny policy for interdepartmental network communications.

Traffic between departmental VLANs will be denied by default, with explicit exceptions established according to authorized business requirements.

Extended Access Control Lists (ACLs) will be implemented on the collapsed core switches to enforce traffic restrictions between network segments.

This approach supports the principle of least privilege and addresses unauthorized access risks identified in the ADS risk assessment.

Relevant NIST SP 800-53 Rev. 5 controls include:

- AC-3: Access Enforcement
- AC-4: Information Flow Enforcement
- AC-6: Least Privilege
- SC-7: Boundary Protection

## 6. Logical Network Segmentation

### 6.1 VLAN Assignments

| VLAN ID | VLAN Name | Purpose |
|---|---|---|
| 10 | ADMIN | Administration |
| 20 | FINANCE | Financial operations |
| 30 | OPERATIONS | Warehouse operations |
| 40 | SALES | Sales department |
| 50 | IT | IT personnel |
| 60 | GUEST | Guest wireless access |
| 70 | SERVERS | Centralized network services |
| 80 | MANAGEMENT | Network infrastructure management |
| 999 | PARKING | Unused switch ports |

### 6.2 Segmentation Justification

Departmental VLANs provide logical separation between business functions and support the enforcement of network access policies.

Dedicated server and management VLANs reduce the potential impact of compromised endpoints and unauthorized access.

Access to the management VLAN will be restricted to authorized administrative devices and services.

Unused switch ports will be assigned to VLAN 999 and administratively disabled.

## 7. IP Addressing and Subnetting

### 7.1 Addressing Strategy

ADS will utilize the private IPv4 address block 10.10.0.0/16.

Variable Length Subnet Masking (VLSM) will be implemented to allocate address space efficiently based on departmental requirements, infrastructure requirements, and anticipated growth.

### 7.2 Subnet Allocation

| VLAN | Department | Network Address | Subnet Mask | Usable Host Range | Broadcast Address |
|---|---|---|---|---|---|
| 10 | Administration | 10.10.0.128/27 | 255.255.255.224 | 10.10.0.129 - 10.10.0.158 | 10.10.0.159 |
| 20 | Finance | 10.10.0.160/27 | 255.255.255.224 | 10.10.0.161 - 10.10.0.190 | 10.10.0.191 |
| 30 | Operations | 10.10.0.0/26 | 255.255.255.192 | 10.10.0.1 - 10.10.0.62 | 10.10.0.63 |
| 40 | Sales | 10.10.0.64/26 | 255.255.255.192 | 10.10.0.65 - 10.10.0.126 | 10.10.0.127 |
| 50 | IT | 10.10.1.32/28 | 255.255.255.240 | 10.10.1.33 - 10.10.1.46 | 10.10.1.47 |
| 60 | Guest | 10.10.0.192/27 | 255.255.255.224 | 10.10.0.193 - 10.10.0.222 | 10.10.0.223 |
| 70 | Servers | 10.10.0.224/27 | 255.255.255.224 | 10.10.0.225 - 10.10.0.254 | 10.10.0.255 |
| 80 | Management | 10.10.1.0/27 | 255.255.255.224 | 10.10.1.1 - 10.10.1.30 | 10.10.1.31 |
| 999 | Parking | N/A | N/A | N/A | N/A |

### 7.3 Addressing Conventions

The first usable IP address within each routed VLAN will be reserved for the virtual default gateway.

The second and third usable IP addresses will be reserved for the respective collapsed core switch interfaces.

VLAN 999 will not require an IP subnet or routing interface.

Unallocated address space will remain available for future infrastructure, routed transit networks, and organizational expansion.

## 8. Network Redundancy and Availability

### 8.1 Gateway Redundancy

Hot Standby Router Protocol (HSRP) is proposed to provide
default gateway redundancy between the two collapsed
core switches.

Each routed VLAN will utilize a shared virtual gateway
to maintain connectivity during a core switch failure.

### 8.2 Physical Link Redundancy

Each of the six proposed access switches will connect
to both collapsed core switches, resulting in twelve
redundant access-layer uplink connections.

### 8.3 Loop Prevention

Rapid PVST+ is proposed to prevent Layer 2 switching
loops while maintaining alternative network paths
during infrastructure failures.

### 8.4 Risk Mitigation

These redundancy measures support the mitigation of
R-002 (Core Switch Failure) and align with the
following NIST SP 800-53 controls:

- CP-2: Contingency Planning
- CP-8: Telecommunications Services
- CP-10: System Recovery and Reconstitution

Protocol support and failover functionality will be
verified during implementation and testing.

### 8.5 Server Infrastructure Redundancy

Two dedicated server access switches will be deployed
to reduce the impact of a single switch failure.

Redundant DHCP and DNS servers will be distributed
across separate server switches to maintain critical
network services during infrastructure failures.

Both server switches will maintain redundant uplink
connections to the collapsed core switches.

Individual non-redundant servers remain susceptible
to hardware and connectivity failures.

## 9. Simulation Scope

The ADS network will initially utilize a representative
simulation within Cisco Packet Tracer.

The simulation will maintain the proposed network
infrastructure while reducing the number of employee
and guest endpoints.

The underlying network design, IP addressing scheme,
and physical port capacity will accommodate the full
organizational requirements and anticipated 30% growth.

This approach reduces simulation complexity while
supporting functional testing of:

- VLAN segmentation
- Inter-VLAN routing
- DHCP and DNS services
- Access control lists
- Gateway redundancy
- Physical link redundancy
- Wireless guest isolation
- Secure remote administration
- Centralized logging

## 10. Hardware Selection and Validation

### 10.1 Collapsed Core Switch Selection

The originally proposed Cisco 3560-24PS switches
were replaced with Cisco 3650-24PS switches due to
limited Gigabit Ethernet port availability.

Preliminary hardware validation confirmed:

- Sufficient Gigabit Ethernet interface capacity
- Layer 3 routing command support
- HSRP command support
- Rapid PVST+ command support
- Extended ACL command support
- DHCP relay command support

This revision improves uplink bandwidth capacity
and supports future network expansion.

Functional validation will be performed during
implementation and testing.
