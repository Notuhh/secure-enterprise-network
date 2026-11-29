# Business Requirements Document

## Document Information

| Field | Details |
| --- | --- |
| Organization | Apex Distribution Solutions (ADS) |
| Project | Secure Enterprise Network Infrastructure |
| Project ID | NET-001 |
| Document ID | ADS-BRD-001 |
| Version | 1.0 |
| Author | Mason Wilson |
| Date | November 29, 2026 |
| Status | Draft |
| Classification | Public - Educational Simulation |

## 1. Business Background

Apex Distribution Solutions is a fictional regional distribution company operating a warehouse and corporate office within a single facility. The organization employs approximately 85 individuals and regularly accommodates external visitors.

The existing network lacks proper segmentation, centralized management, adequate security controls, and formal cybersecurity policies. These deficiencies introduce risks to financial information, customer records, inventory management systems, and daily business operations.

Management has requested the design and implementation of a secure, reliable, and scalable network infrastructure aligned with recognized cybersecurity frameworks and industry best practices.

## 2. Project Objectives

- Design and implement a secure enterprise network.
- Protect sensitive company information.
- Maintain the confidentiality, integrity, and availability of company resources.
- Prevent unauthorized access to internal systems.
- Accommodate future organizational growth.
- Align network security practices with established cybersecurity frameworks.
- Establish procedures for detecting, responding to, and recovering from security incidents.

## 3. Department Requirements

| Department | Devices | Primary Function |
| --- | ---: | --- |
| Administration | 10 | Business management |
| Finance | 10 | Financial records and payroll |
| Operations | 35 | Warehouse and inventory management |
| Sales | 25 | Customer and account management |
| Information Technology | 5 | Infrastructure administration |
| Guest Network | 15 | Visitor connectivity |
| **Total** | **100** | |

Each department must have sufficient network capacity to accommodate its current requirements and at least 30% future growth.

## 4. Cybersecurity Frameworks and Standards

### 4.1 NIST Cybersecurity Framework 2.0

The project shall address relevant outcomes associated with the six core functions of the NIST Cybersecurity Framework.

| Function | Project Application |
| --- | --- |
| Govern | Security policies, responsibilities, and risk management objectives |
| Identify | Asset inventory, vulnerabilities, threats, and business risks |
| Protect | Network segmentation, access controls, and infrastructure hardening |
| Detect | Centralized logging and identification of suspicious activity |
| Respond | Incident containment and response procedures |
| Recover | Configuration backups, redundancy, and service restoration |

### 4.2 NIST SP 800-53 Revision 5

The project shall reference applicable security controls, including:

| Control | Description |
| --- | --- |
| AC-3 | Access Enforcement |
| AC-4 | Information Flow Enforcement |
| AC-6 | Least Privilege |
| AC-17 | Remote Access |
| AU-2 | Event Logging |
| AU-6 | Audit Record Review, Analysis, and Reporting |
| CM-2 | Baseline Configuration |
| CM-6 | Configuration Settings |
| CM-7 | Least Functionality |
| CM-8 | System Component Inventory |
| CP-9 | System Backup |
| CP-10 | System Recovery and Reconstitution |
| IR-4 | Incident Handling |
| RA-3 | Risk Assessment |
| SC-7 | Boundary Protection |
| SC-8 | Transmission Confidentiality and Integrity |

### 4.3 CIS Controls v8.1

Applicable CIS Controls include:

- Control 1: Inventory and Control of Enterprise Assets
- Control 3: Data Protection
- Control 4: Secure Configuration of Enterprise Assets and Software
- Control 6: Access Control Management
- Control 8: Audit Log Management
- Control 11: Data Recovery
- Control 12: Network Infrastructure Management
- Control 13: Network Monitoring and Defense
- Control 17: Incident Response Management

### 4.4 Cisco Technical Documentation

Official Cisco documentation shall be referenced when designing, configuring, securing, and troubleshooting network infrastructure.

## 5. Functional Requirements

| ID | Requirement |
| --- | --- |
| FR-01 | Each department must have a dedicated network segment. |
| FR-02 | Employee devices must automatically receive IP addresses. |
| FR-03 | Authorized departments must be able to communicate with one another. |
| FR-04 | Employees and guests must have access to simulated external internet services. |
| FR-05 | Internal servers must reside within a dedicated network segment. |
| FR-06 | Internal resources must be accessible through DNS. |
| FR-07 | Authorized IT personnel must be able to remotely administer network infrastructure. |

## 6. Security Requirements

