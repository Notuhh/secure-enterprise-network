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
