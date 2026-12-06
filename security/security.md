# 4.3 Security

## 4.3.1 Cyber Security Risk Assessment

The main security risks for the manufacturing company include unauthorized access to factory machinery, theft of engineering designs and financial records, ransomware and disruption to factory operations.

Risk assessment scale:
- Likelihood: 1–5
- Impact: 1–5
- Risk Score = Likelihood × Impact

| Asset | Threat | Vulnerability | Likelihood | Impact | Score |
|---|---|---|---|---|---|
| Factory machinery | Unauthorized control | Insufficient access restrictions | 4 | 5 | 20 |
| Local servers | Ransomware | Unpatched software | 4 | 5 | 20 |
| Engineering designs | Data theft | Excessive user permissions | 4 | 5 | 20 |
| Staff computers | Malware and phishing | Malicious emails and downloads | 4 | 4 | 16 |
| Wireless networks | Unauthorized access | Weak authentication | 3 | 4 | 12 |
| Core switch | Network failure | Single point of failure | 3 | 4 | 12 |
| Financial records | Data loss | Inadequate backups | 3 | 4 | 12 |
| IP security cameras | Unauthorized viewing | Default passwords | 3 | 3 | 9 |

The risk scores and vulnerabilities are estimated based on the proposed network design.

## 4.3.2 Recommended Security Controls

| Security Control | Implementation | Risk Addressed | Standard |
|---|---|---|---|
| Network segmentation | Configure firewall rules between office, factory and camera VLANs. | Unauthorized access to machinery | NIST PR.IR |
| Access control | Restrict access to engineering designs and financial records based on employee roles. | Data theft | NIST PR.AA |
| Regular patching | Update computers, servers and factory equipment where vendor-approved. | Malware and ransomware | ACSC Essential Eight |
| Multi-factor authentication | Require MFA for cloud email, administrative accounts and remote access. | Account compromise | ACSC Essential Eight |
| Regular backups | Perform daily encrypted backups of engineering designs and financial records. Keep an isolated backup copy. | Data loss and ransomware | ACSC Essential Eight |
| Network monitoring | Monitor firewall, switch and server activity for suspicious connections. | Unauthorized network activity | NIST DE.CM-01 |
| Wireless security | Implement WPA3-Enterprise where supported and isolate personal devices. | Unauthorized wireless access | NIST PR.AA |
| Application control | Allow only approved software to run on factory control computers. | Malware and machinery disruption | ACSC Essential Eight |
| Data encryption | Encrypt sensitive files stored on local office servers. | Exposure of confidential information | NIST PR.DS-01 |
| Power protection | Install a UPS for the core switch, firewall and local servers. | Network disruption | NIST PR.IR |

### Proposed Network Design Changes

- Add a dedicated server VLAN (192.168.40.0/24).
- Add a personal-device VLAN (192.168.50.0/24).
- Configure firewall rules restricting communication between subnets.
- Add an isolated backup storage system.
- Install an intrusion detection system (IDS).
- Install UPS units for critical network equipment.

### References

- [NIST Cybersecurity Framework 2.0](https://csrc.nist.gov/Projects/cybersecurity-framework/filters)
- [ACSC Essential Eight](https://www.cyber.gov.au/publication/essential-eight-explained)
- [ACSC Essential Eight Maturity Model](https://www.cyber.gov.au/publication/essential-eight-maturity-model)
