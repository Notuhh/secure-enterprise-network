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
