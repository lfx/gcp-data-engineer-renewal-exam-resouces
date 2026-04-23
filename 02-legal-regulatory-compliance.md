# Legal and Regulatory Compliance (GDPR, HIPAA, CCPA, Data Residency)

## Executive Summary

Google Cloud provides a comprehensive compliance framework supporting dozens of regulatory regimes, including GDPR, HIPAA, CCPA, FedRAMP, PCI DSS, and various national data residency laws. Compliance on GCP is a **shared responsibility**: Google secures the infrastructure and earns certifications (ISO 27001, SOC 2, etc.), while customers are responsible for configuring their workloads, data handling, and access controls to meet specific regulations. The key GCP tools for regulatory compliance are **Assured Workloads** (automated compliance controls), **VPC Service Controls** (data exfiltration prevention), **Sensitive Data Protection** (PII detection and de-identification), **Cloud KMS/EKM** (encryption key management), **Access Transparency/Approval** (visibility and control over Google personnel access), and **Audit Manager** (compliance assessment and reporting).

For the Professional Data Engineer exam, you must understand: which regulations apply to which scenarios, the shared responsibility model, which GCP products/features map to specific compliance requirements, and the distinction between certifications Google holds vs. controls customers must implement.

---

## Architecture

### Shared Responsibility Model

```
+------------------------------------------------------------------+
|                    CUSTOMER RESPONSIBILITY                        |
|  - Data classification and handling                              |
|  - IAM configuration (least privilege)                           |
|  - Application-level security                                    |
|  - Compliance configuration (Assured Workloads, VPC-SC, etc.)   |
|  - Data de-identification and masking                            |
|  - Consent management (GDPR, CCPA)                              |
|  - Incident response procedures                                 |
+------------------------------------------------------------------+
|                    SHARED RESPONSIBILITY                          |
|  - Encryption (Google provides default; customer can use CMEK)  |
|  - Network security (Google provides infrastructure; customer    |
|    configures VPC, firewall rules, VPC-SC)                      |
|  - Monitoring and logging (Google provides tools; customer       |
|    must enable and configure)                                    |
+------------------------------------------------------------------+
|                    GOOGLE RESPONSIBILITY                          |
|  - Physical security of data centers                            |
|  - Hardware and infrastructure security                          |
|  - Default encryption at rest and in transit                     |
|  - Platform certifications (ISO, SOC, FedRAMP, etc.)            |
|  - Infrastructure compliance controls                            |
+------------------------------------------------------------------+
```

### Compliance Architecture on GCP

```
Organization Level
  |
  +-- Assured Workloads Folder (compliance regime)
  |     |
  |     +-- Organization Policies (auto-configured)
  |     |     - Resource location constraints
  |     |     - CMEK requirements
  |     |     - Service restrictions
  |     |
  |     +-- Personnel Access Controls
  |     |     - Access Approval
  |     |     - Access Transparency
  |     |     - Key Access Justifications
  |     |
  |     +-- Project(s) with compliant workloads
  |           |
  |           +-- VPC Service Controls perimeter
  |           +-- CMEK-encrypted resources
  |           +-- Cloud Audit Logs
  |           +-- Security Command Center
  |
  +-- Sensitive Data Protection
  |     - Scan, classify, de-identify PII across services
  |
  +-- Audit Manager
        - Compliance assessments against frameworks
        - Evidence collection for audits
        - Compliance document downloads
```

---

## Key Regulations and GCP Compliance Mapping

### GDPR (General Data Protection Regulation)

**Scope**: EU/EEA data subjects' personal data, regardless of where the processor is located.

