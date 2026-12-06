# Fitness Center Network Requirements

## Project Assumptions
- The fitness center operates from a single location.
- Member records and class bookings are stored on a local server.
- Staff and guests use separate wireless networks.
- Security cameras record continuously to an NVR.
- Payments are processed through a third-party cloud service.
- Member records are backed up daily.
- Only authorized personnel can access sensitive information.

## Functional Requirements
- Connect reception computers to the local server.
- Support membership management and class bookings.
- Provide separate staff and guest Wi-Fi.
- Enable cloud-based payment processing.
- Support security cameras and video recording.
- Support keycard-based member entry.
- Automate data backups.

## Non-Functional Requirements
- Performance: Minimum 1 Gbps wired connectivity.
- Availability: Reliable access during operating hours.
- Scalability: Support additional devices and users.
- Recoverability: Restore data following system failure.
- Maintainability: Allow centralized network administration.
- Privacy: Protect sensitive member information.

## Security Requirements
- Firewall-based traffic filtering.
- VLAN-based network segmentation.
- Guest network isolation.
- Role-based access control (RBAC).
- Data encryption at rest and in transit.
- Endpoint protection and regular security updates.
- Multi-factor authentication where supported.
- Encrypted off-site backups.
- Network monitoring and activity logging.

## Proposed Technology Stack

| Component | Technology |
|---|---|
| Network Architecture | Client-Server |
| Network Topology | Star |
| Router/Firewall | Business-grade firewall |
| Network Switch | Managed Gigabit PoE+ switch |
| Wireless Network | Wi-Fi 6, WPA3 |
| Cabling | Cat6 Ethernet |
| Workstations | Windows 11 Pro |
| Local Server | Windows Server |
| Database | Microsoft SQL Server Express |
| Authentication | Active Directory |
| Network Protocols | TCP/IP, DHCP, DNS, HTTPS |
| Network Segmentation | VLANs (802.1Q) |
| Surveillance | IP cameras and NVR |
| Access Control | RFID keycard system |
| Payment Processing | Cloud payment service |
| Backup | NAS and encrypted cloud storage |
| Network Monitoring | Zabbix |
| Power Protection | UPS |

*Technology selections and performance targets are proposed
design choices, subject to budget and operational requirements.*
