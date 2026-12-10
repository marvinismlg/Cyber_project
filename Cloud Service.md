# Cloud Backup Services

[Back to project overview](README.md) | [Backup approaches](Three%20approaches.md)

## Purpose and Project Context

The manufacturing company stores engineering designs, financial records, and camera footage on local office servers. Its website and email are hosted in the cloud, as described in the [project overview](README.md).

This comparison focuses on a proposed cloud backup server. It supports the README's planned encrypted off-site backup copy alongside isolated local backup storage. Website and email hosting are outside the scope of these estimates.

## Proposed Server Configuration

| Component | Proposed specification | Rationale and validation needed |
|---|---|---|
| Operating system | Linux / Ubuntu | Proposed platform for administering the backup server. Security depends on configuration, updates, and access controls; Ubuntu is not automatically the most secure option. |
| Compute | 2 vCPUs | Starting allocation for backup tasks. A vCPU is a virtual processing resource, so 2 vCPUs should not be treated as a guaranteed equivalent to one physical CPU. Validate performance during backup and restore tests. |
| Memory | 8 GiB RAM | Starting allocation for the backup workload. Confirm against the backup software, concurrent jobs, and encryption workload rather than general office usage. |
| Backup storage | 1 TB SSD | Proposed capacity and storage type. SSD performance can benefit backup processing, but transfer speed also depends on network bandwidth. Validate capacity against data volume, retention, and growth, particularly camera footage. |
| Location | Virginia | Chosen for proximity to Baltimore. Confirm the actual provider region and measured connection performance before deployment. |

These specifications are proposed design choices, not results from a deployed or tested system.

## Recorded Cost Comparison

The following annual estimates come from the existing project notes and linked estimates. Monthly equivalents are calculated by dividing the annual total by 12; they are not separately verified quotes.

| Provider | Annual estimate (USD) | Monthly equivalent (USD) | Supporting estimate |
|---|---:|---:|---|
| Microsoft Azure | $1,762.56 | $146.88 | [Azure estimate spreadsheet](https://github.com/user-attachments/files/36130264/ExportedEstimate.xlsx) |
| Amazon Web Services (AWS) | $1,742.64 | $145.22 | [AWS estimate PDF](https://github.com/user-attachments/files/36130530/6136c308-ff9e-4470-aef0-391a46d60101.pdf) |

AWS is $19.92 less per year, or $1.66 per month, in the recorded estimates. This small difference does not establish which provider offers the better complete backup solution. Confirm that both estimates cover equivalent compute, storage, region, and usage assumptions.

### Microsoft Azure Estimate

![Microsoft Azure pricing estimate](https://github.com/user-attachments/assets/e670f697-e3e3-4ea0-a055-0c5f060bc4da)

[Download the original Azure estimate (.xlsx)](https://github.com/user-attachments/files/36130264/ExportedEstimate.xlsx)

### AWS Estimate

![AWS pricing estimate](https://github.com/user-attachments/assets/bcb05a89-3fbe-438d-b0e5-c291dcaeff92)

[Download the original AWS estimate (.pdf)](https://github.com/user-attachments/files/36130530/6136c308-ff9e-4470-aef0-391a46d60101.pdf)

## Backup Design Requirements

To align with the README, the proposed solution should:

- Maintain an isolated local backup and an encrypted off-site copy.
- Restrict backup access to authorized accounts and services.
- Document how encryption keys and backup credentials will be recovered when needed.
- Define the backup schedule, retention period, and acceptable data loss.
- Document and test restoration steps, including acceptable recovery times for essential services.

A cloud server and attached storage alone do not establish a complete backup process. Backup software, access restrictions, retention, and restoration testing still need to be specified.

## Items to Confirm Before Selection

| Item | Outstanding decision |
|---|---|
| Data coverage | Decide which business files and camera footage are included in the off-site copy. |
| Capacity | Check whether 1 TB accommodates the selected data and retained backup versions. |
| Estimate scope | Confirm whether transfer, recovery downloads, backup software, snapshots, support, and taxes are included. |
| Performance | Test whether the proposed CPU, memory, storage, and connection meet backup and recovery requirements. |
| Recovery | Record restoration procedures, test results, and acceptable recovery times. |
| Provider selection | Select a provider after validating equivalent configurations and the complete cost. |

**Status:** AWS and Azure are being compared. The existing notes do not record a final provider selection.