| GDPR Requirement | GCP Feature/Control |
|---|---|
| **Data residency (Art. 44-49)** | Region selection, `gcp.resourceLocations` org policy, Assured Workloads EU Data Boundary |
| **Right to erasure (Art. 17)** | Data deletion APIs, crypto-shredding via CMEK key destruction |
| **Data minimization (Art. 5)** | Sensitive Data Protection (de-identification, masking, tokenization) |
| **Encryption (Art. 32)** | Default encryption at rest/in transit, CMEK, Cloud EKM, Confidential Computing |
| **Access controls (Art. 25, 32)** | IAM, VPC Service Controls, Access Context Manager |
| **Data processing agreement** | Google Cloud Data Processing Addendum (DPA) -- automatically included |
| **Breach notification (Art. 33-34)** | Security Command Center, Cloud Audit Logs, incident notifications |
| **Data portability (Art. 20)** | BigQuery export, Cloud Storage transfer, Dataflow pipelines |
| **Record of processing (Art. 30)** | Cloud Audit Logs, Access Transparency logs |
| **DPO and governance** | Customer responsibility; GCP provides tooling for monitoring |
| **Lawful basis for processing** | Customer responsibility (consent management) |

**Key GCP GDPR Resources:**
- Google Cloud DPA automatically covers GDPR requirements for data processing.
- EU Data Boundary in Assured Workloads restricts data and personnel access to the EU.
- Sensitive Data Protection has built-in infoType detectors for EU-specific PII (e.g., EU passport numbers, national IDs).

### HIPAA (Health Insurance Portability and Accountability Act)

**Scope**: US healthcare entities handling Protected Health Information (PHI) / electronic PHI (ePHI).

| HIPAA Requirement | GCP Feature/Control |
|---|---|
| **Business Associate Agreement (BAA)** | Google Cloud BAA -- must be reviewed and accepted; covers specific services |
| **PHI encryption** | Default encryption + CMEK for additional control |
| **Access controls** | IAM with least privilege, MFA enforcement |
| **Audit controls** | Cloud Audit Logs (admin + data access), Access Transparency |
| **Data integrity** | Checksums, versioning in Cloud Storage |
| **Transmission security** | TLS encryption in transit (default) |
| **Data de-identification** | Sensitive Data Protection, Cloud Healthcare API de-identification |
| **Physical safeguards** | Google's data center security (covered by BAA) |

