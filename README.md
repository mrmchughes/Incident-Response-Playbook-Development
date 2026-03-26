# Incident Response Playbook Development

Authored two enterprise-grade **incident response playbooks** for "Viva la 
Vita Online," an online retail organization, following **NIST SP 800-61r2**. 
Covers a rootkit compromise on a development server and an insider data 
exfiltration incident — both structured across the full IR lifecycle from 
preparation through post-incident review.

## Overview

Incident Response Playbooks supplement an organization's IR Plan by 
providing written, repeatable procedural guidance for specific threat 
scenarios. These documents are designed for use by a 7-member **CSIRT** 
and are tailored to the organization's existing security control stack — 
translating framework knowledge into actionable, role-specific guidance.

**Core concepts demonstrated:**
- Incident response lifecycle (NIST SP 800-61r2): Preparation →
  Identification → Containment → Eradication → Recovery →
  Post-Incident Activity
- MITRE ATT&CK technique mapping (5 techniques per scenario)
- Short-term containment activity diagrams (sequential workflow)
- CSIRT stakeholder coordination across 7 organizational roles
- Security control integration (SIEM, IPS, EDR, FDE, vuln management)
- Insider threat vs. external compromise response differentiation
- Evidence preservation and chain-of-custody procedures
- Legal, HR, and communications coordination in parallel with technical
  response

## Scenarios

### Scenario 8 — Rootkit Compromise (Development Server)

The Slapper Worm rootkit was discovered on a Linux development server, 
with potential compromise of internal code repositories and product 
development data. The date of last security scan and criticality of 
affected services were unknown at time of detection.

**Key response challenges:**
- Determining scope of compromise before containment disrupts evidence
- Isolating a development server without halting product development
  pipelines
- Distinguishing rootkit persistence mechanisms from legitimate system
  processes
- Coordinating forensic preservation with business continuity needs

**Selected MITRE ATT&CK techniques:**
`T1014` `T1059` `T1543` `T1070` `T1105`

---

### Scenario 11 — Insider Data Exfiltration

An employee uploaded customer order histories and personal information 
to cloud storage and a removable flash drive during their notice period. 
No prior suspicion or incidents involving the employee were on record.

**Key response challenges:**
- Balancing HR/legal constraints against technical investigation urgency
- Reconstructing a complete timeline of data access and transfer
- Determining what customer PII was exposed and breach notification
  obligations
- Preventing further exfiltration while preserving employment law
  compliance

**Selected MITRE ATT&CK techniques:**
`T1078` `T1052` `T1567` `T1213` `T1048`

## Organization Security Stack

Playbooks are written specifically around the following controls at 
"Viva la Vita Online":

| Layer | Control |
|---|---|
| SIEM | IBM QRadar 7.5 |
| IPS | Suricata 6.0.15 |
| Endpoint Protection | Symantec EP Client 14.3 (Windows) |
| Email Gateway | Symantec Mail Security for Exchange 7.10 |
| Perimeter Firewall | Fortinet FortiGate 7.4 |
| Full Disk Encryption | BitLocker (Windows 10/11) |
| Vulnerability Management | Tenable Nessus 10.6 |

## CSIRT Roles

Each playbook assigns explicit responsibilities across all 7 roles:

1. Incident Response Manager
2. IT Security Analyst
3. Network and Systems Engineer
4. Application and E-commerce Specialist
5. Legal and Compliance Advisor
6. Communications and Public Relations Coordinator
7. Human Resources Representative

## Playbook Structure (per NIST SP 800-61r2)

Each playbook follows this structure:
```
1. Introduction
   - Incident type scope
   - Assumptions
   - Audience

2. Preparation
   - Tools and resources
   - Communication channels

3. Identification
   - Detection methods (mapped to QRadar, Suricata, SEP)
   - MITRE ATT&CK techniques (5 per scenario)
   - Reporting mechanisms
   - Initial assessment procedure

4. Containment
   - Short-term containment strategy
     └── Activity diagram (sequential workflow)
   - Long-term containment measures

5. Eradication
   - Root cause analysis guidelines
   - Eradication procedures

6. Recovery
   - System restoration process
   - Validation checks
   - Ongoing monitoring

7. Post-Incident Activity
   - Lessons learned session
   - Incident report format
```

## Files
```
.
├── playbook-scenario8-rootkit.pdf
├── playbook-scenario11-insider-exfiltration.pdf
└── README.md
```

## Course Context

Completed as part of **CY 5130 — Computer System Security**  
Northeastern University, Khoury College of Computer Sciences  
MSCY Align Program
