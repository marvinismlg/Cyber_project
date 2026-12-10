# Manufacturing Company Network Project

## Repository Navigation

- [Network diagram](completed_network_Design.png)
- [Network design summary](network_design_summary.md) and [design choices](network_and_design/design_choices.txt)
- [Security assessment and controls](security/security.md)
- [Equipment requirements](Assumptions%20and%20Requirements)
- [Cloud backup service notes](Cloud%20Service.md)
- [Three approaches](Three%20approaches.md)
- [Project requirements](project_requirements.md) (currently describes a fitness center)

## Project Specification

The manufacturing company operates across an office building and a factory building. Office employees use wired and wireless devices to access engineering designs, financial records, and business applications. Factory devices support production and machinery control, while IP security cameras monitor both buildings. Local servers in the office store sensitive business data and camera footage, while the company’s website and email are hosted in the cloud.

Each building has a network switch and wireless access point connected to a central switch, router, and firewall. Separate subnets serve office devices, factory equipment, and security cameras. Communication between these networks should be restricted to authorized services. The design aims to support reliable operations, protect sensitive information, and accommodate future growth.

## Recommended Diagram and Design Improvements

- **Show VLAN IDs and subnet ranges:** Clearly label the office, factory, and camera networks, along with their gateways.
- **Add a dedicated server VLAN:** Use the proposed 192.168.40.0/24 subnet to separate sensitive servers from employee devices.
- **Add a personal-device VLAN:** Use the proposed 192.168.50.0/24 subnet for personal devices, with internet access only.
- **Clarify traffic enforcement:** Show where traffic between VLANs is filtered. Separate subnets alone do not prevent unauthorized access.
- **Show backup storage:** Add an isolated backup system and an encrypted off-site copy, with a documented restoration process.
- **Show monitoring and power protection:** Mark the IDS monitoring point and UPS protection for the firewall, central switch, and servers.
- **Address the central switch failure risk:** Consider a redundant switch and backup links as a future improvement; a UPS alone does not protect against hardware failure.

## Future Project Additions

- Build a network simulation to test permitted and blocked connections between VLANs.
- Create an incident-response plan covering ransomware, unauthorized machinery access, and network outages.
- Document backup restoration tests and acceptable recovery times for essential services.