**Critical HIPAA Details for the Exam:**
- **Not all GCP services are covered by the BAA.** Only services listed as "HIPAA Covered" can be used with PHI. Check the [HIPAA Covered Products](https://cloud.google.com/security/compliance/hipaa#covered-products) page.
- The customer must **review and accept** the BAA. It is not automatic.
- **Cloud Healthcare API** is specifically designed for HIPAA-compliant healthcare data (FHIR, DICOM, HL7v2). It is covered under the BAA.
- Compliance is a **shared responsibility**: Google's BAA covers infrastructure; you must configure services properly.

### CCPA (California Consumer Privacy Act)

**Scope**: California residents' personal information, businesses meeting revenue/data thresholds.

| CCPA Requirement | GCP Feature/Control |
|---|---|
| **Right to know** | Data cataloging (Dataplex/Knowledge Catalog), Cloud Audit Logs |
| **Right to delete** | Data deletion APIs, lifecycle management, crypto-shredding |
| **Right to opt-out of sale** | Customer application-level responsibility |
| **Data security** | IAM, encryption, VPC-SC, Sensitive Data Protection |
| **Data inventory** | Cloud Asset Inventory, Dataplex Catalog |

**Key Points:**
- CCPA is largely a customer responsibility in terms of data handling logic.
- GCP provides the **tools** (data classification, deletion, security), but the **compliance obligation** is on the customer.
- Google's DPA covers Google's processing of personal information.

### FedRAMP (Federal Risk and Authorization Management Program)

**Scope**: US federal government cloud computing; Google Cloud has FedRAMP Moderate and High authorization.

| FedRAMP Level | GCP Support |
|---|---|
| **FedRAMP Moderate** | Supported through Assured Workloads control packages |
| **FedRAMP High** | Supported through Assured Workloads with stricter controls |

- Assured Workloads automatically configures: personnel background checks, US-only data residency, FIPS 140-2 compliant encryption, US-based support personnel.
- Many GCP services are FedRAMP authorized. Check the Compliance resource center.

### PCI DSS (Payment Card Industry Data Security Standard)

**Scope**: Organizations handling credit card data (cardholder data environment).

- Google Cloud is certified as a **Level 1 Service Provider** under PCI DSS.
- The [Shared Responsibility Matrix](https://services.google.com/fh/files/misc/gcp_pci_dss_v4_responsibility_matrix.pdf) defines Google vs. customer obligations.
- **Requirement 3.5** (securing PAN): Google provides encryption at rest but does NOT automatically perform tokenization or hashing. Customers must implement these.
- Use VPC Service Controls, IAM, Cloud Audit Logs, and Sensitive Data Protection for PCI compliance.

---

## Tradeoffs

### Compliance Strictness vs. Service Availability

| Compliance Level | Services Available | Flexibility |
|---|---|---|
| **No compliance controls** | All GCP services | Maximum |
| **Basic org policies** | All GCP services (with location restrictions) | High |
| **Assured Workloads (regional)** | Subset of supported services | Moderate |
| **Assured Workloads (regulatory)** | Smaller subset, stricter controls | Limited |
| **Sovereign Controls** | Most restricted subset | Minimal |
| **Distributed Cloud air-gapped** | Custom service portfolio | Most limited |

### Key Tradeoffs

1. **Compliance automation vs. flexibility**: Assured Workloads automates controls but restricts which services and regions you can use. Not all GCP services are supported in every control package.

2. **CMEK vs. default encryption**: CMEK gives compliance auditors proof of customer key ownership, but adds operational complexity (key rotation, key availability = data availability).

3. **Access Approval vs. support speed**: Requiring approval before Google personnel access data increases sovereignty but may slow support incident resolution.

4. **De-identification vs. data utility**: Aggressive de-identification (for GDPR/HIPAA) reduces risk but may reduce the analytical value of data.

5. **Multi-regulation compliance**: Serving customers across multiple jurisdictions (EU + US + APAC) may require separate deployments per regulation, increasing cost and complexity.

---

## Pricing & Cost Optimization

### Compliance-Related Costs

| Feature | Pricing |
|---|---|
| **Assured Workloads** | Free tier (regional data boundaries) and Premium tier (regulatory boundaries, sovereign controls). Premium pricing applies per control package. |
| **CMEK (Cloud KMS)** | Per key version + per cryptographic operation. HSM keys cost more than software keys. EKM keys depend on the external provider. |
| **VPC Service Controls** | No additional charge for VPC-SC itself. Costs arise from architecture changes (e.g., private endpoints). |
| **Sensitive Data Protection** | Per-GB scanned for inspection/de-identification. Costs can be significant for large datasets. |
| **Access Transparency** | Included with Premium/Enterprise support tiers. |
| **Access Approval** | Included with Assured Workloads Premium. |
| **Key Access Justifications** | Included with relevant Assured Workloads control packages. |
| **Audit Manager** | Free tier for basic frameworks; Premium tier for advanced frameworks. |
| **Cloud Audit Logs** | Admin Activity logs are free and always on. Data Access logs incur Cloud Logging charges based on volume. |

### Cost Optimization

1. **Right-size DLP scanning**: Use sampling and targeted scanning in Sensitive Data Protection rather than scanning every byte. Use inspection templates with only necessary infoTypes.
2. **Use Assured Workloads Free tier**: Regional data boundaries are free. Only upgrade to Premium when regulatory certification is required.
3. **Optimize Cloud Audit Logs**: Configure Data Access log filters to capture only necessary events. Excessive logging increases costs.
4. **CMEK Autokey**: Use Cloud KMS Autokey to reduce operational overhead of key management while maintaining compliance.
5. **Leverage built-in encryption**: Google's default encryption at rest meets many compliance requirements. Only use CMEK when regulations specifically require customer-managed keys.

---

## Limitations & Quotas

### General Limitations

- **Assured Workloads supported services vary by control package**: Not all GCP services are available in all compliance regimes. Some newer services may lack support.
- **BAA coverage is service-specific**: Only services explicitly listed as HIPAA-covered can be used with PHI. Using a non-covered service with PHI violates the BAA.
- **Organization policies are not retroactive**: Existing resources created before a policy was applied are not affected. Use Security Health Analytics to discover violations.
- **VPC Service Controls has known service limitations**: Some services have partial support or known issues within VPC-SC perimeters.
- **Sensitive Data Protection quotas**: Rate limits on API calls. Large scanning jobs should use batch/async mode. Content inspection requests have size limits.
- **CMEK not supported by all services**: Not every GCP product has CMEK integration. Check the compatible services list.
- **Compliance certifications cover Google's infrastructure, not customer workloads**: Google being ISO 27001 certified does not make your application ISO 27001 certified.

### Sensitive Data Protection Limits

- Maximum content size per API request: 0.5 MB for synchronous inspection.
- Storage scanning: supports Cloud Storage, BigQuery, and Datastore. Other storage types require custom integration.
- Custom infoTypes: performance depends on dictionary size and regex complexity.

---

## Security & Compliance

### Google Cloud Certifications

Google Cloud maintains certifications and attestations including:

| Certification | Scope |
|---|---|
| **ISO/IEC 27001** | Information Security Management |
| **ISO/IEC 27017** | Cloud Security |
| **ISO/IEC 27018** | Cloud Privacy (PII protection) |
| **ISO/IEC 27701** | Privacy Information Management |
| **SOC 1** | Financial reporting controls |
| **SOC 2** | Security, availability, processing integrity, confidentiality, privacy |
| **SOC 3** | Public trust services report |
| **PCI DSS** | Payment card data security (Level 1 Service Provider) |
| **FedRAMP** | US federal cloud security (Moderate and High) |
| **HIPAA** | Healthcare data (via BAA, not a "certification") |
| **BSI C5** | German cloud security standard |
| **MTCS** | Singapore multi-tier cloud security |
| **IRAP** | Australian government (Protected level) |

These certifications cover **Google's infrastructure and operations**. Customers must ensure their own workloads and configurations are compliant.

### Key Security Tools for Compliance

#### Sensitive Data Protection (formerly Cloud DLP)

- **Inspection**: Detect PII across Cloud Storage, BigQuery, Datastore using 150+ built-in infoType detectors.
- **De-identification**: Redaction, masking, tokenization (pseudonymization), bucketing, date shifting, format-preserving encryption.
- **Classification**: Automatically tag and categorize sensitive data.
- **Templates**: Reusable inspection and de-identification configurations.
- **GDPR relevance**: Detect EU-specific PII types. De-identify data to reduce risk.
- **HIPAA relevance**: Detect PHI (healthcare NPI, medical record numbers, etc.). De-identify for research use.

#### Cloud Audit Logs

- **Admin Activity logs**: Always on, free. Record configuration changes.
- **Data Access logs**: Configurable. Record data reads/writes. Essential for compliance auditing.
- **System Event logs**: Infrastructure events.
- **Policy Denied logs**: Record access denials.
- Export to Cloud Storage, BigQuery, or Pub/Sub for long-term retention and analysis.
- **Bucket Lock** + **Detailed Audit Logging Mode**: For SEC Rule 17a-4(f), CFTC Rule 1.31(c)-(d), and FINRA Rule 4511(c) compliance.

#### Audit Manager

- Download Google Cloud compliance documents (ISO reports, SOC reports, FedRAMP CRM).
- Run automated compliance assessments against frameworks: NIST 800-53, SOC 2, PCI DSS 4.0, ISO 27001, CIS Controls.
- Evidence collection for audits.
- Gap identification and remediation guidance.

#### Security Command Center (SCC)

- **SCC Premium**: Continuous compliance monitoring against CIS benchmarks, PCI DSS, NIST 800-53, ISO 27001, and more.
- Vulnerability scanning, threat detection, asset inventory.
- Compliance violation notifications with optional auto-remediation.

### Data Protection Controls Summary

| Data State | Control | GCP Feature |
|---|---|---|
| **At rest** | Encryption | Default (AES-256), CMEK, Cloud EKM |
| **In transit** | Encryption | TLS 1.2+ (default for all GCP services) |
| **In use** | Encryption | Confidential Computing (Confidential VM, Confidential GKE, Confidential Dataflow) |
| **Stored** | Location control | Region selection, org policy, Assured Workloads |
| **Accessed** | Access control | IAM, VPC-SC, Access Approval, MFA |
| **Processed** | De-identification | Sensitive Data Protection |
| **Audited** | Logging | Cloud Audit Logs, Access Transparency |

---

## Operational Excellence & Reliability

### Compliance Monitoring Workflow

1. **Preventive controls**: Organization policies, Assured Workloads, VPC-SC.
2. **Detective controls**: Security Command Center, Cloud Audit Logs, Assured Workloads violation monitoring.
3. **Corrective controls**: Auto-remediation via SCC notifications, policy enforcement through CI/CD pipelines.
4. **Audit readiness**: Audit Manager assessments, compliance document downloads, log exports to BigQuery for analysis.

### Compliance as Code

- Use **Terraform** with Google-provided blueprints for compliance regimes (FedRAMP, HIPAA).
- Encode organization policies, VPC-SC configurations, and IAM policies in version-controlled infrastructure code.
- Run compliance checks in CI/CD pipelines before deployment.
- Google provides specific blueprints:
  - [Google Cloud FedRAMP Implementation Guide](https://docs.cloud.google.com/architecture/fedramp-implementation-guide)
  - [HIPAA-aligned workload using Data Protection Toolkit](https://services.google.com/fh/files/misc/hipaa_technical_solution_guide.pdf)

### Incident Response for Compliance

- Enable **Cloud Audit Logs** (Admin Activity + Data Access) on all projects.
- Configure **Access Transparency** to see when Google personnel access your data.
- Set up **SCC notifications** for compliance-relevant findings.
- Maintain an incident response plan that includes breach notification timelines (GDPR: 72 hours, HIPAA: 60 days).
- Use **VPC Flow Logs** and **Firewall Rules Logging** for network-level audit trails.

---

## Best Practices

1. **Understand the shared responsibility model**: Google certifies the infrastructure; you certify your workload. Do not assume GCP certifications extend to your application.

2. **Sign the BAA before using any service with PHI**: HIPAA compliance requires an executed BAA. Only use BAA-covered services for PHI.

3. **Use Assured Workloads for regulated industries**: Do not attempt manual compliance configuration. Assured Workloads automates controls and provides violation monitoring.

4. **Implement Sensitive Data Protection early**: Scan data on ingestion to classify and de-identify PII before it spreads across your data lake. Use inspection templates.

5. **Enable Data Access audit logs**: They are OFF by default for most services. Enable them for all services handling regulated data. Export to BigQuery for long-term analysis.

6. **Apply least privilege IAM**: Use predefined roles over primitive roles. Use IAM Conditions for context-aware access. Implement separation of duties (key admin != data admin).

7. **Use VPC Service Controls for sensitive data**: Create service perimeters around projects with regulated data. Configure ingress/egress rules for authorized cross-perimeter access.

8. **Implement crypto-shredding for right-to-erasure**: Use CMEK to encrypt data per tenant/user. Destroy the key version to make data irrecoverable without deleting individual records.

9. **Automate compliance with Terraform blueprints**: Use infrastructure-as-code to consistently deploy compliant environments. Review code before deployment.

10. **Regularly audit with Audit Manager and SCC**: Run compliance assessments against relevant frameworks. Address findings promptly. Download compliance documents for external auditors.

11. **Plan for multi-regulation compliance**: If you serve customers in multiple jurisdictions, design a data architecture with separate projects/folders per jurisdiction, each with appropriate Assured Workloads control packages.

12. **Implement data classification**: Use Dataplex/Knowledge Catalog to maintain a catalog of data assets with sensitivity labels. Use Sensitive Data Protection to auto-classify.

---

## Alternatives & Comparison

### Compliance Tools Comparison

| Capability | GCP Tool | AWS Equivalent | Azure Equivalent |
|---|---|---|---|
| **Compliance automation** | Assured Workloads | AWS Artifact + Control Tower | Azure Compliance Manager + Blueprints |
| **PII detection/de-identification** | Sensitive Data Protection | Amazon Macie | Azure Purview (Microsoft Purview) |
| **Data exfiltration prevention** | VPC Service Controls | AWS PrivateLink + SCP | Azure Private Link + NSG |
| **Customer-managed encryption** | Cloud KMS (CMEK) | AWS KMS (CMK) | Azure Key Vault |
| **External key management** | Cloud EKM | AWS XKS | Azure DKE / Managed HSM |
| **Access transparency** | Access Transparency | AWS CloudTrail (limited) | Azure Customer Lockbox |
| **Compliance assessment** | Audit Manager + SCC | AWS Audit Manager + Security Hub | Azure Compliance Manager |
| **Healthcare API** | Cloud Healthcare API | Amazon HealthLake | Azure Health Data Services |
| **Confidential computing** | Confidential VM/Space | AWS Nitro Enclaves | Azure Confidential Computing |

### When to Use Each Compliance Approach

| Scenario | Recommended Approach |
|---|---|
| General GDPR compliance | EU region selection + org policy + DPA |
| Strict GDPR with sovereignty | Assured Workloads (EU Sovereign Controls) + Cloud EKM |
| HIPAA-regulated healthcare | BAA + Assured Workloads (Healthcare & Life Sciences) + Cloud Healthcare API |
| US federal government | Assured Workloads (FedRAMP Moderate/High) |
| Payment card data | PCI DSS architecture + VPC-SC + Sensitive Data Protection |
| Multi-regulation (global) | Separate Assured Workloads folders per jurisdiction |
| Maximum sovereignty | Distributed Cloud air-gapped |

---

## Exam Tips & Pitfalls

### High-Frequency Exam Topics

1. **HIPAA requires a BAA, and not all GCP services are covered**: If a question involves PHI, check whether the mentioned GCP service is BAA-covered. Using a non-covered service with PHI is a compliance violation.

2. **GDPR requires data residency in EU (for most interpretations)**: Use EU region, `in:eu-locations` org policy, or Assured Workloads EU Data Boundary. Remember that the EU multi-region in BigQuery stores data in Belgium or Netherlands only.

3. **Shared responsibility means Google does NOT make your app compliant**: Google provides certified infrastructure and tools. You must configure them correctly. Google being ISO 27001 certified does not make your application ISO 27001 certified.

4. **Sensitive Data Protection is the answer for PII scanning and de-identification**: If a question asks about detecting, classifying, or de-identifying PII/PHI in Cloud Storage or BigQuery, the answer is Sensitive Data Protection.

5. **Crypto-shredding is the answer for GDPR right to erasure at scale**: Instead of deleting individual records across distributed systems, encrypt data per user/tenant with CMEK and destroy the key to make data irrecoverable.

6. **Assured Workloads is the answer for compliance automation**: If a question mentions automating compliance controls for a specific regulation, Assured Workloads is almost always the answer.

7. **VPC Service Controls prevent data exfiltration, not just unauthorized access**: VPC-SC blocks data movement across perimeters, even for authorized users. This is critical for compliance scenarios involving data containment.

8. **Cloud Audit Logs Data Access logging is OFF by default**: Questions about audit trails for data reads/writes require enabling Data Access logs. Admin Activity logs are always on.

9. **Cloud Healthcare API for FHIR/DICOM/HL7**: If a question involves healthcare data standards, Cloud Healthcare API is the answer. It is HIPAA-covered and supports data de-identification.

10. **Audit Manager for downloading compliance reports**: If an auditor needs Google's SOC 2 or ISO 27001 report, use Audit Manager to download compliance documents.

### Common Exam Pitfalls

- **Confusing Google's compliance with your compliance**: Google's certifications cover their infrastructure. Your workload compliance is YOUR responsibility.
- **Forgetting to sign the BAA**: HIPAA compliance on GCP requires explicitly accepting the BAA. It is not automatic.
- **Assuming CMEK is required for all compliance**: Many regulations accept Google's default encryption. CMEK is required only when regulations mandate customer-managed keys.
- **Overlooking Data Access logs**: Many compliance frameworks require audit trails for data access. These logs must be explicitly enabled.
- **Confusing Sensitive Data Protection with Cloud Armor**: Sensitive Data Protection = PII scanning and de-identification. Cloud Armor = WAF/DDoS protection. Different purposes.
- **Thinking VPC Service Controls = network firewall**: VPC-SC operates at the API level for managed services, not at the network packet level.
- **Assuming all regions have the same compliance posture**: Some regions may not be available for certain Assured Workloads control packages. Always verify region support.
- **Ignoring metadata/service data**: Compliance commitments cover Customer Data at rest. Metadata and service data may be processed outside the selected region. This is important for strict sovereignty interpretations.

---

## References

- [Google Cloud Compliance Resource Center](https://cloud.google.com/compliance)
- [Google Cloud Privacy Resource Center](https://cloud.google.com/privacy)
- [Google Cloud and GDPR Overview](https://cloud.google.com/privacy/gdpr)
- [HIPAA Compliance on Google Cloud](https://cloud.google.com/security/compliance/hipaa-compliance)
- [HIPAA Covered Products](https://cloud.google.com/security/compliance/hipaa#covered-products)
- [PCI DSS Compliance on Google Cloud](https://docs.cloud.google.com/architecture/pci-dss-compliance-in-gcp)
- [PCI DSS Shared Responsibility Matrix](https://services.google.com/fh/files/misc/gcp_pci_dss_v4_responsibility_matrix.pdf)
- [Assured Workloads Overview](https://docs.cloud.google.com/assured-workloads/docs/overview)
- [Assured Workloads Control Packages](https://docs.cloud.google.com/assured-workloads/docs/control-packages)
- [VPC Service Controls Overview](https://docs.cloud.google.com/vpc-service-controls/docs/overview)
- [Sensitive Data Protection Overview](https://docs.cloud.google.com/sensitive-data-protection/docs/sensitive-data-protection-overview)
- [De-identification and Re-identification of PII](https://docs.cloud.google.com/architecture/de-identification-re-identification-pii-using-cloud-dlp)
- [Cloud KMS CMEK Overview](https://docs.cloud.google.com/kms/docs/cmek)
- [Cloud EKM Overview](https://docs.cloud.google.com/kms/docs/ekm)
- [Key Access Justifications Overview](https://docs.cloud.google.com/assured-workloads/key-access-justifications/docs/overview)
- [Access Transparency Overview](https://docs.cloud.google.com/assured-workloads/access-transparency/docs/overview)
- [Access Approval Overview](https://docs.cloud.google.com/assured-workloads/access-approval/docs/overview)
- [Cloud Healthcare API Introduction](https://docs.cloud.google.com/healthcare-api/docs/introduction)
- [Audit Manager Overview](https://docs.cloud.google.com/audit-manager/docs/overview)
- [Download Compliance Documents](https://docs.cloud.google.com/audit-manager/docs/download_compliance_documents)
- [Security Command Center Overview](https://docs.cloud.google.com/security-command-center/docs/security-command-center-overview)
- [Meet Regulatory Compliance and Privacy Needs (Well-Architected Framework)](https://docs.cloud.google.com/architecture/framework/security/meet-regulatory-compliance-and-privacy-needs)
- [Confidential Computing Overview](https://docs.cloud.google.com/confidential-computing/docs/confidential-computing-overview)
- [Google Cloud Security Overview Whitepaper](https://docs.cloud.google.com/docs/security/overview/whitepaper)
- [Cloud Audit Logs Overview](https://docs.cloud.google.com/logging/docs/audit)
- [Privileged Access Management](https://docs.cloud.google.com/docs/security/privileged-access-management)
- [Google Cloud FedRAMP Implementation Guide](https://docs.cloud.google.com/architecture/fedramp-implementation-guide)
- [Google Distributed Cloud Air-gapped Overview](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/overview)