| ID | Requirement | NIST Reference |
| --- | --- | --- |
| SR-01 | Unauthorized departments must not access Finance network resources. | AC-3, AC-4 |
| SR-02 | Guest devices must not access internal company resources. | SC-7 |
| SR-03 | Only authorized IT devices may remotely administer networking equipment. | AC-6, AC-17 |
| SR-04 | Remote administration must use encrypted communication. | SC-8, AC-17 |
| SR-05 | Unused switch ports must be disabled. | CM-7 |
| SR-06 | Employee access ports must implement controls against unauthorized device connections. | AC-3 |
| SR-07 | Network infrastructure must support centralized event logging. | AU-2, AU-6 |
| SR-08 | Network infrastructure must follow documented secure configuration standards. | CM-2, CM-6 |
| SR-09 | Network device configurations must be backed up. | CP-9 |
| SR-10 | External network traffic must be subject to appropriate security restrictions. | SC-7 |
| SR-11 | Security permissions must follow the principle of least privilege. | AC-6 |

## 7. Risk Management Requirements

A preliminary cybersecurity risk assessment must be conducted before network implementation.

The assessment must identify:

- Critical business assets
- Potential cybersecurity threats
- Existing and potential vulnerabilities
- Threat likelihood
- Potential business impact
- Overall risk severity
- Recommended mitigation strategies
- Residual risk following implementation

Identified risks and mitigation strategies must be documented in a risk register.

**Framework References:** NIST CSF Govern and Identify; NIST SP 800-53 RA-3.

## 8. Incident Response Requirements

Incident response procedures must address the following scenarios:

- An unauthorized device connects to the corporate network.
- A guest device attempts to access internal company resources.
- An unauthorized employee attempts to access restricted financial resources.
- A critical network device or connection experiences a failure.
- An unauthorized device attempts to remotely administer network equipment.

Each scenario must document:

- Detection method
- Potential business impact
- Containment procedure
- Recovery procedure
- Lessons learned

**Framework References:** NIST CSF Detect, Respond, and Recover; NIST SP 800-53 IR-4.

## 9. Nonfunctional Requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Scalability | Accommodate at least 30% departmental growth. |
| NFR-02 | Availability | Incorporate redundancy for critical connections where practical. |
| NFR-03 | Maintainability | Establish consistent device naming conventions. |
| NFR-04 | Documentation | Document network architecture, configurations, policies, and addressing schemes. |
| NFR-05 | Recoverability | Restore network configurations following a simulated failure. |
| NFR-06 | Traceability | Map implemented security controls to applicable requirements and cybersecurity standards. |

## 10. Project Deliverables

- [ ] Business requirements document
- [ ] Logical and physical network topology
- [ ] Network equipment and asset inventory
- [ ] IP addressing and subnetting plan
- [ ] VLAN assignment table
- [ ] Cybersecurity risk assessment
- [ ] Risk register
- [ ] Network security policy
- [ ] Cisco Packet Tracer simulation
- [ ] Network device configuration files
- [ ] Security control mapping matrix
- [ ] Incident response plan
- [ ] Configuration backup and recovery procedures
- [ ] Testing and validation report
- [ ] Final project documentation

## 11. Testing and Validation

Each applicable business and security requirement must be validated through documented testing.

Testing documentation must include:

- Test identification number
- Associated business requirement
- Associated security control
- Test objective
- Testing procedure
- Expected result
- Actual result
- Pass or fail status
- Supporting evidence
- Remediation, if necessary

## 12. Acceptance Criteria

The project will be considered complete when:

- All mandatory functional requirements have been implemented and tested.
- All applicable security requirements have been implemented and tested.
- Unauthorized network access is appropriately restricted.
- Network connectivity and availability have been validated.
- Cybersecurity risks and mitigation strategies have been documented.
- Security controls have been mapped to applicable industry standards.
- Incident response and recovery procedures have been documented.
- All project deliverables are available within the repository.

## 13. Project Limitations

This project is conducted within a simulated Cisco Packet Tracer environment. Limitations associated with device functionality, monitoring, security controls, and infrastructure simulation will be documented throughout development.

The project demonstrates alignment with selected cybersecurity framework outcomes and security controls rather than formal regulatory compliance or certification.

## 14. References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [NIST SP 800-53 Revision 5](https://doi.org/10.6028/NIST.SP.800-53r5)
- [CIS Controls v8.1](https://www.cisecurity.org/controls)
- [Cisco Technical Documentation](https://www.cisco.com/c/en/us/support/index.html)

## 15. Revision History

| Version | Date | Description |
| --- | --- | --- |
| 1.0 | November 29, 2026 | Initial business requirements document |

