# Three Backup Approaches

[Back to project overview](README.md) | [Cloud service comparison](Cloud%20Service.md)

This document organizes the three backup approaches shown in the original slides: local backup only, cloud backup with encryption before upload, and cloud backup without encryption before upload. The original slides are preserved below.

## Comparison at a Glance

| Approach | Main advantages | Main limitations |
|---|---|---|
| Local backup only | Direct control and less dependence on external services; potentially lower recurring costs | Local hardware can fail, be lost, or be compromised; access and maintenance may be less convenient |
| Cloud backup with encryption before upload | Remote access to stored backups, additional backup copies, and protection of data confidentiality | Recurring costs, dependence on external services, and responsibility for protecting and recovering encryption keys |
| Cloud backup without encryption before upload | Simpler upload workflow and less local encryption processing | No customer-applied encryption layer before upload; protection depends on the remaining controls |

## 1. Local Backup Only

Backups are stored locally rather than uploaded to a cloud service.

### Advantages

- Reduces dependence on another company's servers and services.
- May have lower recurring costs, depending on equipment and maintenance needs.
- Keeps backup storage under the company's direct control.

### Disadvantages

- Can be less convenient to access and manage.
- Backup hardware can fail, be damaged, or be lost.
- Local storage is still vulnerable to unauthorized access and malware. Being local does not make a backup immune to breaches.

### Original Slide

![Original slide: advantages and disadvantages of local backup only](https://github.com/user-attachments/assets/c540f330-33ab-4cad-9600-74b8cc54ead3)

## 2. Cloud Backup with Encryption Before Upload

Data is encrypted before it is sent to the cloud. Authorized users need the appropriate decryption keys to restore readable data.

### Advantages

- Provides convenient remote access to stored backups.
- Adds protection against disclosure if stored backup data is accessed without authorization.
- Supports maintaining multiple backup copies or versions when the backup process is configured to do so.

### Disadvantages

- Depends on external services and network connectivity.
- Introduces recurring storage and service costs.
- Encryption is not a complete security guarantee. Weak implementation or compromised keys can expose data, while lost keys can prevent recovery.

### Original Slide

![Original slide: advantages and disadvantages of cloud backup with encryption before upload](https://github.com/user-attachments/assets/9bbbaa9a-ce2e-4012-a948-f3724573cc77)

## 3. Cloud Backup Without Encryption Before Upload

Data is uploaded without a separate encryption step performed by the company beforehand. This does not necessarily mean that transport encryption or provider-side encryption is absent.

### Advantages

- Offers a simpler access and upload workflow.
- Avoids local processing for a separate encryption step. Any upload-speed improvement depends on the workload and connection.

### Disadvantages

- Lacks the additional confidentiality protection provided by encryption before upload.
- Unauthorized access could expose readable data, depending on provider-side protections and access controls.
- Does not, by itself, demonstrate that the README's encrypted off-site backup requirement has been met.

### Original Slide

![Original slide: advantages and disadvantages of cloud backup without encryption](https://github.com/user-attachments/assets/94bc46f6-df45-4324-adba-3b893b670ab9)

## Connection to the Manufacturing Project

The [README](README.md) proposes isolated local backup storage together with an encrypted off-site copy and a documented restoration process. This combines local backup storage with an encrypted cloud backup approach rather than relying only on local storage.

The [cloud service comparison](Cloud%20Service.md) records the proposed server configuration and AWS and Azure estimates. Implementation and restoration testing remain future project work.

*The summaries qualify absolute claims in the original slides: local storage can be breached, encryption does not prevent every type of compromise, and skipping encryption does not guarantee faster uploads.*
