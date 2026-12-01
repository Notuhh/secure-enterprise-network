## 4. Risk Assessment Methodology

The ADS risk assessment follows a semi-quantitative approach informed by NIST SP 800-30 Rev. 1, Chapter 3.

The methodology consists of four stages: preparation, assessment, communication, and maintenance.

### 4.1 Prepare for the Risk Assessment

Reference: NIST SP 800-30 Rev. 1, Section 3.1.

The preparation stage establishes the foundation for conducting the risk assessment.

- Define the purpose and scope of the assessment.
- Identify assumptions and constraints.
- Identify relevant sources of information.
- Establish the risk assessment methodology and scoring system.

#### Assumptions

- ADS operates a single facility containing warehouse and office environments.
- Employees require network access based on departmental responsibilities.
- Guest devices are considered untrusted.
- The network infrastructure is in the planning and design phase.

#### Constraints

- Network infrastructure will be implemented using Cisco Packet Tracer.
- The assessment is based on a fictional organization.
- Historical security incident data is unavailable.
- Certain enterprise security technologies may not be supported by the simulation environment.

#### Information Sources

- ADS Business Requirements Document (ADS-BRD-001)
- NIST SP 800-30 Rev. 1
- NIST SP 800-53 Rev. 5
- NIST Cybersecurity Framework 2.0
- CIS Controls v8.1
- Cisco technical documentation

### 4.2 Conduct the Risk Assessment

Reference: NIST SP 800-30 Rev. 1, Section 3.2.

The assessment stage consists of the following activities:

1. Identify relevant organizational assets.
2. Identify potential threat sources.
3. Identify potential threat events.
4. Identify vulnerabilities and predisposing conditions.
5. Determine the likelihood of occurrence and resulting harm.
6. Determine the potential adverse impact.
7. Determine and prioritize risk.

#### Likelihood Scale

| Score | Likelihood |
|---|---|
| 1 | Rare |
| 2 | Unlikely |
| 3 | Possible |
| 4 | Likely |
| 5 | Almost Certain |

#### Impact Scale

| Score | Impact |
|---|---|
| 1 | Negligible |
| 2 | Minor |
| 3 | Moderate |
| 4 | Major |
| 5 | Severe |

#### Risk Calculation

Risk Score = Likelihood × Impact

#### Risk Classification

| Score | Risk Level |
|---|---|
| 1-4 | Low |
| 5-11 | Moderate |
| 12-19 | High |
| 20-25 | Critical |

The risk scoring matrix and classification thresholds are defined specifically for Apex Distribution Solutions (ADS). Although informed by NIST SP 800-30 Rev. 1, these numerical scales and thresholds represent an organization-specific risk assessment methodology rather than mandatory NIST requirements.

Risk scores represent relative estimates rather than precise measurements of risk.

### 4.3 Communicate and Share Risk Assessment Information

Reference: NIST SP 800-30 Rev. 1, Section 3.3.

Risk assessment findings will be documented in the ADS risk register and made available to relevant simulated organizational stakeholders.

Documentation will include:

- Identified risks and affected assets.
- Threat sources and threat events.
- Vulnerabilities and predisposing conditions.
- Likelihood, impact, and initial risk ratings.
- Recommended security controls.
- Proposed risk responses.
- Estimated residual risk.

Assessment findings will support network design and security control selection.

### 4.4 Maintain the Risk Assessment

Reference: NIST SP 800-30 Rev. 1, Section 3.4.

The risk assessment will be reviewed and updated throughout the network development lifecycle.

Reassessment will occur when:

- Network architecture changes.
- New vulnerabilities or threats are identified.
- Security controls are implemented or modified.
- Security testing identifies weaknesses.
- Business or operational requirements change.

Residual risk will be reassessed following security control implementation and validation.

### 4.5 Risk Response

Risk assessment findings will inform the selection of appropriate risk responses, including:

- Risk mitigation
- Risk acceptance
- Risk transfer
- Risk avoidance

Proposed risk responses will be documented in the risk register.

Risk response decisions are considered part of the broader risk management process.

### Methodology Reference

[NIST SP 800-30 Rev. 1 - Guide for Conducting Risk Assessments](https://doi.org/10.6028/NIST.SP.800-30r1)

## Risk Assessment Deliverables

The initial risk assessment has been documented in the [ADS Risk Register](./ADS-Risk-Register.xlsx).

The workbook contains four worksheets:

- **Risk Register:** Ten identified risk scenarios, including initial risk ratings, proposed mitigations, NIST control references, and projected residual risk ratings.
- **Asset Inventory:** Fifteen identified assets evaluated according to confidentiality, integrity, and availability.
- **Risk Matrix:** The ADS risk scoring methodology, severity classifications, and likelihood and impact definitions.
- **Revision History:** Documentation of changes made throughout the risk assessment lifecycle.

## Risk Assessment Results

| Risk Level | Initial Risk | Projected Residual Risk |
|---|---:|---:|
| Critical | 0 | 0 |
| High | 7 | 0 |
| Moderate | 3 | 6 |
| Low | 0 | 4 |
| **Total** | **10** | **10** |

The proposed mitigations will inform the enterprise network design and security control implementation.

Residual risk ratings remain estimates until the proposed controls have been implemented and validated through testing. The risk assessment will be maintained throughout the project lifecycle.

## Assessment Status

The initial risk assessment is complete for the planning phase. Proposed mitigations and NIST control mappings remain subject to review, implementation, and validation.

Additional risks may be identified and documented as the enterprise network project progresses.


