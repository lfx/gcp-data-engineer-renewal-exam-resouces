# Section 1: Designing Data Processing Systems (~25%)

---

# Regional Considerations for Data Access and Storage (Data Sovereignty)

## Executive Summary

Data sovereignty and regional considerations are foundational to architecting compliant data solutions on Google Cloud. Data sovereignty refers to the principle that data is subject to the laws and governance structures of the nation or region where it is collected, stored, or processed. On GCP, customers have granular control over **where** data is stored (data residency), **who** can access it (operational sovereignty), and **how** encryption keys are managed (data sovereignty through key control). Google Cloud provides a layered set of tools -- from basic region selection to Assured Workloads control packages, VPC Service Controls, Organization Policy constraints, Confidential Computing, and Google Distributed Cloud -- to meet the full spectrum of sovereignty requirements, from simple data residency to air-gapped on-premises deployments.

For the Professional Data Engineer exam, understanding the hierarchy of controls (region selection -> Org Policy -> VPC-SC -> Assured Workloads -> Distributed Cloud) and when to apply each is critical.

---

## Architecture

### GCP Geography Hierarchy

Google Cloud organizes its infrastructure into:

| Level | Description | Example |
|---|---|---|
| **Multi-region** | Large geographic area spanning multiple regions | `US`, `EU` |
| **Region** | Independent geographic area with 3+ zones | `us-central1`, `europe-west1` |
| **Zone** | Isolated deployment area within a region | `us-central1-a` |

### How Data Location Works Across Key Services

| Service | Location Behavior |
|---|---|
| **Cloud Storage** | Bucket location set at creation: Zone, Region, Dual-region, or Multi-region. Data at rest stays in the selected location. |
| **BigQuery** | Dataset location set at creation (region or multi-region). Data stored and processed in that location. Multi-region does NOT provide cross-region redundancy -- data is stored in a single region within the geographic boundary. |
| **Cloud SQL / AlloyDB** | Instance region selected at creation. Backups stored in the same region (or custom location). Cross-region read replicas available. |
| **Cloud Spanner** | Regional or multi-regional instance configurations. Multi-regional configs replicate across regions for high availability. |
| **Dataflow / Dataproc** | Jobs run in the specified region. Data processing occurs within that region. |
| **Pub/Sub** | Message storage location can be restricted via message storage policy. |

### BigQuery Multi-Region Detail

BigQuery's `US` multi-region stores data in one of: `us-central1` (Iowa), `us-west1` (Oregon), or `us-central2` (Oklahoma). The `EU` multi-region stores data in one of: `europe-west1` (Belgium) or `europe-west4` (Netherlands). The exact sub-region is chosen automatically by BigQuery. **Important:** Multi-region does NOT provide cross-region replication or redundancy -- it only guarantees the data stays within the geographic boundary.

### Cloud Storage Location Types

| Location Type | Availability | Pricing | Use Case |
|---|---|---|---|
| **Zone** (Rapid Bucket) | Single-zone; zonal outages affect availability | Highest storage price, highest performance | AI/ML, HPC, data-intensive analytics |
| **Region** | Cross-zone redundancy (synchronous); RTO=0 on zonal failure | Lowest storage price; no replication charges | Analytics, backup/archive |
| **Dual-region** | Cross-region redundancy (async); optional turbo replication (15 min) | Higher storage price; replication charges on write | Analytics, DR, backup |
| **Multi-region** | Cross-region redundancy (async) across 100+ mile separated data centers | Higher than region, lower than dual-region | Content serving |

### Data Location Enforcement Architecture

```
Organization
  |
  +-- Organization Policy (gcp.resourceLocations constraint)
  |     Restricts WHERE resources can be created
  |
  +-- Assured Workloads Folder
  |     Applies control packages (data residency + access controls)
  |
  +-- VPC Service Controls Perimeter
  |     Prevents data from moving OUTSIDE the perimeter
  |
  +-- IAM + CMEK
  |     Controls WHO accesses data and WHERE keys are stored
  |
  +-- Confidential Computing
        Protects data IN USE with hardware-based encryption
```

---

## Tradeoffs

### Regional vs. Multi-Regional Storage

| Factor | Regional | Multi-Regional |
|---|---|---|
| **Data Residency** | Data stays in a specific region (e.g., `europe-west1`) | Data stays within a geographic boundary but exact region is chosen by GCP |
| **Availability** | 99.99% (Standard), withstands zone failures | 99.95%+ (Standard), withstands region failures |
| **Latency** | Low latency within same region | Varies -- storage and compute not co-located |
| **Cost** | Lower storage cost, no replication charges | Higher storage cost + replication charges |
| **Compliance** | Precise control over data location | May not satisfy strict per-country requirements |
| **DR** | Requires manual cross-region replication | Built-in geographic redundancy |

### Key Tradeoffs to Understand

1. **Sovereignty vs. Availability**: Restricting data to a single region reduces availability in the event of a regional outage. Dual-region or multi-region increases availability but may conflict with strict sovereignty requirements.

2. **Sovereignty vs. Performance**: Co-locating data and compute is optimal for performance. Sovereignty requirements may force non-optimal placement.

3. **Sovereignty vs. Cost**: Dual-region and multi-region storage incur replication charges. Cross-region read replicas in Cloud SQL/AlloyDB add cost.

4. **Strict Sovereignty vs. Cloud Benefits**: The strictest sovereignty (air-gapped) requires Google Distributed Cloud, which has a reduced service portfolio compared to public cloud.

---

## Pricing & Cost Optimization

### Cloud Storage Location Pricing Impact

- **Regional**: Lowest per-GB cost. No replication or cross-region transfer charges.
- **Dual-region**: Higher per-GB cost + replication charges on writes. No egress charges within either constituent region.
- **Multi-region**: Moderate per-GB cost + replication charges. Egress charges always apply for reads.
- **Turbo Replication** (dual-region only): Premium feature for 15-minute RPO replication. Additional cost on top of dual-region pricing.

### Cost Optimization Strategies

1. **Choose the right location type**: Use regional storage when sovereignty requires it -- it is also the cheapest option.
2. **Co-locate compute and storage**: Avoid cross-region data transfer charges by placing BigQuery datasets, Cloud Storage buckets, and compute resources in the same region.
3. **Use lifecycle policies**: Move data to cheaper storage classes (Nearline, Coldline, Archive) to reduce costs while maintaining the same location.
4. **Avoid unnecessary multi-region**: If your users are in a single region, multi-region storage adds cost without benefit.
5. **CMEK key location**: Place Cloud KMS keys in the same region as the data they protect to avoid cross-region latency and potential compliance issues.

---

## Limitations & Quotas

### Data Location Limitations

- **BigQuery multi-region is NOT cross-region redundant**: Data is stored in a single sub-region chosen by BigQuery. For cross-region redundancy, use BigQuery Managed Disaster Recovery.
- **Bucket location cannot be changed after creation**: You must create a new bucket and transfer data if the location must change.
- **BigQuery dataset location cannot be changed after creation**: Similarly immutable once set.
- **Organization Policy resource location constraint does not retroactively move existing resources**: It only affects new resource creation.
- **Not all GCP services support the resource location constraint**: See the supported services list. Some resources (e.g., metadata, resource identifiers) may be stored outside the selected region.
- **Customer Data vs. Service Data**: GCP's data residency commitments apply to **Customer Data at rest** only. **Service Data** (metadata, billing data, telemetry) may be stored outside the selected region.
- **VPC Service Controls does not control metadata movement**: Metadata (e.g., bucket names, resource attributes) may move outside the perimeter.

### Service-Specific Location Constraints

- **BigQuery + Cloud Storage**: External tables must have Cloud Storage data co-located with the BigQuery dataset. Mismatched locations incur transfer charges or fail.
- **BigQuery + Bigtable**: Bigtable instance must be in the same region as the BigQuery dataset for external table queries.
- **BigQuery + Cloud SQL/Spanner**: Federated query sources must be in the same region.
- **Cloud KMS keys**: Regional resources can only be encrypted by a key in the same region, the matching multi-region, or the `global` location.

---

## Security & Compliance

### Defense-in-Depth for Data Sovereignty

Google Cloud provides a layered security model for data sovereignty:

#### Layer 1: Region Selection
- Choose where data is stored at creation time for each service.

#### Layer 2: Organization Policy Constraints
- **`gcp.resourceLocations`**: Restrict WHERE new resources can be created.
- Use value groups like `in:eu-locations` to enforce EU-only deployment.
- Applied at organization, folder, or project level.
- Does NOT apply retroactively to existing resources.

#### Layer 3: VPC Service Controls
- Create service perimeters around Google Cloud resources.
- Prevent data exfiltration -- even if IAM is misconfigured.
- Block unauthorized API calls from outside the perimeter.
- Control ingress/egress with fine-grained rules.

#### Layer 4: Encryption Key Management
- **Google-managed keys**: Default; Google controls keys.
- **CMEK (Customer-Managed Encryption Keys)**: You own and control keys in Cloud KMS. Keys can be regional.
- **Cloud EKM (External Key Manager)**: Keys stored OUTSIDE Google Cloud in a third-party key manager. Maximum sovereignty.
- **Cloud HSM**: Hardware Security Module-backed keys within Google Cloud.

#### Layer 5: Access Controls
- **Access Transparency**: Logs of when Google personnel access your data.
- **Access Approval**: Require your explicit approval before Google personnel can access your data.
- **Key Access Justifications**: View and approve/deny the reason for each key access.

#### Layer 6: Confidential Computing
- **Confidential VM**: Hardware-based memory encryption (AMD SEV, Intel TDX).
- Protects data **in use** -- not just at rest and in transit.
- Available for Compute Engine, GKE, Dataflow, Dataproc, Vertex AI.

#### Layer 7: Google Distributed Cloud
- **Connected**: GCP infrastructure in your data center with connectivity to Google Cloud.
- **Air-gapped**: Fully isolated, no internet connection. Meets the strictest sovereignty requirements.
- FIPS 140-2 certified OS; DoD IL5 accreditation for the appliance form factor.

### Assured Workloads

Assured Workloads is the primary mechanism for automating compliance controls:

- **Regional Data Boundaries**: Enforce data residency by restricting resources to specific regions. Examples: EU Data Boundary, Canada Data Boundary, Australia Data Boundary.
- **Regulatory Data Boundaries**: Certified controls for specific regulations: FedRAMP, HIPAA/HITRUST, CJIS, ITAR, IRS 1075, IL2/IL4/IL5.
- **Sovereign Controls by Partners**: Partner-operated key management and audit for maximum sovereignty (e.g., T-Systems for EU Sovereign Cloud).

Assured Workloads automates:
- Resource location constraints
- Personnel access controls (restrict which Google employees can access data)
- Encryption key management requirements
- Compliance monitoring and violation detection

---

## Operational Excellence & Reliability

### Disaster Recovery vs. Data Sovereignty

The fundamental tension: DR often requires data replication to another region, but sovereignty may restrict data to a single region.

**Strategies:**

1. **Within-sovereignty DR**: Use dual-region storage where both regions are within the required jurisdiction (e.g., `EUR4` dual-region for EU data).
2. **Regional redundancy**: Cloud Storage regional buckets store data across 2+ availability zones within the region automatically.
3. **Cross-region read replicas**: For Cloud SQL/AlloyDB, create read replicas in another region **within the same sovereignty boundary**.
4. **BigQuery managed DR**: Available for cross-region redundancy while maintaining data within specified geographies.
5. **Backup location control**: Cloud SQL supports custom backup locations. Ensure backups comply with residency requirements.

### Monitoring Data Location Compliance

- **Cloud Asset Inventory (CAI)**: View and monitor resource locations across all supported services.
- **Security Health Analytics**: Discover existing location violations.
- **Security Command Center Premium**: Monitor compliance state against various standards.
- **Assured Workloads violation monitoring**: Automatic detection of control violations within Assured Workloads folders.
- **Organization Policy audit**: Regular review of `gcp.resourceLocations` enforcement.

---

## Best Practices

1. **Start with organization policy constraints**: Set `gcp.resourceLocations` at the organization level to prevent accidental resource creation in wrong regions. Use value groups (`in:eu-locations`) for broad restrictions.

2. **Use Assured Workloads for regulated data**: Do not try to manually implement compliance controls. Assured Workloads automates resource location, personnel access, and key management.

3. **Separate projects by sovereignty domain**: Use different projects or folders for data with different residency requirements. Apply different organization policies at each level.

4. **Co-locate all components**: Ensure storage, compute, encryption keys, and processing pipelines are in the same region or jurisdiction.

5. **Use VPC Service Controls**: Even beyond sovereignty, VPC-SC provides critical data exfiltration prevention. It prevents copying data outside the perimeter regardless of IAM permissions.

6. **Choose CMEK for regulated workloads**: CMEK gives you key ownership and regional control. Use Cloud EKM for the highest sovereignty requirements.

7. **Plan for metadata**: Understand that resource identifiers, attributes, and service data may not be subject to residency controls. Design accordingly.

8. **Test compliance before production**: Use Assured Workloads monitoring and Security Health Analytics to detect violations before they impact production.

9. **Document your sovereignty architecture**: Map each data type to its required residency, the GCP region(s) where it is stored, and the controls enforcing that residency.

10. **Consider DNS geofencing**: For multi-regional deployments with sovereignty requirements, use Cloud DNS geofenced routing policies to route traffic to the correct regional deployment.

---

## Alternatives & Comparison

### GCP Sovereignty Controls Spectrum

| Control Level | Mechanism | Key Ownership | Data Location Control | Personnel Control | Use Case |
|---|---|---|---|---|---|
| **Basic** | Region selection | Google-managed | You choose region | None | General workloads |
| **Standard** | Org Policy + CMEK | Customer (in Cloud KMS) | Enforced by policy | None | Moderate compliance |
| **Enhanced** | VPC-SC + Access Transparency | Customer | Enforced + exfiltration prevention | Visibility into Google access | Sensitive data |
| **Regulated** | Assured Workloads (Regulatory) | Customer (CMEK/HSM) | Certified controls | Certified personnel controls | FedRAMP, HIPAA, ITAR |
| **Sovereign** | Assured Workloads (Sovereign) | Customer (Cloud EKM) | Certified + KAJ enforcement | Full personnel restrictions | EU Sovereign Cloud |
| **Air-gapped** | Google Distributed Cloud | Customer (on-premises HSM) | Fully on-premises | Fully customer-controlled | Defense, intelligence |

### GCP vs. AWS vs. Azure

| Feature | GCP | AWS | Azure |
|---|---|---|---|
| **Region selection** | Per-service at creation | Per-service at creation | Per-service at creation |
| **Org-level location policy** | `gcp.resourceLocations` | SCP-based | Azure Policy |
| **Service perimeter** | VPC Service Controls | No direct equivalent (use PrivateLink + policies) | Private Link + NSG |
| **Sovereignty workloads** | Assured Workloads | AWS GovCloud (separate partition) | Azure Government / Azure Confidential |
| **External key management** | Cloud EKM | External Key Store (XKS) | Azure Managed HSM / DKE |
| **Air-gapped** | Google Distributed Cloud | AWS Outposts / Snow Family | Azure Stack Hub |
| **Access transparency** | Access Transparency + Access Approval | CloudTrail (limited Google-equivalent) | Customer Lockbox |

---

## Exam Tips & Pitfalls

### High-Frequency Exam Topics

1. **Know the difference between data residency, data sovereignty, and operational sovereignty**:
   - **Data residency** = WHERE data is stored at rest.
   - **Data sovereignty** = Data subject to the laws of the country where it is stored + YOU control encryption keys.
   - **Operational sovereignty** = YOU control who can access data (including Google personnel).

2. **BigQuery multi-region is NOT cross-region redundant**: This is a common trick. Multi-region means data stays within a geographic boundary but is stored in only ONE region. For DR, use BigQuery Managed Disaster Recovery.

3. **Organization policy is preventive, not retroactive**: The `gcp.resourceLocations` constraint prevents NEW resources from being created in disallowed locations. Existing resources are NOT moved or blocked.

4. **VPC Service Controls protect against data exfiltration, not just access**: Even if IAM allows it, VPC-SC can block operations like `gcloud storage cp` to external buckets or `bq mk` to tables outside the perimeter.

5. **CMEK key region must match data region**: A regional resource can only be encrypted by a key in the same region, the matching multi-region, or `global`. Mismatch = error.

6. **Assured Workloads is the answer for compliance automation**: If a question mentions regulatory compliance + automation, Assured Workloads is almost always the answer.

7. **Cloud EKM is the answer for "keys outside Google"**: If a question requires encryption keys to never touch Google infrastructure, Cloud EKM with an external key manager is the answer.

8. **Google Distributed Cloud is the answer for air-gapped/no-internet**: If a question requires zero internet connectivity, GDC air-gapped is the answer.

9. **Bucket and dataset locations are immutable**: You cannot change the location of a Cloud Storage bucket or BigQuery dataset after creation. You must recreate them.

10. **Customer Data vs. Service Data**: GCP's data residency commitments cover Customer Data at rest. Service Data (metadata, billing data) may be processed or stored in other locations.

### Common Exam Pitfalls

- **Confusing multi-region with dual-region**: Multi-region = Google picks sub-regions within a continent. Dual-region = YOU pick the two specific regions.
- **Thinking VPC-SC = VPC**: VPC Service Controls are about API-level access control for managed services, not VPC networking.
- **Forgetting about data in transit and in use**: Region selection only controls data at rest. Use encryption in transit (TLS) and Confidential Computing for data in use.
- **Assuming all services support location constraints**: Not all GCP services are subject to the `gcp.resourceLocations` org policy. Check the supported services list.

---

## References

- [Data Residency - Assured Workloads](https://docs.cloud.google.com/assured-workloads/docs/data-residency)
- [Geography and Regions](https://docs.cloud.google.com/docs/geography-and-regions)
- [Cloud Storage Bucket Locations](https://docs.cloud.google.com/storage/docs/locations)
- [Cloud Storage Availability and Durability](https://docs.cloud.google.com/storage/docs/availability-durability)
- [BigQuery Locations](https://docs.cloud.google.com/bigquery/docs/locations)
- [Resource Location Organization Policy](https://docs.cloud.google.com/resource-manager/docs/organization-policy/defining-locations)
- [Resource Location Supported Services](https://docs.cloud.google.com/resource-manager/docs/organization-policy/defining-locations-supported-services)
- [VPC Service Controls Overview](https://docs.cloud.google.com/vpc-service-controls/docs/overview)
- [Assured Workloads Overview](https://docs.cloud.google.com/assured-workloads/docs/overview)
- [Assured Workloads Control Packages](https://docs.cloud.google.com/assured-workloads/docs/control-packages)
- [Key Access Justifications Overview](https://docs.cloud.google.com/assured-workloads/key-access-justifications/docs/overview)
- [Access Transparency Overview](https://docs.cloud.google.com/assured-workloads/access-transparency/docs/overview)
- [Cloud KMS CMEK Overview](https://docs.cloud.google.com/kms/docs/cmek)
- [Cloud EKM Overview](https://docs.cloud.google.com/kms/docs/ekm)
- [Confidential Computing Overview](https://docs.cloud.google.com/confidential-computing/docs/confidential-computing-overview)
- [Confidential VM Overview](https://docs.cloud.google.com/confidential-computing/confidential-vm/docs/confidential-vm-overview)
- [Google Distributed Cloud Air-gapped Overview](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/overview)
- [Multi-Regional Deployment Archetype](https://docs.cloud.google.com/architecture/deployment-archetypes/multiregional)
- [Meet Regulatory Compliance and Privacy Needs (Well-Architected Framework)](https://docs.cloud.google.com/architecture/framework/security/meet-regulatory-compliance-and-privacy-needs)
- [Cloud SQL Data Residency Overview](https://docs.cloud.google.com/sql/docs/mysql/data-residency-overview)
- [AlloyDB Data Residency](https://docs.cloud.google.com/alloydb/docs/data-residency)
- [GCP Services with Data Residency](https://cloud.google.com/terms/data-residency)
- [Service Specific Terms](https://cloud.google.com/terms/service-terms)

---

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

---

# Dataform -- Deep Dive for GCP Professional Data Engineer

## Executive Summary

Dataform is a fully managed service within Google Cloud for developing, testing, version-controlling, and scheduling complex SQL workflows that transform data in BigQuery. It uses **Dataform core**, an open-source meta-language built on top of SQL (files use the `.sqlx` extension), providing dependency management, automated data quality testing (assertions), and inline documentation. Dataform compiles SQLX into standard GoogleSQL, resolves the dependency tree, and executes the resulting SQL statements in BigQuery in the correct order. It is tightly integrated with BigQuery and is the recommended transformation layer for ELT pipelines that land raw data into BigQuery first and then transform it in place.

---

## Architecture

### Core Workflow

1. **Repositories** -- A Dataform repository stores all SQLX and JavaScript files that define a workflow. Repositories support Git-based version control and can be linked to third-party Git providers (GitHub, GitLab, Bitbucket).
2. **Development Workspaces** -- Within a repository, developers create isolated workspaces where they write, compile, test, and push changes back to the main branch via Git.
3. **Dataform Core (SQLX)** -- An extension of SQL where each `.sqlx` file declares a database relation (table, view, incremental table, materialized view) plus its configuration, dependencies, documentation, and assertions.
4. **Compilation** -- Dataform compiles SQLX into standard SQL in a hermetic, sandboxed environment (no internet access, no external API calls). During compilation it:
   - Adds boilerplate DDL (`CREATE TABLE`, `INSERT`, `MERGE`, etc.)
   - Transpiles any inline JavaScript to SQL
   - Resolves all `ref()` references into fully qualified table names
   - Builds the dependency tree (DAG)
   - Checks for missing or circular dependencies
5. **Execution** -- Dataform runs the compiled SQL in BigQuery following the dependency order, then runs assertion queries.

### Key File Types

| File Type | Purpose |
|-----------|---------|
| `definitions/*.sqlx` | Table, view, incremental table, assertion, or operations definitions |
| `definitions/sources/*.sqlx` | Data source declarations (`type: "declaration"`) |
| `includes/*.js` | Reusable JavaScript functions and constants |
| `workflow_settings.yaml` | Repository-wide settings (project, dataset, location, variables) |

### Dependency Management

Dependencies are declared in two ways:

- **`ref()` function** -- Referencing another table inline in a `SELECT` statement automatically creates a dependency edge.
- **`config` block `dependencies`** -- Explicitly listing dependencies for actions that are not directly referenced in the query body.

Supported dependency types: data source declarations, tables/views, custom SQL operations (with `hasOutput: true`), and assertions.

### Scheduling & Execution

- **Release Configurations** -- Define how and when compilation results are created (e.g., on a cron schedule) with optional compilation overrides (project, schema suffix, table prefix, compilation variables).
- **Workflow Configurations** -- Select a release configuration, choose which actions/tags to run, and set the execution schedule.
- **External Orchestration** -- Scheduling can also be done via Cloud Composer (Managed Airflow) or Workflows + Cloud Scheduler using the Dataform API.
- **Tags** -- Actions can be tagged (e.g., `"daily"`, `"hourly"`) so that scheduled runs target only specific subsets.

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Native BigQuery integration; no infrastructure to manage | Only supports BigQuery as a target warehouse |
| Git-based version control built in | Cannot call external APIs during compilation (hermetic sandbox) |
| Declarative dependency management via `ref()` | Limited to SQL/SQLX; not suitable for complex Python/Spark transformations |
| Built-in assertions for data quality | No built-in orchestration across non-Dataform tasks (need Composer or Workflows) |
| Compilation overrides enable dev/staging/prod isolation | Incremental tables require careful design of `uniqueKey` and `WHERE` clauses |
| Open-source Dataform core and CLI available | Visual pipeline designer not available; code-first approach only |

---

## Pricing & Cost Optimization

Dataform itself has **no additional per-execution charge** -- you pay only for the BigQuery resources consumed when your SQL workflows run. Key cost considerations:

- **BigQuery compute** -- On-demand pricing (per TB scanned) or flat-rate/edition pricing (slots). Optimizing your SQL (avoiding `SELECT *`, using partitioning, clustering) directly reduces cost.
- **BigQuery storage** -- Standard and long-term storage rates apply to all tables Dataform creates.
- **Compilation** -- Free; happens in a managed sandbox.
- **Repository and workspace management** -- Free.

### Cost Optimization Tips

1. Use **incremental tables** instead of full table rebuilds where possible.
2. Use `updatePartitionFilter` with partitioned incremental tables to limit merge scans.
3. Leverage `pre_operations` with BigQuery scripting to avoid full table scans of source partitioned tables.
4. Set the `protected: true` property on incremental tables built from transient data to prevent accidental full refreshes.
5. Use compilation overrides to target a development dataset during dev, avoiding writes to production tables.

---

## Limitations & Quotas

| Limitation | Detail |
|------------|--------|
| Target warehouse | BigQuery only |
| Compilation | Hermetic -- no internet access, no external API calls |
| Concurrent executions | Subject to BigQuery concurrent query limits and Dataform API rate limits |
| Repository Git providers | GitHub, GitLab, Azure DevOps, Bitbucket supported; SSH key authentication |
| SQLX language | SQL + limited JavaScript; no Python, Spark, or external language support |
| Compilation result | Same code always compiles to same SQL (deterministic) |
| Scheduling granularity | Cron-based via workflow configurations or external orchestrators |
| API rate limits | Subject to standard GCP API quotas |
| Single-region | Each repository is created in a single region; cross-region not supported |

---

## Security & Compliance

### IAM Roles

| Role | Scope |
|------|-------|
| `roles/dataform.admin` | Full access to all Dataform resources |
| `roles/dataform.editor` | Edit workspaces, trigger executions |
| `roles/dataform.viewer` | Read-only access |
| `roles/dataform.codeCreator` / `codeEditor` / `codeOwner` | Fine-grained code-level permissions |

### Service Accounts

- **Default Dataform service agent** (`service-PROJECT_NUMBER@gcp-sa-dataform.iam.gserviceaccount.com`) -- automatically created when you create your first repository. Needs `BigQuery Data Editor`, `BigQuery Job User`, and `BigQuery Data Viewer` roles.
- **Custom service accounts** -- Can be configured per repository or per workflow configuration. The default service agent needs `Service Account User` and `Service Account Token Creator` on the custom SA.
- **Strict act-as mode** -- Recommended security hardening; ensures that the service account used for execution is explicitly authorized.

### Additional Security

- **VPC Service Controls** -- Supported; requests from Dataform that use the service agent remain within the VPC-SC perimeter of the project.
- **Secret Manager integration** -- Dataform can access secrets stored in Secret Manager for Git authentication tokens.
- **Column-level security** -- Dataform supports BigQuery policy tags for column-level access control.
- **Audit logging** -- All Dataform API calls are logged in Cloud Audit Logs.

---

## Operational Excellence & Reliability

- **Hermetic compilation** guarantees that the same code always produces the same SQL, enabling reproducible builds.
- **Compilation overrides** and **workspace compilation overrides** let you separate dev, staging, and production environments using different projects, schema suffixes, or table prefixes (including the dynamic `${workspaceName}` variable).
- **Release + Workflow configurations** decouple compilation from execution, allowing you to schedule automatic releases and executions independently.
- **Assertions** (built-in `nonNull`, `uniqueKey`, `uniqueKeys`, `rowConditions`, and custom assertion files) run automatically after table creation to catch data quality issues early.
- **Execution tags** let you selectively run subsets of your workflow, useful for debugging or partial refreshes.
- **Execution logs** show exactly which SQL was run, whether assertions passed, and how long each action took.
- **`disabled: true`** on a table definition prevents it from running while keeping it in the dependency graph -- useful for temporarily disabling broken actions.

---

## Best Practices

1. **Use `ref()` everywhere** -- Never hard-code table names; always use `ref()` so Dataform can track dependencies and apply compilation overrides.
2. **Organize files by domain** -- Use subdirectories under `definitions/` (e.g., `staging/`, `marts/`, `sources/`).
3. **Define source declarations** -- Declare all external data sources so dependencies are explicit and the DAG is complete.
4. **Add assertions to every important table** -- At minimum, use `nonNull` on primary keys and `uniqueKey` on dimension tables.
5. **Use incremental tables wisely** -- Define proper `uniqueKey`, use `${when(incremental(), ...)}` for conditional WHERE clauses, and use `updatePartitionFilter` on partitioned tables.
6. **Leverage JavaScript includes** -- Centralize reusable logic (e.g., date macros, standard transformations) in `includes/*.js`.
7. **Use compilation variables** for environment-specific logic (e.g., `executionSetting: dev` vs. `prod`).
8. **Enable strict act-as mode** on repositories for tighter security.
9. **Use custom service accounts** per workflow configuration following the principle of least privilege.
10. **Tag your actions** and use workflow configurations to run only relevant subsets on different schedules.

---

## Alternatives & Comparison

| Feature | Dataform | dbt (on BigQuery) | Cloud Data Fusion | Dataflow |
|---------|----------|-------------------|-------------------|----------|
| Paradigm | SQL-first ELT | SQL-first ELT | Visual ETL/ELT | Code-first ETL/ELT (Beam) |
| Language | SQLX (SQL + JS) | SQL + Jinja | No-code / low-code | Java, Python, Go |
| Target | BigQuery only | Multi-warehouse | Multi-target | Multi-sink |
| Managed | Fully managed in GCP | dbt Cloud or self-hosted | Fully managed | Fully managed |
| Streaming | No | No | Yes (real-time pipelines) | Yes (Apache Beam) |
| Testing | Built-in assertions | Built-in tests | Limited | Custom (unit tests) |
| Version Control | Built-in Git | Git (external) | Export/import pipelines | Git (external) |
| Scheduling | Built-in + Composer/Workflows | dbt Cloud scheduler | Built-in + Composer | External (Composer, etc.) |
| Cost | Free (pay only for BQ) | dbt Cloud has per-seat pricing | Instance hourly cost + Dataproc | Per-job (vCPU, memory, shuffle) |

**When to choose Dataform**: You need SQL-based transformations within BigQuery, want a managed service with Git integration, and your data is already in BigQuery (ELT pattern).

---

## Exam Tips & Pitfalls

1. **Dataform is BigQuery-only** -- If the exam scenario involves transforming data in Spanner, Cloud SQL, or another warehouse, Dataform is not the answer.
2. **Dataform vs. dbt** -- On the exam, Dataform is the "Google-native" answer for SQL transformations in BigQuery. dbt may not appear as an option.
3. **Incremental tables** -- Know the difference between append-only (`INSERT`) and merge (`uniqueKey` + `MERGE`). If `uniqueKey` is set, Dataform uses a `MERGE` statement.
4. **`ref()` function** -- The exam may test whether you know that `ref()` both creates a dependency AND resolves to the fully qualified table name.
5. **Hermetic compilation** -- Dataform cannot call external APIs at compile time. This is by design for reproducibility.
6. **Assertions are not blocking by default** -- Assertions run after table creation. A failed assertion does not roll back the table. You must configure downstream dependencies on assertions to gate execution.
7. **Scheduling** -- Dataform has built-in scheduling via release + workflow configurations, but for cross-service orchestration (e.g., load data first, then transform), use Cloud Composer or Workflows.
8. **Service accounts** -- The default Dataform service agent needs BigQuery roles. Custom service accounts require additional IAM grants (`iam.serviceAccountUser`, `iam.serviceAccountTokenCreator`).
9. **Compilation overrides** -- Know the three levels: workflow_settings.yaml defaults, workspace compilation overrides, and release configuration overrides.
10. **Tags** -- Tags on SQLX files let you selectively run parts of the workflow. This is useful for scenarios like "run only hourly tables every hour."

---

## References

- [Dataform Overview](https://docs.cloud.google.com/dataform/docs/overview)
- [Introduction to SQL Workflows](https://docs.cloud.google.com/dataform/docs/sql-workflows)
- [Set Dependencies](https://docs.cloud.google.com/dataform/docs/dependencies)
- [Create Tables (including incremental)](https://docs.cloud.google.com/dataform/docs/create-tables)
- [Test Data Quality (Assertions)](https://docs.cloud.google.com/dataform/docs/assertions)
- [Access Control](https://docs.cloud.google.com/dataform/docs/access-control)
- [Configure Compilation](https://docs.cloud.google.com/dataform/docs/configure-compilation)
- [Schedule Runs](https://docs.cloud.google.com/dataform/docs/schedule-runs)
- [Manage Repository Settings](https://docs.cloud.google.com/dataform/docs/manage-repository)
- [Managing Code Lifecycle](https://docs.cloud.google.com/dataform/docs/managing-code-lifecycle)
- [Dataform Core Reference](https://docs.cloud.google.com/dataform/docs/reference/dataform-core-reference)
- [Schedule Dataform with Workflows](https://docs.cloud.google.com/workflows/docs/schedule-execute-dataform-sql-workflow)

---

# Dataflow -- Deep Dive for GCP Professional Data Engineer

## Executive Summary

Dataflow is Google Cloud's fully managed, serverless service for executing data processing pipelines written using the **Apache Beam** SDK. It supports both **batch** and **streaming** processing with a unified programming model. Dataflow automatically provisions and manages worker resources, performs autoscaling, and optimizes the execution graph. It is the go-to service for real-time analytics, ETL/ELT pipelines, and data enrichment tasks that require windowing, stateful processing, or exactly-once semantics. Dataflow integrates deeply with Pub/Sub, BigQuery, Cloud Storage, Bigtable, and other GCP services.

---

## Architecture

### Apache Beam Programming Model

Apache Beam provides a portable, unified model for both batch and streaming:

- **Pipeline** -- The top-level container encapsulating the entire data processing workflow.
- **PCollection** -- A distributed dataset; can be bounded (batch) or unbounded (streaming).
- **PTransform** -- A data processing operation (e.g., `ParDo`, `GroupByKey`, `CoGroupByKey`, `Flatten`, `Combine`).
- **I/O Connectors** -- Sources and sinks (Pub/Sub, BigQuery, Kafka, Cloud Storage, JDBC, etc.).
- **Runner** -- The execution engine; `DataflowRunner` submits the pipeline to the Dataflow service.

### Dataflow Service Components

| Component | Description |
|-----------|-------------|
| **Job Manager** | Accepts pipeline graph, optimizes it (fuses stages), and orchestrates execution |
| **Worker VMs** | Compute Engine instances that execute pipeline stages; managed via autoscaling |
| **Dataflow Shuffle** | Service-based shuffle for batch jobs; offloads intermediate data from worker disks |
| **Streaming Engine** | Service-based streaming backend; offloads state management and windowing from worker VMs |
| **Dataflow Prime** | Next-gen runtime with vertical autoscaling (dynamic memory, CPU right-sizing) |

### Runner v2

Runner v2 is the modernized Dataflow worker architecture:

- Required for cross-language pipelines and certain I/O connectors (e.g., Pub/Sub Lite Python connector)
- Required by Streaming Engine for streaming jobs
- Improved resource management and container-based execution
- **Limitations**: `MapState` and `SetState` not supported in Java; `AfterSynchronizedProcessingTime` not supported; classic templates cannot change runner version after build; may increase memory usage for fixed sharding

### Windowing

Windowing divides unbounded PCollections into finite chunks for aggregation:

| Window Type | Beam Name | Description |
|-------------|-----------|-------------|
| **Tumbling** | Fixed | Consistent, disjoint time intervals (e.g., every 30 seconds) |
| **Hopping** | Sliding | Overlapping windows with a period and duration (e.g., 1-min window, 30-sec period) |
| **Session** | Session | Dynamic windows based on gaps in data per key |
| **Global** | Global | A single window for all data (default for batch) |

### Watermarks

A watermark is Dataflow's estimate of when all data for a given window has arrived. Key points:

- The watermark is derived from the data source (e.g., Pub/Sub publish timestamps)
- When the watermark passes the end of a window, results are emitted
- Data arriving after the watermark is considered **late data**
- You can allow late data with `withAllowedLateness()` in Apache Beam

### Triggers

Triggers control when aggregated results are emitted:

| Trigger Type | Fires Based On |
|-------------|----------------|
| **Event-time** | Watermark progress (default) |
| **Processing-time** | Wall-clock time |
| **Data-driven** | Element count or other data properties |
| **Composite** | Combination of the above (e.g., `AfterWatermark().withEarlyFirings().withLateFirings()`) |

Accumulation modes: `ACCUMULATING` (results include all data seen so far) vs. `DISCARDING` (results include only new data since last firing).

### Templates

| Type | Description | Advantages |
|------|-------------|------------|
| **Classic Templates** | Serialized JSON job graph; parameters via `ValueProvider` interface | Simple; Google-provided templates available |
| **Flex Templates** | Docker image in Artifact Registry + spec file in GCS | Dynamic graph construction; no `ValueProvider` needed; supports preprocessing at launch |
| **Google-provided Templates** | Pre-built templates for common scenarios (e.g., Pub/Sub to BigQuery, GCS to BigQuery) | Zero development required for standard patterns |

Flex Templates are recommended for new development. They package the pipeline as a Docker container, allowing custom dependencies, dynamic graph construction, and parameter validation at launch time.

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Unified batch + streaming model (Apache Beam) | Steeper learning curve than SQL-based tools |
| Fully managed; no cluster provisioning | Cold start latency (5-7 minutes for template jobs) |
| Automatic horizontal autoscaling | Streaming jobs run continuously (ongoing cost) |
| Exactly-once processing semantics | Complex windowing/trigger logic can be hard to debug |
| Portable code (Beam runs on Flink, Spark, etc.) | Vendor lock-in to Dataflow service features (Shuffle, Streaming Engine, Prime) |
| Streaming Engine offloads state management | Runner v2 has certain limitations (MapState, SetState in Java) |
| FlexRS reduces batch costs by up to 40% | FlexRS jobs have up to 6-hour scheduling delay |

---

## Pricing & Cost Optimization

### Pricing Model

Dataflow charges per job based on:

| Resource | Batch Rate | Streaming Rate |
|----------|-----------|----------------|
| vCPU per hour | $0.056 | $0.069 |
| Memory (GB) per hour | $0.003557 | $0.003557 |
| Dataflow Shuffle (GB) | $0.011 (batch) | N/A |
| Streaming Engine (GB) | N/A | $0.018 |
| Persistent Disk (GB/month) | Standard PD rates | Standard PD rates |
| GPU per hour | Varies by GPU type | Varies by GPU type |

*Prices vary by region; check the pricing page for current rates.*

### Cost Optimization Strategies

1. **FlexRS for batch** -- Use `--flexRSGoal=COST_OPTIMIZED` for non-time-critical batch jobs; uses preemptible VMs + delayed scheduling for up to 40% savings.
2. **Right-size workers** -- Choose appropriate `workerMachineType`; avoid over-provisioning memory/CPU.
3. **Set `maxNumWorkers`** -- Cap the maximum number of workers to control costs.
4. **Use Dataflow Shuffle** (enabled by default for batch) -- Reduces persistent disk usage and improves handling of preemptible VM preemption.
5. **Use Streaming Engine** -- Offloads state to the service; reduces worker disk and memory needs.
6. **Dataflow Prime** -- Enables vertical autoscaling (automatic memory/CPU right-sizing); can reduce over-provisioning.
7. **Avoid very small jobs** -- Consolidate multiple small jobs into fewer larger ones to amortize VM startup costs.
8. **Use `max_workflow_runtime_walltime_seconds`** -- Automatically kill jobs that exceed expected runtime.
9. **Turn off autoscaling** for short-running, predictable batch jobs.
10. **Dynamic thread scaling** -- Let Dataflow tune thread count based on CPU utilization.

---

## Limitations & Quotas

### Quotas

| Quota | Default |
|-------|---------|
| Concurrent jobs per project | 25 (can request increase) |
| Concurrent jobs per organization | 125 |
| Max workers per job | 2,000 (4,000 with Streaming Engine or Dataflow Shuffle) |
| API requests per project per minute | 3,000,000 |
| Job creation requests per user per minute | 60 |
| Monitoring requests per user per minute | 15,000 |
| Shuffle slots per region | Varies (640 in us-central1; 16 in smaller regions) |
| Batch job max runtime | 10 days (auto-cancelled) |

### Limits

| Limit | Value |
|-------|-------|
| Max job creation request size | 10 MB |
| Max template launch request size | 1 MB |
| Max single element size | 2 GB (80 MB with Streaming Engine) |
| Max key size (batch) | 1.5 MB (2 MB Streaming Engine, degraded over 64 KB) |
| Max side input shards | 20,000 |
| Max side input size (Streaming Engine) | 80 MB |
| Max custom metrics per project | 100 |
| Log entries per worker | 15,000 per 30 seconds |
| Pub/Sub message size (Streaming Engine) | 7 MB |

---

## Security & Compliance

### IAM

- **Dataflow service account** -- Used by the Dataflow service to manage GCE resources (`service-PROJECT_NUMBER@dataflow-service-producer-prod.iam.gserviceaccount.com`).
- **Worker service account** -- Used by worker VMs to access pipeline sources/sinks. Defaults to the default Compute Engine SA; should be replaced with a custom SA following least privilege.
- Key roles: `roles/dataflow.admin`, `roles/dataflow.developer`, `roles/dataflow.worker`, `roles/dataflow.viewer`.

### Network Security

- **VPC and Shared VPC** -- Workers can run in a specific VPC network and subnetwork.
- **Private IPs only** -- Use `--usePublicIps=false` to remove public IPs from workers (requires Cloud NAT or Private Google Access for external connectivity).
- **Firewall rules** -- Workers need TCP port 12345 (and 12346 for Java) open between them for inter-worker communication.

### Encryption

- **Default encryption** -- Data at rest encrypted with Google-managed keys.
- **CMEK** -- Customer-managed encryption keys supported for Dataflow Shuffle, Streaming Engine state, and worker persistent disks.
- **Data in transit** -- Encrypted using TLS between workers and GCP services.

### Compliance

- VPC Service Controls supported
- Data residency via regional endpoints (workers stay in specified region)
- Audit logging via Cloud Audit Logs

---

## Operational Excellence & Reliability

### Autoscaling

- **Horizontal autoscaling** -- Dataflow automatically adjusts the number of workers based on backlog and throughput. Algorithm: `THROUGHPUT_BASED` (default for batch and Streaming Engine streaming) or `NONE`.
- **Vertical autoscaling** (Dataflow Prime) -- Dynamically adjusts memory and CPU per worker.
- **Dynamic thread scaling** -- Adjusts the number of threads per worker based on CPU utilization.

### Updating & Draining

- **Update in-place** -- Streaming jobs can be updated with new pipeline code while preserving state (watermarks, windows). Requires compatible pipeline changes.
- **Drain** -- Gracefully stops a streaming job by closing all windows immediately (advances watermark to infinity), writing remaining data, and shutting down. Produces partial windows.
- **Cancel** -- Immediately stops a job; may lose in-flight data.

### Monitoring

- **Dataflow Monitoring UI** -- Job graph visualization, per-step metrics, autoscaling history.
- **Cloud Monitoring** -- System and custom metrics, dashboards, alerting.
- **Cloud Logging** -- Worker logs, job messages.
- **Recommendations** -- Dataflow provides performance recommendations (stored for 30 days).

### Exactly-Once Processing

- Dataflow provides exactly-once semantics for streaming pipelines by default (record-level deduplication and checkpointing).
- For batch, each element is processed exactly once by design.

---

## Best Practices

1. **Use Streaming Engine** for all streaming pipelines -- reduces worker resource needs and improves autoscaling.
2. **Use Dataflow Shuffle** for batch -- enabled by default; offloads intermediate data.
3. **Design for idempotent sinks** -- Even with exactly-once, design sinks to handle retries gracefully.
4. **Use Flex Templates** for new pipelines -- more flexible than classic templates.
5. **Set `maxNumWorkers`** to prevent runaway autoscaling costs.
6. **Use FlexRS** for batch jobs that are not time-sensitive.
7. **Avoid hotkeys** -- Skewed key distributions cause performance bottlenecks in `GroupByKey`. Use `Combine` or add a secondary key for fan-out.
8. **Test locally with DirectRunner** before deploying to Dataflow.
9. **Use custom containers** for complex dependencies (Python, ML models).
10. **Monitor watermark lag** for streaming pipelines -- increasing lag indicates the pipeline is falling behind.
11. **Use side inputs carefully** -- Large side inputs can cause memory pressure; consider using `Reshuffle` or iterating over smaller windows.
12. **Prefer `Combine` over `GroupByKey` + manual aggregation** -- `Combine` is optimized for parallel execution.

---

## Alternatives & Comparison

| Feature | Dataflow | Cloud Data Fusion | Dataproc (Spark) | Dataform | BigQuery (SQL) |
|---------|----------|-------------------|-------------------|----------|----------------|
| Processing model | Apache Beam (batch + stream) | CDAP (visual ETL) | Spark/Hadoop | SQL (SQLX) | SQL |
| Streaming | Yes (native) | Yes (real-time pipelines) | Yes (Spark Streaming) | No | Limited (streaming inserts) |
| Managed | Fully serverless | Managed (instance-based) | Managed clusters | Fully managed | Fully managed |
| Language | Java, Python, Go | No-code / plugins | Java, Scala, Python, R | SQL + JS | SQL |
| Auto-scaling | Yes (horizontal + vertical) | Via Dataproc profiles | Manual or autoscaling policy | N/A | Automatic (slots) |
| Cost model | Per-job (vCPU + mem + shuffle) | Instance hourly + Dataproc | Cluster hourly | Free (BQ only) | Per-query or slots |
| Use case | Real-time ETL, complex transforms | Visual data integration | Heavy Spark/ML workloads | SQL transforms in BQ | Ad-hoc queries, simple transforms |

**When to choose Dataflow**: You need streaming processing, complex event processing with windowing/triggers, or a unified batch+streaming pipeline with exactly-once semantics.

---

## Exam Tips & Pitfalls

1. **Windowing is critical** -- Know the four window types (fixed/tumbling, sliding/hopping, session, global) and when to use each. Session windows are per-key.
2. **Watermarks and late data** -- The watermark is the system's estimate of completeness. Late data arrives after the watermark passes the window end. Use `withAllowedLateness()` to handle it.
3. **Triggers** -- Default trigger fires at watermark. For early results, use early firings. For late data, use late firings. Know `ACCUMULATING` vs. `DISCARDING` modes.
4. **Exactly-once vs. at-least-once** -- Dataflow provides exactly-once for streaming by default. At-least-once mode is available for lower latency at the cost of potential duplicates.
5. **Flex Templates vs. Classic Templates** -- Flex Templates are preferred. Classic templates require `ValueProvider`; Flex templates use Docker containers with dynamic graph construction.
6. **FlexRS** -- Only for batch; uses preemptible VMs + delayed scheduling (up to 6 hours). Cannot specify zone; cannot use M2/M3/H3 machines.
7. **Draining a streaming job** -- Closes all windows immediately with partial results; advances watermark to infinity. Does not fix stuck pipelines.
8. **Updating a streaming job** -- Requires pipeline compatibility (same windowing, compatible transforms). Preserves in-flight state.
9. **Runner v2** -- Required for Streaming Engine in streaming jobs. Know its limitations (no `MapState`/`SetState` in Java).
10. **Dataflow Prime** -- Enables vertical autoscaling; does not support FlexRS, VPC-SC with vertical autoscaling, GPU MPS, or specifying worker machine type.
11. **Side inputs** -- Have a maximum size limit (80 MB with Streaming Engine). Large side inputs should use alternative patterns.
12. **Pub/Sub + Dataflow** -- Classic combination for real-time pipelines. Remember that Pub/Sub provides at-least-once delivery; Dataflow handles deduplication.
13. **Dataflow Shuffle** -- Enabled by default for batch; offloads shuffle data from worker disks to a service. FlexRS automatically enables it.
14. **Max workers** -- 2,000 by default; 4,000 with Streaming Engine or Dataflow Shuffle.
15. **Batch job timeout** -- Automatically cancelled after 10 days.

---

## References

- [Dataflow Overview](https://docs.cloud.google.com/dataflow/docs/overview)
- [Apache Beam Programming Guide](https://beam.apache.org/documentation/programming-guide/)
- [Streaming Pipelines Concepts](https://docs.cloud.google.com/dataflow/docs/concepts/streaming-pipelines)
- [Dataflow Templates](https://docs.cloud.google.com/dataflow/docs/concepts/dataflow-templates)
- [Configuring Flex Templates](https://docs.cloud.google.com/dataflow/docs/guides/templates/configuring-flex-templates)
- [Runner v2](https://docs.cloud.google.com/dataflow/docs/runner-v2)
- [Dataflow Prime](https://docs.cloud.google.com/dataflow/docs/guides/enable-dataflow-prime)
- [Flexible Resource Scheduling (FlexRS)](https://docs.cloud.google.com/dataflow/docs/guides/flexrs)
- [Dataflow Quotas](https://docs.cloud.google.com/dataflow/quotas)
- [Pipeline Options Reference](https://docs.cloud.google.com/dataflow/docs/reference/pipeline-options)
- [Optimizing Costs](https://docs.cloud.google.com/dataflow/docs/optimize-costs)
- [Security and Permissions](https://docs.cloud.google.com/dataflow/docs/concepts/security-and-permissions)
- [Horizontal Autoscaling](https://docs.cloud.google.com/dataflow/docs/horizontal-autoscaling)
- [Stopping a Pipeline (Drain/Cancel)](https://docs.cloud.google.com/dataflow/docs/guides/stopping-a-pipeline)
- [Beam Capability Matrix](https://beam.apache.org/documentation/runners/capability-matrix/)

---

# Cloud Data Fusion -- Deep Dive for GCP Professional Data Engineer

## Executive Summary

Cloud Data Fusion is a fully managed, cloud-native data integration service built on the open-source **CDAP** (Cask Data Application Platform) framework. It provides a **visual, drag-and-drop interface** for building ETL/ELT pipelines, making it accessible to both developers and analysts. Cloud Data Fusion supports batch and real-time pipelines, 150+ pre-built connectors, and advanced data preparation via Wrangler. Pipelines designed in Cloud Data Fusion execute on ephemeral **Managed Service for Apache Spark** (Dataproc) clusters in the customer's project, providing separation between the design-time environment (tenant project) and the execution environment (customer project).

---

## Architecture

### Key Components

| Component | Description |
|-----------|-------------|
| **Instance** | A unique, independent Cloud Data Fusion deployment; created in a specific region. Available in Developer, Basic, and Enterprise editions. |
| **Namespace** | Logical grouping of applications, data, and metadata within an instance. Enables multi-tenant isolation within a single instance. |
| **Pipeline** | A visual DAG of nodes (source, transform, sink) representing a data processing workflow. Batch or real-time. |
| **Plugin** | A modular component that extends functionality -- sources, transforms, sinks, actions, alerts, error handlers. |
| **Hub** | Marketplace for discovering and deploying pre-built pipelines, plugins, and solutions. |
| **Wrangler** | Visual data preparation tool for cleaning, transforming, and previewing data interactively before building a pipeline. |
| **Compute Profile** | Defines the execution environment (provisioner, resources, node counts) for running pipelines. Default is Autoscaling on Dataproc. |

### Design-Time vs. Execution-Time

- **Design-time** (Tenant Project): Cloud Data Fusion UI, Wrangler, Preview, Pipeline Studio, metadata services all run in a Google-managed tenant project.
- **Execution-time** (Customer Project): Pipelines run on ephemeral Managed Service for Apache Spark (Dataproc) clusters provisioned in the customer's project. Clusters are created at pipeline start and deleted after completion.

### Service Accounts

| Service Account | Purpose |
|----------------|---------|
| **Cloud Data Fusion API Service Agent** (design-time) | Google-managed SA in the tenant project; accesses customer project resources during design. |
| **Default Compute Engine SA** (execution-time) | Attached to Dataproc cluster VMs by default; used for accessing GCP resources during pipeline runs. Can be replaced with a custom SA. |

### Pipeline Types

| Type | Description |
|------|-------------|
| **Batch Pipeline** | Runs on a schedule or ad-hoc; provisions and deprovisions Dataproc cluster per run. Uses Spark for execution. |
| **Real-time Pipeline** | Long-running; consumes from streaming sources (Pub/Sub, Kafka) and writes to sinks continuously. Uses Spark Streaming. |
| **Replication** | Continuous, real-time CDC from operational databases (MySQL, SQL Server, Oracle) to BigQuery using log-based replication. |

### Pipeline Orchestration

- **Schedule** -- Batch pipelines can be scheduled by time (cron) or triggered by the completion of upstream pipelines.
- **Triggers** -- A downstream pipeline can be triggered on the success, failure, or stop of one or more upstream pipelines.
- **Cloud Composer integration** -- Recommended for complex multi-pipeline orchestration using Airflow operators.

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Visual, no-code/low-code pipeline design | Higher cost than code-first alternatives (instance always running) |
| 150+ pre-built connectors and plugins | Execution on Dataproc adds cluster startup latency (2-5 min) |
| Wrangler for interactive data preparation | Not ideal for complex custom transformations requiring code |
| Hub for reusable pipelines and plugins | Enterprise edition required for RBAC |
| Separation of design and execution environments | Instance provisioning takes 20-30 minutes |
| Supports batch, real-time, and CDC replication | Real-time pipelines still use Spark Streaming (micro-batch) |
| CDAP-based; portable open-source foundation | Wrangler only supports batch ETL (limited to 1000 rows preview) |

---

## Pricing & Cost Optimization

### Edition Comparison

| Feature | Developer | Basic | Enterprise |
|---------|-----------|-------|------------|
| Intended use | Dev/test/small-scale | Production (moderate) | Mission-critical, large-scale |
| Hourly rate | ~$0.35/hr | ~$1.80/hr | ~$4.80/hr |
| Max concurrent pipelines | 2 | Up to the Dataproc quota | Up to the Dataproc quota |
| RBAC | No | No | Yes |
| Replication | No | Yes | Yes |
| Zone specification | Required | Optional | Optional |
| HA | No | Partial | Full |

*Prices are approximate and vary by region; check official pricing page.*

### Additional Costs

- **Dataproc clusters** -- You pay for the Compute Engine VMs, persistent disks, and network used by the ephemeral Dataproc clusters that execute your pipelines.
- **BigQuery** -- Charges for reading/writing data.
- **Cloud Storage** -- Charges for staging data.
- **Networking** -- Egress charges for cross-region data movement.

### Cost Optimization Strategies

1. **Use Developer edition for dev/test** -- Significantly cheaper than Basic/Enterprise.
2. **Delete instances when not in use** -- Instances incur hourly charges even when idle.
3. **Use Dataproc autoscaling profiles** -- Avoid over-provisioning cluster resources.
4. **Use existing Dataproc clusters** -- Instead of ephemeral clusters, reuse pre-existing clusters to avoid startup/teardown overhead for frequent small jobs.
5. **Transformation pushdown** -- Enable BigQuery pushdown to execute certain transformations directly in BigQuery, reducing Dataproc compute.
6. **Right-size the instance edition** -- Don't use Enterprise if you don't need RBAC.
7. **Schedule pipelines during off-peak hours** for potential spot pricing on Dataproc.
8. **Use batch over real-time** when near-real-time is acceptable -- batch pipelines are cheaper since clusters are ephemeral.

---

## Limitations & Quotas

### API Rate Quotas

| Quota | Value |
|-------|-------|
| Control plane API requests per minute per user per region | 600 |

### Other Limits

| Limit | Detail |
|-------|--------|
| Instance creation time | 20-30 minutes |
| Wrangler preview | First 1000 records only |
| Wrangler | Batch ETL pipelines only |
| Developer edition | Single zone; max 2 concurrent pipelines |
| Dataproc quotas | Pipeline execution subject to Dataproc cluster and Compute Engine quotas |
| BigQuery quotas | Reading/writing to BigQuery subject to BQ quotas |
| Plugin availability | Some plugins are community-contributed; quality and support vary |
| Version upgrades | In-place upgrades supported for minor/patch versions (6.3.0+) |

---

## Security & Compliance

### Network Security

| Type | Description |
|------|-------------|
| **Public instance** | Uses public IPs; directly accesses public internet data sources |
| **Private instance** | Uses private IPs within a VPC; requires VPN/Interconnect for on-premises sources |
| **Private Service Connect** | Recommended for new private instances; provides better isolation via network attachments |

### Authentication & Authorization

- **IAM roles** -- Standard GCP IAM roles control access to Cloud Data Fusion instances and the API.
- **RBAC** (Enterprise only) -- Fine-grained namespace-level access control within an instance.
- **Service accounts** -- Separate design-time and execution-time service accounts with distinct permissions.

### Encryption

- Data encrypted at rest and in transit by default.
- **CMEK** (Customer-Managed Encryption Keys) supported.
- **VPC Service Controls** supported for data exfiltration prevention.

### Compliance

- **Access Transparency** -- Supported; logs actions by Google personnel accessing customer data.
- **Data Residency** -- Instance region controls where design-time data resides; Dataproc region controls execution location.
- **Audit Logging** -- API calls and pipeline executions logged in Cloud Audit Logs.

---

## Operational Excellence & Reliability

### Pipeline Lifecycle

1. **Design** -- Use Studio (drag-and-drop) or Wrangler (interactive data prep) in the Cloud Data Fusion web UI.
2. **Preview** -- Test pipeline logic on a data sample in the tenant project before deploying.
3. **Deploy** -- Submit the pipeline configuration to the instance.
4. **Execute** -- Run manually, on schedule, or via triggers. Cloud Data Fusion provisions a Dataproc cluster, runs the Spark job, and tears down the cluster.
5. **Monitor** -- View run status, logs, and metrics in the web UI. Integrated with Cloud Logging and Cloud Monitoring (Stackdriver).

### High Availability

- Enterprise edition provides higher availability guarantees.
- Pipelines are resilient to individual task failures via Spark's built-in retry mechanisms.
- State management for replication jobs is stored in Cloud Storage.

### Maintenance Windows

- Configurable maintenance windows (RFC 5545 RRULE; FREQ=WEEKLY supported) control when Google applies updates.
- Version support follows a published policy with defined support timelines.

### Monitoring & Alerting

- **Pipeline alerts** -- Configure alerts for pipeline completion, failure, or custom conditions.
- **Cloud Logging** -- Enable Stackdriver logging per instance.
- **Cloud Monitoring** -- Enable Stackdriver monitoring per instance.
- **Replication dashboards** -- Real-time insights into CDC replication performance and data delivery SLAs.

---

## Best Practices

1. **Use private instances** with Private Service Connect for production workloads to ensure network isolation.
2. **Separate namespaces** by team, environment, or data domain for logical isolation within an instance.
3. **Use custom service accounts** instead of the default Compute Engine SA for pipeline execution.
4. **Enable RBAC** (Enterprise) for multi-team environments.
5. **Leverage the Hub** for pre-built pipelines and plugins rather than building from scratch.
6. **Use Wrangler** for initial data exploration and cleaning before building the full pipeline.
7. **Test with Preview** before deploying to avoid wasted Dataproc costs.
8. **Use macros and runtime arguments** to make pipelines reusable across environments and datasets.
9. **Enable Transformation pushdown** to BigQuery when possible to reduce Spark compute costs.
10. **Orchestrate with Cloud Composer** for complex multi-pipeline workflows rather than relying solely on built-in triggers.
11. **Monitor Dataproc cluster creation** -- If clusters fail to provision, check Compute Engine quotas and network configurations.
12. **Version pin your instances** -- Specify a version when creating instances for consistency; test upgrades before applying to production.

---

## Alternatives & Comparison

| Feature | Cloud Data Fusion | Dataflow | Dataform | Dataproc (Spark) |
|---------|-------------------|----------|----------|-------------------|
| Paradigm | Visual ETL/ELT | Code-first (Beam) | SQL ELT | Code-first (Spark) |
| Interface | Drag-and-drop UI | SDK (Java/Python/Go) | SQLX editor | SDK / notebooks |
| Streaming | Spark Streaming | Native Apache Beam | No | Spark Streaming |
| Managed | Instance-based | Fully serverless | Fully managed | Cluster-based |
| CDC/Replication | Yes (built-in) | Custom code | No | Custom code |
| Cost model | Instance hourly + Dataproc | Per-job (vCPU/mem) | Free (BQ only) | Cluster hourly |
| Target audience | Data integrators, analysts | Data engineers | Analytics engineers | Data engineers, data scientists |
| Learning curve | Low (visual) | High (Beam SDK) | Medium (SQL) | Medium-High (Spark) |

**When to choose Cloud Data Fusion**:
- You need a visual, low-code data integration tool
- You have diverse data sources requiring many connectors
- You need CDC/replication from operational databases to BigQuery
- Your team includes non-developers who need to build pipelines
- You want a managed CDAP platform

---

## Exam Tips & Pitfalls

1. **Cloud Data Fusion is CDAP-based** -- Know that it uses CDAP under the hood and runs pipelines on Dataproc (Spark).
2. **Three editions** -- Developer (dev/test, single zone, 2 concurrent pipelines), Basic (production), Enterprise (RBAC, mission-critical). Know which features require Enterprise.
3. **Execution environment** -- Pipelines run on Dataproc in the customer's project, NOT in the Cloud Data Fusion tenant project. Design-time tools (Wrangler, Preview) run in the tenant project.
4. **Instance creation** -- Takes 20-30 minutes. You're charged hourly for running instances.
5. **Wrangler** -- Visual data prep tool; only works with batch ETL pipelines; previews limited to 1000 rows.
6. **Hub** -- Marketplace for plugins and sample pipelines. Plugins auto-update when new versions are released.
7. **Private vs. Public instances** -- Private instances use private IPs within a VPC. For on-premises connectivity, use VPN/Interconnect with a private instance.
8. **Replication** -- CDC from MySQL, SQL Server, Oracle to BigQuery. Uses log-based replication (binary logs, CDC tables, LogMiner).
9. **Transformation pushdown** -- Can push certain transforms to BigQuery to avoid Spark processing. Important for cost optimization questions.
10. **Cloud Data Fusion vs. Dataflow** -- Data Fusion is visual/low-code; Dataflow is code-first. If the exam says "visual ETL" or "drag-and-drop," think Data Fusion. If it says "streaming with exactly-once" or "Apache Beam," think Dataflow.
11. **Cloud Data Fusion vs. Dataproc** -- Both use Spark. Data Fusion adds the visual pipeline design layer, managed pipeline lifecycle, and connector ecosystem on top of Dataproc.
12. **RBAC** -- Only available in Enterprise edition. If the exam mentions fine-grained access control within the data integration tool, Enterprise is required.

---

## References

- [Cloud Data Fusion Overview](https://docs.cloud.google.com/data-fusion/docs/concepts/overview)
- [Cloud Data Fusion Console Overview](https://docs.cloud.google.com/data-fusion/docs/concepts/console-overview)
- [Create a Data Pipeline (Quickstart)](https://docs.cloud.google.com/data-fusion/docs/create-data-pipeline)
- [Wrangler Overview](https://docs.cloud.google.com/data-fusion/docs/concepts/wrangler-overview)
- [Replication Overview](https://docs.cloud.google.com/data-fusion/docs/concepts/replication)
- [Studio Overview](https://docs.cloud.google.com/data-fusion/docs/concepts/studio-overview)
- [Networking](https://docs.cloud.google.com/data-fusion/docs/concepts/networking)
- [Configure Private Service Connect](https://docs.cloud.google.com/data-fusion/docs/how-to/configure-private-service-connect)
- [Service Accounts](https://docs.cloud.google.com/data-fusion/docs/concepts/service-accounts)
- [Quotas](https://docs.cloud.google.com/data-fusion/quotas)
- [Pricing](https://cloud.google.com/data-fusion/pricing)
- [Release Notes](https://docs.cloud.google.com/data-fusion/docs/release-notes)
- [Schedule Pipelines](https://docs.cloud.google.com/data-fusion/docs/how-to/schedule-pipelines)
- [Orchestrate Pipelines](https://docs.cloud.google.com/data-fusion/docs/concepts/orchestrate-pipelines)
- [Cloud Data Fusion Plugins](https://docs.cloud.google.com/data-fusion/plugins)

---

# Prompting LLMs for Query Generation -- Deep Dive for GCP Professional Data Engineer

## Executive Summary

Google Cloud provides multiple ways to leverage Large Language Models (LLMs) for query generation and data analysis within the BigQuery ecosystem. The primary mechanisms are: (1) **Gemini in BigQuery** -- interactive natural language to SQL generation within the BigQuery Studio UI, and (2) **ML.GENERATE_TEXT / AI.GENERATE_TEXT** -- SQL functions that invoke Vertex AI LLMs from within BigQuery queries to generate text, including SQL, from data stored in tables. These capabilities enable data analysts and engineers to use natural language to explore data, generate queries, perform classification, sentiment analysis, and other generative AI tasks directly against their data warehouse. Understanding these features is increasingly important for the Professional Data Engineer exam as AI/ML integration becomes a core part of modern data platforms.

---

## Architecture

### 1. Gemini in BigQuery (Interactive SQL Generation)

Gemini in BigQuery provides AI-assisted coding features directly in the BigQuery Studio query editor:

| Feature | Description |
|---------|-------------|
| **SQL Auto-generation** | Enter a natural language comment (`/* prompt */`) in the query editor; Gemini generates corresponding SQL |
| **SQL Generation Tool** | Dedicated side panel for entering natural language prompts to generate SQL queries |
| **Auto-completion** (Preview) | Context-aware SQL completions as you type |
| **Query Explanation** | Gemini explains existing SQL queries in natural language |
| **Comment-to-SQL** | Highlight SQL with embedded NL comments; Gemini converts comments to SQL |
| **Python Code Generation** | Generate Python code in BigQuery notebooks |
| **BigQuery DataFrames** | Generate bigframes (pandas-compatible) code |

**How it works**: Gemini uses the metadata of recently queried tables (schema, column names, descriptions) to generate contextually relevant SQL. It does NOT read your actual data -- only metadata.

### 2. ML.GENERATE_TEXT / AI.GENERATE_TEXT (Programmatic LLM Invocation)

These BigQuery ML functions let you invoke Vertex AI models from within SQL queries:

```
-- Step 1: Create a remote model pointing to a Vertex AI LLM
CREATE OR REPLACE MODEL `project.dataset.gemini_model`
  REMOTE WITH CONNECTION DEFAULT
  OPTIONS (ENDPOINT = 'gemini-2.5-flash');

-- Step 2: Use ML.GENERATE_TEXT to generate text from table data
SELECT *
FROM ML.GENERATE_TEXT(
  MODEL `project.dataset.gemini_model`,
  (SELECT CONCAT('Classify this review: ', review_text) AS prompt
   FROM `project.dataset.reviews`),
  STRUCT(1024 AS max_output_tokens, 0.2 AS temperature)
);
```

**Architecture flow**:
1. You create a **BigQuery ML remote model** that references a Vertex AI endpoint (Gemini, Claude, Mistral, Llama, etc.)
2. The remote model uses a **BigQuery connection** (Cloud Resource connection) with a service account that has Vertex AI permissions
3. You call `ML.GENERATE_TEXT` or `AI.GENERATE_TEXT` with a query that produces a `prompt` column
4. BigQuery sends each prompt row to the Vertex AI model and returns the response

### Supported Models

| Model Family | Examples | Notes |
|-------------|----------|-------|
| **Gemini** (Google) | gemini-2.5-flash, gemini-2.5-pro, gemini-2.0-flash | GA and Preview; supports multimodal input via object tables |
| **Claude** (Anthropic) | claude-sonnet-4, claude-haiku-4-5, claude-opus-4 | Text-only input in BigQuery ML |
| **Mistral AI** | mistral-large-2411, mistral-small-2503 | Text-only |
| **Llama** (Meta) | llama-4-scout, llama-3.1-405b | Via OpenAPI endpoint format |
| **Open models** | Various supported open models | Via Vertex AI Model Garden |
| **Fine-tuned models** | Fine-tuned Gemini models | Via Vertex AI tuning |

### AI.GENERATE_TEXT vs. ML.GENERATE_TEXT

- **AI.GENERATE_TEXT** -- Newer function with simplified output column names. Recommended for new queries.
- **ML.GENERATE_TEXT** -- Original function with more verbose output (nested JSON). Still fully supported.

Both functions accept the same model types and parameters.

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Generate SQL without deep SQL expertise | LLM-generated SQL may be incorrect or suboptimal; always review |
| Analyze unstructured data at scale (classification, sentiment, extraction) | Vertex AI API costs per request (token-based pricing) |
| No data movement -- LLM runs against data in BigQuery | Latency: each row is a separate API call to Vertex AI |
| Supports multiple model families (Gemini, Claude, Mistral, Llama) | Rate limits and quotas on Vertex AI API |
| Interactive SQL generation speeds up exploratory analysis | Gemini uses only metadata, not actual data values, for SQL generation |
| Global endpoint available for Gemini (better availability) | Cannot control processing region with global endpoint |
| Works with object tables for multimodal (image, audio, video) analysis | Video analysis limited to first 2 minutes |

---

## Pricing & Cost Optimization

### Gemini in BigQuery (Interactive Features)

- Gemini SQL generation, auto-completion, and explanation are included with **Gemini Code Assist** subscription or BigQuery editions (check current bundling).
- No per-query charge for the AI assistance itself.

### ML.GENERATE_TEXT / AI.GENERATE_TEXT

- You pay **Vertex AI inference costs** based on the model used (per input/output token).
- You also pay standard **BigQuery compute costs** for the query that generates the prompts.
- Pricing varies significantly by model:

| Model | Approximate Input Cost | Approximate Output Cost |
|-------|----------------------|------------------------|
| Gemini 2.5 Flash | $0.15 / 1M tokens | $0.60 / 1M tokens |
| Gemini 2.5 Pro | $1.25 / 1M tokens | $10.00 / 1M tokens |
| Claude Sonnet 4 | $3.00 / 1M tokens | $15.00 / 1M tokens |

*Prices are approximate and subject to change; check Vertex AI pricing page.*

### Cost Optimization Strategies

1. **Minimize input rows** -- Write query results to a staging table first, then reference that table in `ML.GENERATE_TEXT`. Avoid sending unnecessary rows to the model.
2. **Use cheaper models** -- Gemini Flash is significantly cheaper than Pro for many tasks.
3. **Limit `max_output_tokens`** -- Set it to the minimum needed for your task.
4. **Avoid `LIMIT`/`OFFSET` in the prompt query** -- These clauses process all data first, then filter. Instead, pre-filter with `WHERE` clauses or use a pre-materialized table.
5. **Batch similar prompts** -- Group related data into single prompts where possible to reduce API call overhead.
6. **Cache results** -- Store LLM outputs in a table to avoid re-processing the same data.
7. **Use lower temperature** (e.g., 0.0-0.2) for deterministic tasks like classification to get consistent results.

---

## Limitations & Quotas

| Limitation | Detail |
|------------|--------|
| Max output tokens | Varies by model; typically 1,024-8,192 tokens |
| Video analysis | First 2 minutes only for object table video inputs |
| Model availability | Must be available in the region where the BigQuery dataset resides |
| Connection requirement | Remote models require a BigQuery Cloud Resource connection |
| Prompt column | Input query must produce a column named `prompt` |
| Rate limits | Subject to Vertex AI quota (requests per minute, tokens per minute) |
| Object table formats | Must match Gemini API supported mimeTypes |
| Claude/Mistral input | Text-only in BigQuery ML (no multimodal) |
| Global endpoint | Cannot control data processing region; not suitable for data residency requirements |
| Gemini SQL generation | Uses table metadata only; may not understand data semantics without good column descriptions |
| AI.GENERATE_TEXT with Gemini 2.5 | Incurs charges for the thinking process |

---

## Security & Compliance

### IAM Roles Required

| Role | Purpose |
|------|---------|
| `roles/bigquery.dataEditor` | Create datasets, tables, and models |
| `roles/bigquery.connectionsAdmin` | Create and manage BigQuery connections |
| `roles/bigquery.jobUser` | Run BigQuery jobs |
| `roles/resourcemanager.projectIamAdmin` | Grant permissions to the connection's service account |
| `roles/bigquery.admin` | Required to configure the default connection |

### Connection Service Account

- The BigQuery connection has an associated service account that needs **Vertex AI User** permissions to invoke models.
- For object table analysis, the SA also needs **Storage Admin** on the GCS bucket.

### Data Privacy

- **Gemini in BigQuery** uses table **metadata only** (schema, column names, descriptions) for SQL generation -- it does not read row-level data.
- **ML.GENERATE_TEXT** sends actual data (the `prompt` column content) to the Vertex AI model endpoint. Ensure compliance with data handling policies.
- Data sent to Vertex AI is subject to Google Cloud's data processing terms; it is NOT used to train Google models.

### Global Endpoint Warning

- Using the Gemini global endpoint (`locations/global/...`) means you cannot control or know the region where processing happens. Do NOT use if you have data residency requirements.

---

## Operational Excellence & Reliability

### Gemini SQL Generation Best Practices

1. **Query relevant tables first** -- Gemini uses metadata of recently queried tables for context. Query a table before asking Gemini to generate SQL about it.
2. **Be specific in prompts** -- "Show me the top 10 customers by revenue in Q4 2024" is better than "show me customer data."
3. **Use table and column descriptions** -- Well-documented schemas improve Gemini's SQL generation accuracy.
4. **Review and test generated SQL** -- Always review, refine, and test before using in production.
5. **Use the Refine feature** -- Iterate on generated SQL by providing additional instructions.

### ML.GENERATE_TEXT Best Practices

1. **Pre-filter data** -- Materialize the minimal set of rows into a staging table before calling the function.
2. **Use structured output** (Gemini) -- Request JSON output for classification/extraction tasks to simplify downstream processing.
3. **Handle errors** -- ML.GENERATE_TEXT returns errors in the response; filter for and handle failed rows.
4. **Set appropriate temperature** -- Use 0.0 for deterministic tasks (classification), higher for creative tasks.
5. **Monitor token usage** -- Track Vertex AI usage to manage costs and stay within quotas.

### Prompt Engineering for Data Tasks

| Task | Prompt Pattern |
|------|---------------|
| **Classification** | "Classify the following text into one of these categories: [A, B, C]. Text: {text}" |
| **Sentiment Analysis** | "Rate the sentiment of this review as POSITIVE, NEGATIVE, or NEUTRAL: {review}" |
| **Entity Extraction** | "Extract all product names mentioned in this text and return as JSON: {text}" |
| **SQL Generation** | "Write a GoogleSQL query to find the top 10 customers by total order value from the orders table" |
| **Data Summarization** | "Summarize the following customer support ticket in one sentence: {ticket}" |
| **Data Cleaning** | "Standardize this address to US postal format: {address}" |

---

## Best Practices

1. **Document your schemas** -- Add descriptions to tables and columns in BigQuery; this improves Gemini's SQL generation quality.
2. **Use AI.GENERATE_TEXT for new code** -- It has simplified output column names compared to ML.GENERATE_TEXT.
3. **Pre-materialize prompt data** -- Write filtered data to a table before calling generate functions to minimize Vertex AI costs.
4. **Use system instructions** (Gemini) -- Provide context about your data domain in the prompt for better results.
5. **Implement few-shot prompting** -- Include 2-3 examples in the prompt for classification and extraction tasks.
6. **Validate LLM outputs** -- Never trust LLM-generated SQL blindly; always validate against expected results.
7. **Use BigQuery connections wisely** -- Create connections per environment (dev/prod) with appropriate service accounts.
8. **Cache LLM results** -- Store outputs in tables to avoid re-processing; use incremental processing for new data only.
9. **Choose the right model** -- Use Flash for simple tasks (cheaper, faster), Pro for complex reasoning, Claude for tasks where Anthropic models excel.
10. **Leverage the global endpoint** (when data residency allows) to improve availability and reduce 429 errors.

---

## Alternatives & Comparison

| Feature | Gemini in BigQuery | ML.GENERATE_TEXT | Vertex AI (direct) | Gemini API | Looker + Gemini |
|---------|-------------------|------------------|---------------------|------------|-----------------|
| Use case | Interactive SQL generation | Batch LLM inference on BQ data | General-purpose AI/ML | App development | BI with NL queries |
| Data location | BQ (metadata only) | BQ tables | Any (via API) | Any (via API) | Looker semantic model |
| Coding required | No | SQL only | Python/REST | Python/REST | No |
| Batch processing | No | Yes | Yes (Batch API) | Yes | No |
| Multimodal | No | Yes (Gemini + object tables) | Yes | Yes | No |
| Cost | Included with BQ | BQ + Vertex AI tokens | Vertex AI tokens | Gemini API tokens | Looker + Gemini |

**When to choose**:
- **Gemini in BigQuery**: Exploratory analysis, ad-hoc query generation, learning SQL
- **ML.GENERATE_TEXT / AI.GENERATE_TEXT**: Batch processing of data through LLMs at scale (classification, extraction, enrichment)
- **Vertex AI direct**: Custom ML pipelines, fine-tuning, complex multi-step AI workflows

---

## Exam Tips & Pitfalls

1. **ML.GENERATE_TEXT requires a remote model** -- You must first `CREATE MODEL ... REMOTE WITH CONNECTION ... OPTIONS(ENDPOINT = '...')` before using the function.
2. **The prompt column** -- The input query must produce a column named `prompt`. If your table doesn't have one, use `SELECT col AS prompt`.
3. **AI.GENERATE_TEXT vs. ML.GENERATE_TEXT** -- AI.GENERATE_TEXT is the newer, recommended function. Both work the same way; AI version has cleaner output columns.
4. **Connection and service account** -- The BigQuery connection's service account needs Vertex AI permissions. This is a common setup step.
5. **Gemini in BigQuery uses metadata only** -- It does NOT read your data to generate SQL. It uses column names, types, and descriptions.
6. **Do not use LIMIT/OFFSET in prompt queries** -- This processes all data first, then filters. Use WHERE clauses or pre-materialize.
7. **Cost awareness** -- Each row in ML.GENERATE_TEXT is a separate Vertex AI API call. Processing millions of rows is expensive.
8. **Data Canvas** (Preview) -- A visual, AI-driven data exploration tool in BigQuery Studio that uses natural language. May appear in newer exam questions.
9. **Temperature parameter** -- Lower = more deterministic (0.0 for classification); higher = more creative. Default varies by model.
10. **Supported models** -- Know that Gemini, Claude, Mistral, and Llama are all supported via remote models. Gemini supports multimodal (text + images/video); others are text-only in BigQuery ML.
11. **Global endpoint** -- Improves availability but cannot guarantee data processing region. Important for data sovereignty questions.
12. **Thinking tokens** -- Gemini 2.5 models charge for the thinking process. This is an additional cost factor.

---

## References

- [Write SQL with Gemini in BigQuery](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini)
- [Generate Text (AI.GENERATE_TEXT tutorial)](https://docs.cloud.google.com/bigquery/docs/generate-text)
- [ML.GENERATE_TEXT Function Reference](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-text)
- [AI.GENERATE_TEXT Function Reference](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-text)
- [CREATE MODEL for Remote Models](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model)
- [Generative AI Overview in BigQuery](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview)
- [Introduction to Prompt Design](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/introduction-prompt-design)
- [BigQuery ML Remote Model Locations](https://docs.cloud.google.com/bigquery/docs/locations#locations-for-remote-models)
- [Gemini in BigQuery Setup](https://docs.cloud.google.com/bigquery/docs/gemini-set-up)
- [BigQuery Connections](https://docs.cloud.google.com/bigquery/docs/working-with-connections)

---

# Data Validation -- Deep Dive for GCP Professional Data Engineer

## Executive Summary

Data validation is a critical practice in data engineering that ensures data meets quality expectations before it is used for analytics, machine learning, or business decisions. Google Cloud provides multiple tools and patterns for data validation across the data lifecycle: **TensorFlow Data Validation (TFDV)** for ML pipeline schema enforcement and anomaly detection, **Dataplex/Knowledge Catalog Auto Data Quality** for rule-based data quality scanning in BigQuery, **Dataplex Data Quality Tasks (CloudDQ)** for YAML-defined quality checks, **Dataform assertions** for inline SQL-based quality testing, and **custom validation in Dataflow** using Apache Beam transforms. Understanding when and how to apply each tool is essential for the Professional Data Engineer certification.

---

## Architecture

### Data Validation Across the Pipeline

```
Sources --> Ingestion --> [Validation] --> Transform --> [Validation] --> Serve --> [Validation]
           (Schema      (Schema          (Assertions,    (Anomaly     (Monitoring,
            enforcement,  checks,          business        detection,    data
            format        data quality     rules,          drift         contracts)
            validation)   scans)           completeness)   detection)
```

### Key Validation Tools on GCP

| Tool | Where It Fits | Best For |
|------|---------------|----------|
| **TFDV (TensorFlow Data Validation)** | ML pipelines (TFX) | Schema inference, anomaly detection, skew/drift detection between training and serving data |
| **Dataplex Auto Data Quality** | BigQuery tables | Rule-based scanning with built-in rules, monitoring, alerting, and managed execution |
| **Dataplex Data Quality Tasks (CloudDQ)** | BigQuery + GCS tables | YAML-defined quality rules, serverless Spark execution, incremental validation |
| **Dataform Assertions** | BigQuery (Dataform workflows) | Inline quality checks during SQL transformations |
| **Dataflow Custom Validation** | Apache Beam pipelines | Real-time and batch validation during ETL/ELT processing |
| **BigQuery Constraints** | BigQuery tables | Primary key and foreign key constraints (informational, not enforced), NOT NULL columns |
| **Great Expectations** | Any data (open-source) | Comprehensive validation framework; can run on Dataproc or Dataflow |

---

## TensorFlow Data Validation (TFDV)

### Overview

TFDV is a library for exploring, validating, and monitoring ML data at scale. It is a core component of **TFX (TensorFlow Extended)** pipelines.

### Key Capabilities

| Capability | Description |
|-----------|-------------|
| **Statistics Generation** | Compute descriptive statistics from datasets using `tfdv.generate_statistics_from_csv()` or `tfdv.generate_statistics_from_tfrecord()` |
| **Schema Inference** | Auto-generate a schema from training data statistics using `tfdv.infer_schema()` -- defines feature types, domains, presence, valency |
| **Anomaly Detection** | Validate data against a schema using `tfdv.validate_statistics()` -- detects missing features, out-of-range values, unexpected types |
| **Training-Serving Skew Detection** | Compare training data distributions with serving data to detect distribution skew |
| **Drift Detection** | Compare consecutive data spans (e.g., day N vs. day N+1) using L-infinity distance (categorical) or Jensen-Shannon divergence (numeric) |
| **Schema Environments** | Define different schemas for training vs. serving (e.g., label column only in training) |

### TFDV Workflow

```python
import tensorflow_data_validation as tfdv

# 1. Generate statistics
train_stats = tfdv.generate_statistics_from_csv(data_location=TRAIN_DATA)

# 2. Infer schema
schema = tfdv.infer_schema(statistics=train_stats)
tfdv.display_schema(schema=schema)

# 3. Validate evaluation data
eval_stats = tfdv.generate_statistics_from_csv(data_location=EVAL_DATA)
anomalies = tfdv.validate_statistics(statistics=eval_stats, schema=schema)
tfdv.display_anomalies(anomalies)

# 4. Configure environments (training vs. serving)
schema.default_environment.append('TRAINING')
schema.default_environment.append('SERVING')
tfdv.get_feature(schema, 'label').not_in_environment.append('SERVING')

# 5. Check for skew and drift
payment_type = tfdv.get_feature(schema, 'payment_type')
payment_type.skew_comparator.infinity_norm.threshold = 0.01
company = tfdv.get_feature(schema, 'company')
company.drift_comparator.infinity_norm.threshold = 0.001

skew_anomalies = tfdv.validate_statistics(
    train_stats, schema,
    previous_statistics=eval_stats,
    serving_statistics=serving_stats
)
```

### Key Design Patterns

- **Auto-generated schema is a starting point** -- Always review and refine the inferred schema.
- **Versioned schemas** -- Check schemas into version control and promote them through the pipeline explicitly.
- **Continuous validation** -- Run TFDV in production to detect data drift early.
- **Schema environments** -- Use `not_in_environment` to handle features that differ between training and serving.
- **Threshold tuning** -- Set skew/drift thresholds iteratively based on domain knowledge.

---

## Dataplex Auto Data Quality

### Overview

Dataplex (Knowledge Catalog) Auto Data Quality provides managed, rule-based data quality scanning for BigQuery and Iceberg REST Catalog tables. It runs in a Google-managed tenant project (no infrastructure setup needed).

### Key Features

| Feature | Description |
|---------|-------------|
| **Built-in Rules** | Non-null, uniqueness, set/range checks, regex patterns, SQL expressions, row-level and aggregate-level rules |
| **Rule Recommendations** | Auto-generate rules from data profiling scan results |
| **Data Quality Scan** | A managed job that evaluates rules against a table |
| **Dimensions** | Rules are grouped by dimension: Freshness, Volume, Completeness, Validity, Consistency, Accuracy, Uniqueness |
| **Monitoring & Alerting** | Cloud Logging integration, email notifications, quality score thresholds |
| **Failed Records Query** | Auto-generated query to retrieve rows that failed validation |
| **Rules as Code** | Manage rules in YAML/JSON and deploy via Terraform or API |
| **Reusable Rule Templates** | Create templates for common patterns (email validation, FK checks) and share across scans |

### Quality Score

Each scan produces a **data quality score** (0-100%) at the table level and per dimension. You can set alerts when the score drops below a threshold.

### Rule Types

| Rule Type | Example |
|-----------|---------|
| `NON_NULL_EXPECTATION` | Column must not contain nulls |
| `SET_EXPECTATION` | Column values must be in a defined set |
| `RANGE_EXPECTATION` | Numeric column must be within min/max range |
| `REGEX_EXPECTATION` | Column must match a regex pattern |
| `UNIQUENESS_EXPECTATION` | Column values must be unique |
| `STATISTIC_RANGE_EXPECTATION` | Aggregate statistics must be within range |
| `ROW_CONDITION_EXPECTATION` | Custom SQL expression must be true for each row |
| `TABLE_CONDITION_EXPECTATION` | Custom SQL expression must be true at table level |
| `SQL_ASSERTION` | Custom SQL query that must return zero rows |

### Limitations

- Rule recommendations not supported in gcloud CLI
- Fixed dimension names (7 predefined); custom names available via API/CLI
- Max 1000 rules per scan
- Column-level scores only via API
- Only BigQuery and Iceberg REST Catalog tables supported

---

## Dataplex Data Quality Tasks (CloudDQ)

### Overview

A legacy (but still supported) offering based on the open-source [CloudDQ](https://github.com/GoogleCloudPlatform/cloud-data-quality) engine. Uses YAML specification files stored in GCS to define quality rules, which are converted to BigQuery SQL and executed via serverless Spark.

### Key Features

- Customizable YAML syntax for rule definitions
- Serverless execution (no infrastructure setup)
- Zero-copy; rules pushed down to BigQuery as SQL
- Schedulable via Knowledge Catalog scheduler or external orchestrators (Airflow)
- Results stored in a BigQuery table
- Incremental validations (only validate new partitions)

### YAML Structure

```yaml
row_filters:
  NONE:
    filter_sql_expr: |- 
      True

rules:
  VALUE_ZERO_OR_POSITIVE:
    rule_type: CUSTOM_SQL_EXPR
    dimension: correctness
    params:
      custom_sql_expr: |-
        $column >= 0
  
  VALID_ITEM_ID:
    rule_type: REGEX
    dimension: conformance
    params:
      pattern: |-
        [A-Z]{5}[0-9]{15}

rule_bindings:
  TRANSACTION_AMOUNT_VALID:
    entity_uri: bigquery://projects/PROJECT/datasets/DATASET/tables/TABLE
    column_id: amount
    row_filter_id: NONE
    rule_ids:
      - VALUE_ZERO_OR_POSITIVE
```

### Recommendation

Google recommends migrating to **Auto Data Quality** for new implementations, as it provides a fully managed experience with a richer feature set.

---

## Dataform Assertions

### Overview

Dataform provides built-in assertions that run automatically after table creation within Dataform SQL workflows.

### Assertion Types

| Type | Description |
|------|-------------|
| `nonNull` | Specified columns must not contain NULL values |
| `uniqueKey` | Specified column(s) must have unique values |
| `uniqueKeys` | Multiple key combinations must be unique |
| `rowConditions` | Custom SQL conditions that must be true for all rows |
| **Custom assertions** | Standalone `.sqlx` files with `type: "assertion"` that return failing rows |

### Example

```sql
config {
  type: "table",
  assertions: {
    uniqueKey: ["user_id"],
    nonNull: ["user_id", "customer_id", "email"],
    rowConditions: [
      'signup_date is null or signup_date > "2022-01-01"',
      'email like "%@%.%"'
    ]
  }
}
SELECT ...
```

### Key Behavior

- Assertions run **after** the table is created, not before.
- A failed assertion does **not** roll back the table creation.
- To block downstream actions on assertion failure, add the assertion as an explicit dependency of the downstream action.
- Custom assertions (`type: "assertion"`) are standalone files that return rows violating the condition.

---

## Data Validation in Dataflow (Apache Beam)

### Patterns

| Pattern | Description |
|---------|-------------|
| **Schema validation** | Validate incoming records against an expected schema (e.g., Avro, JSON Schema) using `ParDo` |
| **Dead-letter queue** | Route invalid records to a separate PCollection/sink for analysis; continue processing valid records |
| **Custom DoFn validation** | Apply business rules in a `DoFn` (null checks, range checks, format validation) |
| **Side outputs** | Use `TupleTag` to separate valid and invalid records |
| **TFDV integration** | Run TFDV within a Beam pipeline for schema validation at scale |
| **Windowed validation** | Aggregate validation metrics per window for streaming quality monitoring |

### Example: Dead-Letter Pattern

```python
class ValidateRecord(beam.DoFn):
    def process(self, element):
        if element['amount'] is not None and element['amount'] >= 0:
            yield element
        else:
            yield beam.pvalue.TaggedOutput('dead_letter', element)

results = (
    pipeline
    | 'Read' >> beam.io.ReadFromPubSub(...)
    | 'Validate' >> beam.ParDo(ValidateRecord())
        .with_outputs('dead_letter', main='valid')
)

results.valid | 'Write Valid' >> beam.io.WriteToBigQuery(...)
results.dead_letter | 'Write Invalid' >> beam.io.WriteToBigQuery(dead_letter_table)
```

---

## BigQuery Native Validation

### Constraints

| Constraint | Behavior |
|-----------|----------|
| `NOT NULL` | Enforced; rejects rows with NULL values in the column |
| `PRIMARY KEY` | Informational only; NOT enforced but used by query optimizer |
| `FOREIGN KEY` | Informational only; NOT enforced but used by query optimizer |

### Column-Level Security

- **Policy tags** enforce column-level access control.
- **Data masking** can be applied via policy tags to redact sensitive data.

### Data Profiling

- **Dataplex Data Profiling** scans compute statistics, distributions, and patterns for BigQuery columns.
- Profile results can be used to auto-generate data quality rules.

---

## Tradeoffs

| Tool | Strengths | Weaknesses |
|------|-----------|------------|
| **TFDV** | ML-specific (schema, skew, drift); integrates with TFX | Python only; primarily for ML pipelines |
| **Auto Data Quality** | Managed, rich rules, monitoring, alerts, rules-as-code | BigQuery/Iceberg only; max 1000 rules |
| **CloudDQ Tasks** | YAML-based, open-source, incremental | Legacy; being superseded by Auto DQ |
| **Dataform Assertions** | Inline with SQL transforms; zero additional cost | BigQuery only; post-creation (no prevention); limited to SQL |
| **Dataflow Validation** | Real-time; custom logic; dead-letter pattern | Requires coding; no declarative rule engine |
| **BigQuery Constraints** | Simple, native | PK/FK not enforced; only NOT NULL is enforced |

---

## Pricing & Cost Optimization

| Tool | Cost |
|------|------|
| **TFDV** | Free (open-source library); compute costs on Dataflow/Dataproc if run at scale |
| **Auto Data Quality** | Knowledge Catalog scan costs (BigQuery query costs + tenant project compute); no charge for organizer/scheduler |
| **CloudDQ Tasks** | BigQuery query costs + Managed Service for Apache Spark (serverless Spark) costs |
| **Dataform Assertions** | Free (included in BigQuery query costs) |
| **Dataflow Validation** | Included in Dataflow job costs (vCPU, memory) |

### Optimization Tips

1. **Use incremental validations** -- Only validate new data partitions to reduce BigQuery scan costs.
2. **Sample data** for profiling and initial rule development.
3. **Use Auto DQ rule recommendations** based on profiling scans to avoid manual rule authoring.
4. **Combine validation with transformation** -- In Dataform, add assertions inline with table definitions. In Dataflow, validate within the same pipeline.
5. **Set appropriate thresholds** -- Don't fail on minor deviations; use percentage-based thresholds.
6. **Use BigQuery reservations** for predictable DQ scanning costs.

---

## Limitations & Quotas

| Tool | Key Limitations |
|------|----------------|
| **TFDV** | Best suited for structured/tabular data; schema inference is best-effort; requires manual refinement |
| **Auto Data Quality** | Max 1000 rules per scan; BigQuery and Iceberg only; column-level scores only via API |
| **CloudDQ Tasks** | Legacy; serverless Spark execution adds startup latency |
| **Dataform Assertions** | Post-creation only; no rollback on failure; SQL-based only |
| **Dataflow Validation** | Custom code required; no declarative rule engine |
| **BigQuery PK/FK** | NOT enforced; informational only for query optimization |

---

## Security & Compliance

### Data Quality as a Compliance Control

- Regulatory frameworks (GDPR, CCPA, SOX) often require data quality measures.
- Data quality results can be stored, tagged, and audited in Dataplex/Data Catalog.
- Quality scores and rule results can be monitored and alerted via Cloud Logging.

### Data Contracts

A **data contract** is a formal agreement between data producers and consumers about data quality expectations:

| Contract Element | Implementation on GCP |
|-----------------|----------------------|
| Schema | BigQuery schema, TFDV schema, Avro/Protobuf schema |
| Quality rules | Dataplex Auto DQ rules, Dataform assertions |
| Freshness SLA | Dataplex freshness dimension, Cloud Monitoring alerts |
| Completeness | Non-null rules, row count expectations |
| Ownership | Data Catalog business context, Dataplex governance |

### Schema Enforcement

| Layer | Mechanism |
|-------|-----------|
| **Ingestion** | Pub/Sub schemas (Avro, Protobuf), BigQuery schema on load |
| **Processing** | Dataflow schema validation, TFDV in TFX |
| **Storage** | BigQuery table schema, NOT NULL constraints |
| **Serving** | BigQuery views with validation logic, policy tags |

---

## Operational Excellence & Reliability

### Validation Pipeline Patterns

1. **Gate pattern** -- Validation runs as a gate between pipeline stages; downstream processing is blocked until validation passes.
2. **Monitor pattern** -- Validation runs in parallel with the main pipeline; alerts on failures but does not block.
3. **Dead-letter pattern** -- Invalid records are diverted to a separate destination; valid records continue through the pipeline.
4. **Reconciliation pattern** -- Compare source and destination counts/checksums after a pipeline run.

### Monitoring & Alerting

- **Dataplex Cloud Logging** -- `data_scan` and `data_quality_scan_rule_result` log entries for every quality scan.
- **Email notifications** -- Configure alerts for quality score drops, job failures, or job completions.
- **Cloud Monitoring dashboards** -- Create custom dashboards for data quality metrics.
- **TFDV** -- Integrate anomaly detection results into your CI/CD pipeline for ML models.

---

## Best Practices

1. **Validate early and often** -- Add validation at ingestion, transformation, and serving layers.
2. **Use the right tool for the job** -- TFDV for ML pipelines, Auto DQ for BigQuery quality, Dataform assertions for SQL transforms, Dataflow for real-time validation.
3. **Define data contracts** between producers and consumers with explicit schema, quality rules, and SLAs.
4. **Version your schemas** -- Check TFDV schemas and DQ rule YAML files into version control.
5. **Automate quality scans** -- Schedule Auto DQ scans or CloudDQ tasks to run after every data load.
6. **Use profiling to discover rules** -- Run Dataplex data profiling first, then use rule recommendations.
7. **Handle invalid data gracefully** -- Use dead-letter queues in Dataflow; don't silently drop records.
8. **Monitor quality trends** -- Track quality scores over time to detect gradual degradation.
9. **Use incremental validation** for large tables to minimize costs and execution time.
10. **Document validation rules** alongside the data they protect using Data Catalog tags or Dataplex metadata.

---

## Alternatives & Comparison

| Feature | TFDV | Auto Data Quality | CloudDQ Tasks | Dataform | Great Expectations | Soda |
|---------|------|-------------------|---------------|----------|--------------------|------|
| Rule types | Schema, skew, drift | 8+ built-in + custom SQL | Custom YAML rules | SQL assertions | 300+ expectations | 40+ checks |
| Managed | Library (run anywhere) | Fully managed | Serverless Spark | Fully managed | Self-managed | SaaS/self-managed |
| Target data | Any structured data | BigQuery, Iceberg | BigQuery, GCS | BigQuery | Any | Any |
| ML-specific | Yes (skew, drift, schema environments) | No | No | No | Partial | No |
| Scheduling | Via TFX/Airflow | Built-in | Built-in/Airflow | Built-in | External | Built-in |
| Alerting | Custom | Cloud Logging + email | Custom | Execution logs | Custom | Built-in |
| Cost | Free (open source) | BQ + scan costs | BQ + Spark costs | Free (BQ only) | Free (open source) | Tiered pricing |

---

## Exam Tips & Pitfalls

1. **TFDV is for ML pipelines** -- If the question mentions training/serving skew, schema inference for ML features, or TFX pipeline, the answer is TFDV.
2. **Auto Data Quality vs. CloudDQ Tasks** -- Auto DQ is the newer, recommended approach. CloudDQ Tasks are YAML-based and use serverless Spark. Know both exist but Auto DQ is preferred.
3. **Dataform assertions are post-creation** -- They do NOT prevent bad data from being written. They detect quality issues after the fact. To block downstream processing, make the assertion a dependency.
4. **BigQuery PK/FK are NOT enforced** -- This is a common exam pitfall. They are informational for the query optimizer only. Only `NOT NULL` is enforced.
5. **Dead-letter queue pattern** -- The standard pattern for handling invalid records in Dataflow/Beam pipelines. Expect exam questions about routing bad data.
6. **Schema enforcement at ingestion** -- Use Pub/Sub schemas (Avro/Protobuf) to enforce schemas at the message level before data reaches Dataflow or BigQuery.
7. **Data contracts** -- An emerging concept. Know that they combine schema, quality rules, SLAs, and ownership metadata.
8. **TFDV skew detection types** -- Schema skew (different schemas), feature skew (different feature values), distribution skew (different distributions). Know all three.
9. **TFDV uses L-infinity distance** for categorical drift and **Jensen-Shannon divergence** for numeric drift.
10. **Dataplex dimensions** -- Freshness, Volume, Completeness, Validity, Consistency, Accuracy, Uniqueness. Know these for data quality governance questions.
11. **Incremental validation** -- Both CloudDQ and Auto DQ support validating only new data partitions. Important for cost optimization questions.
12. **Data profiling feeds quality rules** -- Dataplex data profiling generates statistics that can automatically suggest quality rules. This is the recommended workflow.

---

## References

- [TensorFlow Data Validation Guide](https://www.tensorflow.org/tfx/guide/tfdv)
- [TFDV Tutorial](https://www.tensorflow.org/tfx/tutorials/data_validation/tfdv_basic)
- [TFDV Get Started](https://www.tensorflow.org/tfx/data_validation/get_started)
- [Auto Data Quality Overview](https://docs.cloud.google.com/dataplex/docs/auto-data-quality-overview)
- [Use Auto Data Quality](https://docs.cloud.google.com/dataplex/docs/use-auto-data-quality)
- [Reuse Data Quality Rules](https://docs.cloud.google.com/dataplex/docs/reuse-data-quality-rules)
- [Data Quality Tasks Overview (CloudDQ)](https://docs.cloud.google.com/dataplex/docs/data-quality-tasks-overview)
- [Check Data Quality (CloudDQ)](https://docs.cloud.google.com/dataplex/docs/check-data-quality)
- [Manage Data Quality Rules as Code](https://docs.cloud.google.com/dataplex/docs/manage-data-quality-rules-as-code)
- [Data Profiling Overview](https://docs.cloud.google.com/dataplex/docs/data-profiling-overview)
- [Dataform Assertions](https://docs.cloud.google.com/dataform/docs/assertions)
- [BigQuery Constraints](https://docs.cloud.google.com/bigquery/docs/information-schema-table-constraints)
- [CDMC Framework on GCP (Data Quality Control)](https://docs.cloud.google.com/docs/security/implement-cdmc-framework)
- [Knowledge Catalog Pricing](https://cloud.google.com/dataplex/pricing)
- [CloudDQ Open Source](https://github.com/GoogleCloudPlatform/cloud-data-quality)

---

# Data Staging on Google Cloud Platform

## Executive Summary

Data staging is the practice of organizing data through intermediate storage layers as it moves from source systems toward analytics-ready destinations. On GCP, data staging leverages **Cloud Storage (GCS)** as a data lake landing zone and **BigQuery** as both a staging and serving platform. The dominant architectural pattern is the **medallion architecture** (bronze/silver/gold), which maps directly to Dataplex Knowledge Catalog's native **raw zones** and **curated zones**. Proper data staging ensures data quality, enables reprocessing of pipelines, maintains complete data lineage, and provides a single source of truth for downstream consumers.

---

## Architecture

### Medallion Architecture (Bronze / Silver / Gold)

The medallion architecture organizes data into progressively refined quality tiers:

| Layer | Also Called | Purpose | GCP Storage | Format |
|-------|-----------|---------|-------------|--------|
| **Bronze** | Landing / Raw | Ingest raw data as-is from sources; immutable archive | GCS buckets (any format: CSV, JSON, Avro, Parquet) | Source-native |
| **Silver** | Curated / Cleaned | Cleaned, deduplicated, validated, schema-enforced | GCS (Parquet/Avro/ORC) or BigQuery staging datasets | Columnar |
| **Gold** | Refined / Serving | Business-level aggregations, star schemas, data marts | BigQuery tables, views, materialized views | Optimized for analytics |

### GCS Staging Patterns

- **Landing Zone Bucket**: Receives raw data from external systems (e.g., via `gsutil`, Transfer Service, Pub/Sub, Dataflow). Organized by date partitions: `gs://landing-zone/raw/<source>/<YYYY>/<MM>/<DD>/`
- **Processing Zone Bucket**: Intermediate transformations stored as Parquet/Avro
- **Curated Zone Bucket**: Schema-validated, Hive-partitioned data ready for BigQuery external tables

### BigQuery Staging Patterns

- **Staging Datasets**: Dedicated datasets (e.g., `project:staging_dataset`) for loading raw data before transformation into core tables
- **Temporary Tables**: Auto-deleted after 24 hours; created via `CREATE TEMP TABLE` in multi-statement queries for intermediate results
- **External Tables**: Reference GCS data without loading; useful during the staging-to-warehouse transition
- **Table Snapshots**: Point-in-time snapshots for safe staging-to-production promotion

### Dataplex Knowledge Catalog Zones

Knowledge Catalog (formerly Dataplex) provides logical constructs that formalize staging layers:

- **Lake**: Represents a data domain or business unit (e.g., sales, finance)
- **Raw Zone**: Stores data in any format from external sources. No strict type-checking. Useful for staging raw data before transformation
- **Curated Zone**: Stores structured data in columnar formats (Parquet, Avro, ORC). Enforces Hive-style partitions and schema conformance. Prohibits schema drift

### Typical Data Warehouse Staging Flow

```
Sources --> Landing Zone (GCS) --> Staging Dataset (BQ) --> Core Tables (BQ) --> Access Layer (Views)
                                        ^                        ^
                                   Transformations          Business Logic
                                   (Dataflow/Spark)        (SQL/dbt)
```

---

## Tradeoffs

| Decision | Option A | Option B | Tradeoff |
|----------|----------|----------|----------|
| **GCS vs. BigQuery staging** | GCS landing zone (flexible formats) | BigQuery staging dataset (SQL-native) | GCS is cheaper for raw storage and supports any format; BigQuery staging enables SQL transformations but costs more for storage |
| **ELT vs. ETL** | Load raw into BQ, transform in SQL (ELT) | Transform in Dataflow/Spark, load clean into BQ (ETL) | ELT simpler for SQL-skilled teams; ETL better for complex transformations or when source data is very messy |
| **Partitioned tables vs. separate tables** | One partitioned table per entity | Daily/hourly separate staging tables | Partitioned tables have higher daily operation quotas; separate tables are simpler but harder to manage at scale |
| **External tables vs. native tables** | Query GCS directly via external tables | Load into BigQuery native tables | External tables avoid data duplication but have slower query performance |
| **Immutable bronze vs. mutable** | Never modify raw data | Compact/clean raw data | Immutability enables full reprocessing; compaction reduces storage costs |

---

## Pricing & Cost Optimization

### GCS Costs
- **Standard Storage**: ~$0.020/GB/month (most regions)
- **Nearline**: ~$0.010/GB/month (30-day minimum)
- **Coldline**: ~$0.004/GB/month (90-day minimum)
- **Archive**: ~$0.0012/GB/month (365-day minimum)

### BigQuery Costs
- **Active Storage**: ~$0.020/GB/month
- **Long-term Storage** (>90 days untouched): ~$0.010/GB/month
- **Query (on-demand)**: ~$6.25/TB scanned
- **Streaming inserts**: ~$0.010/200 MB (legacy); free with Storage Write API (managed mode)

### Cost Optimization Strategies
1. **Use Object Lifecycle Management** on GCS to move raw data from Standard to Nearline/Coldline after processing
2. **Partition and cluster BigQuery tables** to minimize scan costs
3. **Use BigQuery long-term storage pricing** by keeping historical staging data untouched
4. **Prefer batch loading** (free) over streaming inserts into BigQuery
5. **Delete temporary staging tables** promptly after successful promotion to production
6. **Use GCS for long-term raw archival**, not BigQuery

---

## Limitations & Quotas

| Resource | Limit |
|----------|-------|
| BigQuery load jobs per table per day | 1,500 (standard tables) |
| BigQuery load jobs per partitioned table per day | 5,000 partition modifications |
| BigQuery batch load job size | 15 TB per job |
| Temporary table lifetime | 24 hours |
| GCS object size limit | 5 TiB per object |
| GCS bucket operations | 1 request/second for bucket creation |
| Dataplex discovery: BQ tables per GCS bucket | 1,000 |
| BigQuery dataset size | No hard limit |
| BigQuery columns per table | 10,000 |

---

## Security & Compliance

- **GCS**: IAM at bucket and object level; Uniform Bucket-Level Access (UBLA) recommended; CMEK/CSEK encryption; VPC Service Controls perimeter
- **BigQuery**: Dataset-level, table-level, column-level (policy tags), and row-level security; always encrypted at rest and in transit
- **Sensitive Data Protection (DLP)**: Use to scan staging data for PII before promotion; tokenize sensitive fields during the bronze-to-silver transformation
- **Data Residency**: Choose regional GCS buckets and BigQuery datasets to comply with data sovereignty requirements
- **Audit Logging**: Enable Cloud Audit Logs for all data access to staging buckets and datasets
- **Dataplex Security**: Lake-level IAM policies propagate automatically to all managed resources within the lake

---

## Operational Excellence & Reliability

- **Idempotent loading**: Use WRITE_TRUNCATE or partition-level overwrite to make staging loads repeatable
- **Exponential backoff**: BigQuery client libraries include built-in retry with exponential backoff for transient errors
- **Data validation gates**: Run Dataplex data quality scans between staging layers before promoting data
- **Monitoring**: Set up Cloud Monitoring alerts for failed load jobs and unexpected data volumes
- **Lineage tracking**: Enable Data Lineage API to automatically track data movement through BigQuery staging pipelines
- **Disaster recovery**: Use dual-region GCS buckets for critical landing zones; leverage BigQuery table snapshots for point-in-time recovery

---

## Best Practices

1. **Separate staging from serving**: Use distinct BigQuery datasets and GCS buckets for each layer (raw, curated, serving)
2. **Enforce schema on curated zones**: Use Dataplex curated zones to prevent schema drift in processed data
3. **Adopt medallion architecture**: Structure GCS paths and BigQuery datasets into bronze/silver/gold layers
4. **Use partitioned tables for staging**: BigQuery partition modifications have higher quotas than standard table operations
5. **Batch daily data into staging tables**: Gather a day's data in a temporary staging table, then load into the target partition in one job
6. **Implement data contracts**: Define expected schemas and quality rules at each staging boundary
7. **Automate lifecycle management**: Configure GCS lifecycle rules and BigQuery table expiration for staging data
8. **Version your raw data**: Use timestamped folders in GCS (e.g., `gs://raw/orders/2024-01-15T12:00:00/`) for full reprocessability
9. **Use Dataplex lakes and zones**: Formalize your staging architecture as logical constructs in Dataplex for governance and discoverability

---

## Alternatives & Comparison

| Feature | GCS + BigQuery Staging | Cloud Data Fusion | Dataflow | Dataproc (Spark) |
|---------|----------------------|-------------------|----------|-----------------|
| **Staging model** | Manual GCS/BQ datasets | Visual pipelines with staging | Programmatic beam pipelines | Spark DataFrames |
| **Best for** | SQL-centric ELT teams | No-code/low-code ETL | Streaming + batch at scale | Complex Spark workloads |
| **Cost** | Pay for storage + queries | Instance hours + storage | Per-vCPU/GB-hour | Cluster hours |
| **Learning curve** | Low (SQL) | Low (GUI) | High (Apache Beam) | High (Spark) |
| **Integration** | Native BigQuery | CDAP plugins | Apache Beam I/O | Hive Metastore, BigQuery connector |

### Comparison: Dataplex Raw Zone vs. Manual GCS Staging
- **Dataplex Raw Zone**: Automated discovery, metadata registration, security propagation, governance. Recommended for enterprise deployments.
- **Manual GCS Staging**: Full control, simpler setup, no Dataplex dependency. Suitable for small teams.

---

## Exam Tips & Pitfalls

1. **Know the medallion architecture terminology**: Bronze = raw/landing, Silver = curated/cleaned, Gold = refined/serving. GCP documentation uses both terminologies interchangeably.
2. **Dataplex zones map to staging layers**: Raw zones = bronze layer, Curated zones = silver/gold layers. Curated zones enforce columnar formats and schema conformance.
3. **BigQuery staging datasets are NOT the same as temporary tables**: Staging datasets persist until explicitly deleted; temporary tables auto-expire after 24 hours.
4. **Partition quotas are higher**: Partitioned tables allow 5,000 modifications/day vs. 1,500 for standard tables. Use partitioning for high-frequency staging loads.
5. **External tables vs. native tables**: External tables query GCS directly (no data movement) but have lower performance. Use for exploratory staging; load into native tables for production.
6. **ELT is the preferred pattern on GCP**: Load raw data into BigQuery first, then transform with SQL. This leverages BigQuery's processing power and simplifies architecture.
7. **Immutable raw layer is critical**: Never modify the bronze/raw layer. This enables full pipeline reprocessing and maintains data lineage.
8. **GCS batch loading into BigQuery is free**: Only query costs and storage costs apply. Streaming inserts have additional costs.
9. **Trick question: "Where should staging data land?"** -- For most GCP scenarios, the answer is GCS for raw data, BigQuery for structured staging.
10. **Dataplex discovery supports specific formats only**: Parquet, Avro, ORC, JSON (newline-delimited), CSV. No support for Iceberg or Delta Lake in Discovery.

---

## References

- [Knowledge Catalog Terminology (Lakes, Zones, Assets)](https://docs.cloud.google.com/dataplex/docs/terminology)
- [Add a Zone to a Lake](https://docs.cloud.google.com/dataplex/docs/add-zone)
- [Build a Data Mesh Quickstart](https://docs.cloud.google.com/dataplex/docs/build-a-data-mesh-quickstart)
- [Explore and Extract Data (Bronze Tier)](https://docs.cloud.google.com/dataproc/docs/guides/explore-data)
- [BigQuery: Optimize Load Jobs](https://docs.cloud.google.com/bigquery/docs/optimize-load-jobs)
- [BigQuery: Temporary Tables in Multi-Statement Queries](https://docs.cloud.google.com/bigquery/docs/multi-statement-queries)
- [BigQuery: Continuous Integration of Data](https://docs.cloud.google.com/bigquery/docs/continuous-integration-of-data-in-bigquery)
- [Datastream Best Practices for Streaming to BigQuery](https://docs.cloud.google.com/datastream/docs/best-practices-stream-data)
- [Landing Zone Design for Google Cloud](https://docs.cloud.google.com/architecture/landing-zones)
- [Analytics Hybrid and Multicloud Pattern](https://docs.cloud.google.com/architecture/hybrid-multicloud-patterns-and-practices/analytics-hybrid-multicloud-pattern)
- [Landing Zone Security Decisions](https://docs.cloud.google.com/architecture/landing-zones/decide-security)

---

# Data Cataloging on Google Cloud Platform

## Executive Summary

Data cataloging on GCP is the practice of organizing, annotating, and managing metadata for data assets across an organization. The primary service is **Dataplex Knowledge Catalog** (formerly Dataplex Universal Catalog / Dataplex Catalog), which has superseded the legacy **Data Catalog** service. Knowledge Catalog provides a unified metadata management platform with **aspect types** (successor to tag templates), **business glossaries**, **entry links**, **metadata change feeds**, and comprehensive search across all Google Cloud sources. Understanding the evolution from Data Catalog to Knowledge Catalog and the mapping between their concepts is essential for the Professional Data Engineer exam.

---

## Architecture

### Knowledge Catalog Core Concepts

| Concept | Description | Data Catalog Equivalent |
|---------|-------------|----------------------|
| **Entry** | Represents a data asset (BQ table, GCS object, Spanner table, etc.) | Entry |
| **Entry Group** | Logical grouping of entries. System groups (e.g., `@bigquery`) auto-created per project | Entry Group |
| **Entry Type** | Defines the kind of entry (e.g., table, view, dataset) | N/A (implicit) |
| **Aspect** | Metadata attached to an entry (successor to tags) | Tag |
| **Aspect Type** | Template defining aspect structure (successor to tag templates). Can be global | Tag Template |
| **Entry Link** | Relationship between entries (e.g., schema-join). Supports aspects on links | N/A |
| **Business Glossary** | Taxonomy of standardized business terms linked to data assets and columns | Business Glossary (limited) |
| **Metadata Change Feeds** | Near real-time notifications streamed to Pub/Sub | N/A |

### Supported Google Cloud Sources (Auto-cataloged)

Knowledge Catalog automatically discovers and catalogs metadata from:
- **BigQuery**: Tables, views, materialized views, models, routines, datasets
- **Cloud Storage**: Buckets, objects (via Dataplex Discovery or BigQuery automatic discovery)
- **Spanner**: Instances, databases, tables
- **AlloyDB**: Clusters, instances, databases, tables, views
- **Pub/Sub**: Topics, subscriptions
- **Vertex AI**: Feature stores, datasets, models, pipelines
- **Cloud SQL**: Instances, databases
- **Bigtable**: Instances, tables
- **Dataproc Metastore**: Databases, tables

### Custom Source Ingestion

For non-GCP sources, you can create custom entries with governed structure:
- Define custom **entry types** to represent external assets
- Use the **Dataplex API** (`CreateEntry`, `UpdateEntry`) to ingest metadata
- Import metadata at scale using **metadata jobs** (`CreateMetadataJob`)

### Search Architecture

Knowledge Catalog search operates across:
- All Google Cloud sources
- Custom entries created in Knowledge Catalog
- Aspects (except those on entry links)
- Custom entries migrated from Data Catalog

Search results are scoped to the **same organization** and **VPC Service Controls perimeter** as the project performing the search. Required roles: `Dataplex Catalog Admin`, `Editor`, or `Viewer`.

---

## Tradeoffs

| Decision | Option A | Option B | Tradeoff |
|----------|----------|----------|----------|
| **Knowledge Catalog vs. Data Catalog** | Knowledge Catalog (modern, more features) | Data Catalog (legacy, simpler) | Knowledge Catalog adds entry links, metadata change feeds, advanced search. Data Catalog is being deprecated. Migrate to Knowledge Catalog. |
| **Aspect types vs. tag templates** | Aspect types (global, reusable) | Tag templates (regional) | Tag templates are regional but can create tags cross-region. Aspect types in Knowledge Catalog are global. |
| **Centralized vs. federated cataloging** | Single catalog project | Per-domain catalog projects | Centralized simplifies search; federated supports data mesh governance. Dataplex lakes/zones support both models. |
| **Manual vs. automatic metadata enrichment** | Manual aspect attachment | Automated via metadata jobs | Automation scales better; manual provides more context and accuracy |
| **Business glossary scope** | Organization-wide glossary | Per-domain glossaries | Organization-wide ensures consistency; per-domain enables domain ownership |

---

## Pricing & Cost Optimization

### Knowledge Catalog Pricing Components

| Component | Pricing |
|-----------|---------|
| **Metadata storage** (aspects, entries) | Charged per metadata storage volume |
| **API requests** (read/write) | Included in base pricing |
| **Data profile scans** | Charged via BigQuery compute (or Knowledge Catalog Premium SKU) |
| **Data quality scans** | Charged via BigQuery compute |
| **Data lineage** | Charged per lineage events processed |
| **Discovery scans** | Included with Dataplex |

### Cost Optimization Strategies

1. **Use custom execution identity** for data scans to route charges through BigQuery (leverage existing slot commitments)
2. **Limit aspect size** to stay within the 120 KB JSON content limit and reduce storage costs
3. **Use metadata jobs** for bulk ingestion instead of individual API calls to reduce operational overhead
4. **Scope search** to specific projects/regions to minimize search API consumption
5. **Transition from Data Catalog tags** to Knowledge Catalog aspects to avoid maintaining dual systems

---

## Limitations & Quotas

### API Request Quotas

| Quota | Default |
|-------|---------|
| Read requests for entries/aspects per project per region per minute | 6,000 |
| Write requests for entries/aspects per project per region per minute | 1,500 |
| Read requests for aspect types/entry types/entry groups per project per minute | 200 |
| Write requests for aspect types/entry types/entry groups per project per minute | 20 |
| Search requests per project per minute | 1,200 |
| Search requests per organization per minute | 2,400 |
| Search requests per organization per day | 345,600 |
| Metadata export per organization per day | 10 GB |

### Resource Limits

| Limit | Value |
|-------|-------|
| Entry request size (including schema aspect) | 2 MB |
| Entry ID length | 4,000 characters |
| Aspect JSON content size (except schema/profile) | 120 KB |
| Data profile aspect size | 1 MB |
| Total entry size | 5 MB |
| Maximum aspects per entry | 10,000 |
| Maximum required aspect types per entry type | 20 |
| Maximum enum values per aspect type template | 1,024 |
| Maximum search results (keyword mode) | 500 |
| Maximum search results (semantic/AI mode) | 100 |
| Maximum data products per project per region | 50 |

---

## Security & Compliance

- **IAM Roles**: Predefined roles include `Dataplex Catalog Admin`, `Editor`, `Viewer`. Fine-grained access via custom roles.
- **VPC Service Controls**: Search results restricted to same organization and VPC-SC perimeter as the search project
- **Policy Tags & Taxonomies**: Remain unchanged between Data Catalog and Knowledge Catalog. Used for column-level security enforcement.
- **Data Classification**: Integrate with Sensitive Data Protection to auto-classify catalog entries based on content inspection
- **Audit Logging**: All catalog API calls logged in Cloud Audit Logs
- **Entry-level IAM**: Control who can view or modify specific entries and entry groups
- **Cross-organization limitations**: Knowledge Catalog search does not support cross-organization queries (separate API calls per org required)

---

## Operational Excellence & Reliability

- **Metadata Change Feeds**: Subscribe to Pub/Sub for near real-time notifications when metadata changes (Knowledge Catalog only)
- **Automated Discovery**: Enable on Dataplex lakes/zones to auto-detect new tables and register them in the catalog
- **Schema Evolution Handling**: Curated zones detect schema drift; set `userManaged: true` to prevent Discovery from overwriting manual schema edits
- **Bulk Metadata Import**: Use `CreateMetadataJob` for importing catalog content for multiple entries at scale
- **Migration Path**: Transition from Data Catalog to Knowledge Catalog using the documented migration guides. Custom entries, glossaries, and entry groups carry over automatically.
- **Monitoring**: Track API usage via Cloud Monitoring; set alerts for quota exhaustion

---

## Best Practices

1. **Migrate to Knowledge Catalog**: Data Catalog is legacy. Knowledge Catalog adds entry links, metadata change feeds, and broader source support.
2. **Build a comprehensive business glossary**: Define standardized terms, create hierarchies (categories > terms), link synonyms, and associate terms with data assets and columns.
3. **Use aspect types for metadata enrichment**: Create reusable aspect types for common metadata patterns (data owner, SLA, freshness, quality score).
4. **Enable automated discovery**: Configure Dataplex Discovery on all lakes/zones to auto-register new data assets.
5. **Establish naming conventions**: Use consistent naming for entry groups, aspect types, and glossary terms across the organization.
6. **Scope access by entry group**: Use entry group-level IAM to control who can manage metadata for different data domains.
7. **Integrate with Sensitive Data Protection**: Auto-classify catalog entries by running DLP inspection and attaching sensitivity aspects.
8. **Subscribe to metadata change feeds**: Use Pub/Sub notifications to trigger downstream workflows when metadata changes.
9. **Tag critical datasets early**: Prioritize cataloging high-value, widely-used datasets first.

---

## Alternatives & Comparison

| Feature | Knowledge Catalog (Dataplex) | Data Catalog (Legacy) | Open-source (Apache Atlas, DataHub) |
|---------|----------------------------|----------------------|-------------------------------------|
| **GCP integration** | Native, auto-discovery | Native, auto-discovery | Requires custom connectors |
| **Custom sources** | Governed entry types | Generic custom entries | Flexible entity types |
| **Metadata enrichment** | Aspects, aspect types, entry links | Tags, tag templates | Custom metadata models |
| **Business glossary** | Link to assets AND columns, search by terms | Link to columns only | Varies by tool |
| **Search** | Keyword + AI semantic search | Keyword search | Depends on implementation |
| **Lineage** | Integrated, retrieves entry details via Dataplex API | Retrieves via Data Catalog API | Separate lineage tools needed |
| **Change notifications** | Pub/Sub metadata change feeds | Not available | Varies |
| **Pricing** | Pay-per-use (GCP pricing) | Pay-per-use (GCP pricing) | Self-managed infrastructure |

---

## Exam Tips & Pitfalls

1. **Knowledge Catalog is the current answer**: If an exam question mentions "data catalog" or "metadata management" on GCP, the answer is Knowledge Catalog (Dataplex Catalog), not legacy Data Catalog.
2. **Know the concept mapping**: Tag templates --> Aspect types. Tags --> Aspects. This mapping is heavily tested.
3. **Business glossary differences**: In Knowledge Catalog, glossary terms can link to both assets AND columns. In legacy Data Catalog, terms link only to columns.
4. **Entry links are Knowledge Catalog only**: If a question mentions relationships between entries (e.g., schema joins), the answer is Knowledge Catalog entry links.
5. **Metadata change feeds = Pub/Sub**: Only available in Knowledge Catalog. Data Catalog has no equivalent.
6. **Search scope matters**: Knowledge Catalog search is scoped to the same org and VPC-SC perimeter. Cross-org search requires separate API calls.
7. **Policy tags/taxonomies are NOT migrated**: They remain in Data Catalog API and don't need migration. They work with both systems.
8. **Custom entries carry over**: Custom entries created in Data Catalog are automatically available in Knowledge Catalog.
9. **Trick question on tag templates**: "Global" aspect types in Knowledge Catalog correspond to tag templates in Data Catalog (which are regional but can create tags cross-region).
10. **Don't confuse Dataplex lakes/zones with catalog**: Lakes/zones organize data storage resources. Knowledge Catalog organizes metadata. They complement each other but serve different purposes.

---

## References

- [Knowledge Catalog (Dataplex Catalog) Overview](https://docs.cloud.google.com/dataplex/docs/catalog-overview)
- [Transition from Data Catalog to Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs/transition-to-dataplex-catalog)
- [Manage Business Glossaries](https://docs.cloud.google.com/dataplex/docs/manage-glossaries)
- [Manage Aspects and Enrich Metadata](https://docs.cloud.google.com/dataplex/docs/enrich-entries-metadata)
- [Ingest Custom Sources into Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs/ingest-custom-sources)
- [Search for Data Assets](https://docs.cloud.google.com/dataplex/docs/search-assets)
- [Knowledge Catalog Quotas and Limits](https://docs.cloud.google.com/dataplex/docs/quotas)
- [Migrate Glossaries to Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs/migrate-glossaries)
- [Data Catalog Entries and Entry Groups (Legacy)](https://docs.cloud.google.com/data-catalog/docs/entries-and-entry-groups)
- [Search Syntax for Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs/search-syntax)

---

# Data Profiling on Google Cloud Platform

## Executive Summary

Data profiling on GCP is the automated analysis of data to understand its structure, quality, distribution, and statistical characteristics. The primary service is **Dataplex Knowledge Catalog data profile scans**, which analyze BigQuery and Iceberg REST Catalog tables to generate statistical insights including null counts, unique value percentages, value distributions, and string length statistics. Profiling automatically detects sensitive information, recommends data quality rules, and publishes results to both BigQuery and Knowledge Catalog for discovery. It operates in two modes: **Standard** (comprehensive, customizable) and **Lightweight** (low-latency, seconds-fast results). Data profiling serves as the foundational step before data quality enforcement and is deeply integrated with the auto data quality feature.

---

## Architecture

### Conceptual Model

```
                    +---------------------------+
                    |   Data Profile Scan       |
                    |   (Knowledge Catalog)     |
                    +---------------------------+
                              |
                    +---------+---------+
                    |                   |
              +-----------+      +-----------+
              | BigQuery  |      | Iceberg   |
              | Table     |      | REST Table|
              +-----------+      +-----------+
                    |
           +--------+--------+
           |                  |
    +-------------+    +-------------+
    | Standard    |    | Lightweight |
    | Mode        |    | Mode        |
    +-------------+    +-------------+
           |                  |
    +------+------+    +------+------+
    | Full Table  |    | Fast scan   |
    | Incremental |    | (seconds)   |
    | Sampling    |    | No filters  |
    | Filters     |    +-------------+
    +-------------+
           |
    +------+------+
    | Results     |
    | - Per column|
    | - Export BQ |
    | - Publish   |
    |   catalog   |
    | - Analysis  |
    |   trends    |
    +-------------+
```

### Profile Scan Results by Column Type

| Column Type | Statistics Generated |
|-------------|---------------------|
| **Numeric** | % null, % unique, top 10 values, average, std deviation, min, Q1, median, Q3, max |
| **String** | % null, % unique, top 10 values, average/min/max string length |
| **Date/Time/Timestamp/Binary** | % null, % unique, top 10 values |
| **Nested/Complex (Record, Array, JSON)** | % null only |

Note: Approximate values may differ from actual by 1-2% for performance optimization.

### Profiling Modes

| Feature | Standard Mode | Lightweight Mode (Preview) |
|---------|--------------|---------------------------|
| **Latency** | Minutes | Seconds |
| **Customization** | Sampling, row/column filters, scope | No customization |
| **Scope** | Full table or incremental | Full table only |
| **Views/External tables** | Supported | Not supported |
| **Use cases** | Detailed analysis, long-term monitoring | AI agent grounding, rapid health reports, global discovery |
| **Cost** | Higher (full scan) | Lower (optimized) |

### Execution Identity Options

1. **Default Service Agent**: `service-PROJECT_NUMBER@gcp-sa-dataplex.iam.gserviceaccount.com` - Used automatically
2. **Custom Service Account (BYOSA)**: Bring your own service account for principle of least privilege
3. **End-User Credentials (EUC)**: Use the calling user's credentials for fine-grained access

Benefits of custom execution identity:
- Integration with row-level and column-level access policies
- Improved auditability in audit logs
- Billing unification under BigQuery (leverage enterprise discounts and slot commitments)

---

## Tradeoffs

| Decision | Option A | Option B | Tradeoff |
|----------|----------|----------|----------|
| **Standard vs. Lightweight mode** | Standard (comprehensive) | Lightweight (fast) | Standard provides full customization and filter support; Lightweight returns in seconds but cannot be customized |
| **Full table vs. Incremental scan** | Full table scan | Incremental (date/timestamp column) | Full table gives complete picture; Incremental is faster and cheaper for append-only tables |
| **Sampling size** | 100% scan | Sampled (e.g., 10-50%) | Full scan is most accurate; Sampling reduces cost and time with slight accuracy tradeoff |
| **Default vs. custom execution identity** | Default service agent | Custom SA / EUC | Default is simpler; Custom enables fine-grained access control and billing unification |
| **On-demand vs. scheduled** | On-demand scans | Scheduled recurring scans | On-demand for ad hoc analysis; Scheduled for continuous monitoring and trend analysis |
| **Dataplex profiling vs. Sensitive Data Protection** | Dataplex data profiling | SDP data profiles | Dataplex is for statistical profiling; SDP is for sensitive data detection and classification |

---

## Pricing & Cost Optimization

### Cost Components

1. **BigQuery charges**: BigQuery charges for the scan job running in the scan project (slot consumption for on-demand or reserved pricing)
2. **Knowledge Catalog Premium SKU**: Applicable when using default service agent (bypassed with custom execution identity)
3. **Export storage**: If exporting results to a BigQuery table, storage costs apply

### Optimization Strategies

1. **Use custom execution identity**: Route charges through BigQuery to leverage existing enterprise discounts and slot commitments
2. **Use sampling**: Reduce scan costs by sampling 10-50% of large tables (sufficient for most profiling use cases)
3. **Use incremental scans**: Only scan new data partitions instead of the full table
4. **Use column filters**: Exclude columns that don't need profiling to reduce compute
5. **Use Lightweight mode** for quick health checks and pre-screening before running full Standard scans
6. **Schedule off-peak**: Run scheduled scans during off-peak hours when slot utilization is lower
7. **Export to BigQuery**: Build custom dashboards with Looker Studio on exported results instead of re-running scans

---

## Limitations & Quotas

| Limitation | Detail |
|------------|--------|
| **Supported data sources** | BigQuery tables and Iceberg REST Catalog tables only |
| **Lightweight mode limitations** | No customization (scope, filters, sampling). No views or external tables. |
| **Nested/complex columns** | Only % null is computed for Record, Array, JSON, or repeated-mode columns |
| **Approximate values** | May differ from actual by 1-2% |
| **Top N values** | Maximum 10 most common values per column |
| **One table per scan** | Each data profile scan is associated with exactly one table |
| **Service account permissions** | Requires `bigquery.jobUser` on project and `bigquery.dataViewer` on each table |
| **Partition filter requirement** | If table has `Require partition filter = true`, must use partition column as row filter |
| **Data profile aspect size limit** | 1 MB maximum |

---

## Security & Compliance

- **Sensitive data detection**: Data profiling automatically detects sensitive information in scanned data
- **Access control integration**: Custom execution identity enables integration with row-level and column-level access policies
- **Audit trail**: Custom service accounts and EUC provide clearer tracking in audit logs
- **IAM requirements**: Service account needs `bigquery.jobUser` (project level) and `bigquery.dataViewer` (table level)
- **VPC Service Controls**: Profiling respects VPC-SC perimeters
- **Data residency**: Scans run in Google tenant projects in the same region as the data
- **Result publishing**: Profile results can be published to Knowledge Catalog for governed discovery, with access controlled via catalog IAM

---

## Operational Excellence & Reliability

### Reporting and Monitoring

1. **Published results**: View latest profile results on the source table's Data Profile tab in both BigQuery and Knowledge Catalog
2. **Historical reports**: View detailed per-job reports including column-level profile information and scan configuration
3. **Analysis tab**: Trend analysis for column statistics over multiple profile jobs (e.g., track how average values change over time)
4. **Custom dashboards**: Export results to BigQuery tables and build dashboards in Looker Studio

### Integration with Data Quality

- Profile scans **recommend data quality check rules** based on discovered patterns
- Use `generateDataQualityRules` API on a profile scan to get rule recommendations
- Feed recommendations into auto data quality scans for continuous monitoring

### Automation

- **Terraform support**: Use `google_dataplex_datascan` resource for Infrastructure as Code
- **Scheduled scans**: Configure recurring scans at defined frequencies
- **API-driven**: Full REST API and gcloud CLI support for automation

---

## Best Practices

1. **Profile before defining quality rules**: Run a profile scan first, then use auto-generated rule recommendations to bootstrap data quality scans
2. **Use incremental scans for large tables**: Set a date/timestamp column as the increment to only scan new data
3. **Sample appropriately**: For tables over 1 TB, use 10-20% sampling for regular monitoring and 100% for initial baselines
4. **Publish results to catalog**: Enable publishing so profile results appear in Knowledge Catalog for discovery
5. **Export results for trend analysis**: Export to BigQuery and build dashboards to track profile metrics over time
6. **Use custom execution identity for production**: Provides better access control, auditability, and cost management
7. **Schedule regular scans**: Set up weekly or daily scans for critical tables to detect data drift early
8. **Filter sensitive columns**: Use column filters to exclude already-masked columns from profiling
9. **Combine with Sensitive Data Protection**: Use Dataplex profiling for statistical analysis and SDP for PII/sensitive data detection

---

## Alternatives & Comparison

| Feature | Dataplex Data Profiling | Sensitive Data Protection (DLP) Profiles | dbt Data Tests | Great Expectations |
|---------|------------------------|----------------------------------------|----------------|-------------------|
| **Purpose** | Statistical profiling | Sensitive data detection & classification | Data validation rules | Data profiling + validation |
| **Managed** | Fully managed | Fully managed | Requires dbt runtime | Self-hosted or Cloud |
| **Scope** | BigQuery + Iceberg tables | BigQuery, GCS, Datastore | Any dbt-supported source | Many data sources |
| **Sensitivity detection** | Basic (via integration) | Advanced (150+ infoTypes) | No | No |
| **Rule recommendations** | Yes (auto-generated) | No | Manual | Manual |
| **Cost model** | BigQuery compute | Per GB inspected | dbt Cloud pricing | Open source / Cloud |
| **GCP integration** | Native (Knowledge Catalog) | Native (GCP) | Via BigQuery adapter | Via connectors |

### Dataplex Profiling vs. Sensitive Data Protection

- **Use Dataplex profiling** when you need: statistical column analysis, data distribution understanding, quality rule recommendations, trend monitoring
- **Use Sensitive Data Protection** when you need: PII detection, sensitive data classification, de-identification, regulatory compliance scanning

Both can be used together: SDP for classification, Dataplex for statistical profiling.

---

## Exam Tips & Pitfalls

1. **Dataplex profiling is for statistics, not PII detection**: If the question asks about finding SSNs, credit cards, or PII, the answer is Sensitive Data Protection, not Dataplex profiling.
2. **Profile scans generate quality rule recommendations**: This is a key integration point -- profile first, then apply recommended quality rules.
3. **Lightweight mode is for speed, not depth**: If the question mentions "seconds" or "real-time profiling," think Lightweight mode. If it mentions "custom filters" or "sampling," think Standard mode.
4. **Custom execution identity bypasses Knowledge Catalog Premium SKU**: Routes charges directly through BigQuery. Important for cost optimization questions.
5. **One scan per table**: You cannot profile multiple tables in a single scan. Each scan targets exactly one BigQuery or Iceberg table.
6. **Incremental scans need a date/timestamp column**: Typically the partition column. If the question mentions "only scan new data," think incremental scan.
7. **Nested columns only get null stats**: Record, Array, JSON columns only report % null. No distribution statistics.
8. **Service account setup is required**: The Dataplex service agent needs `bigquery.jobUser` on the project and `bigquery.dataViewer` on the table. This is a common setup question.
9. **Results publish to both BigQuery AND Knowledge Catalog**: Profile results appear on the table's Data Profile tab in both services.
10. **Trend analysis is built-in**: The Analysis tab shows how column statistics trend over multiple scan jobs -- useful for detecting data drift.

---

## References

- [Data Profiling Overview](https://docs.cloud.google.com/dataplex/docs/data-profiling-overview)
- [Use Data Profiling](https://docs.cloud.google.com/dataplex/docs/use-data-profiling)
- [Auto Data Quality Overview](https://docs.cloud.google.com/dataplex/docs/auto-data-quality-overview)
- [Use Auto Data Quality](https://docs.cloud.google.com/dataplex/docs/use-auto-data-quality)
- [Knowledge Catalog Pricing](https://cloud.google.com/dataplex/pricing)
- [Data Profiling Tutorial (Codelab)](https://docs.cloud.google.com/walkthroughs/dataplex/data_profiling)
- [Dataplex Data Scan API Reference](https://docs.cloud.google.com/dataplex/docs/reference/rest/v1/projects.locations.dataScans)
- [Sensitive Data Protection Data Profiles](https://docs.cloud.google.com/sensitive-data-protection/docs/data-profiles)
- [Terraform Dataplex Data Scan Resource](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/dataplex_datascan)

---

# Data Discovery on Google Cloud Platform

## Executive Summary

Data discovery on GCP is the automated process of scanning connected data sources to identify data assets, extract technical metadata (schemas, descriptions, locations), and register them in a searchable catalog. The primary service is **Dataplex Knowledge Catalog Discovery**, which scans Cloud Storage buckets, BigQuery datasets, and other GCP data sources to detect tables, filesets, schemas, and partitions automatically. Discovery publishes metadata to BigQuery (as external tables), Dataproc Metastore (as Hive tables), and Knowledge Catalog (as searchable entries). GCP also supports **BigQuery automatic discovery** (standalone discovery) for Cloud Storage data not attached to a Dataplex lake. The discovery process is the foundation for data cataloging, profiling, and governance, making data automatically available for search, analysis, and governance workflows.

---

## Architecture

### Dataplex Knowledge Catalog Discovery

For each asset with Discovery enabled, Knowledge Catalog performs:

1. **Scans data** associated with the asset
2. **Groups structured/semi-structured files** into tables based on format and schema compatibility
3. **Collects technical metadata**: table name, schema, partition definitions
4. **Detects unstructured data**: Automatically registers groups of files sharing media type as filesets (e.g., GIFs in one fileset, JPEGs in another)
5. **Publishes metadata** to:
   - **BigQuery**: As external tables in a zone-specific dataset
   - **Dataproc Metastore**: As Hive-style tables
   - **Knowledge Catalog**: As searchable entries

### Discovery Flow

```
Cloud Storage Bucket
  |
  v
Dataplex Discovery Scan
  |
  +--> Detect file format (Parquet, Avro, ORC, JSON, CSV)
  +--> Group files into tables/filesets
  +--> Extract schema and partition definitions
  |
  v
Publish Metadata
  +--> BigQuery (external tables in zone dataset)
  +--> Dataproc Metastore (Hive tables)
  +--> Knowledge Catalog (searchable entries)
```

### Supported Data Formats

| Format | Compression | Notes |
|--------|-------------|-------|
| **Parquet** | gzip, lz4, Snappy, lzo (internal) | Most common for analytics |
| **Avro** | Snappy (internal) | Good for schema evolution |
| **ORC** | Snappy, lzo (internal) | Hive-optimized |
| **JSON** | gzip, bzip2 (external) | Newline-delimited format only |
| **CSV** | gzip, bzip2 (external) | No comment rows supported |

**Not supported**: Iceberg and Delta Lake table formats.

### BigQuery Automatic Discovery (Standalone)

For Cloud Storage data not attached to a Dataplex lake:
- Extracts and catalogs Cloud Storage data directly
- Recommended for cataloging Cloud Storage buckets independently
- Publishes results to Knowledge Catalog as entries

### AlloyDB / Spanner / Other Source Discovery

Knowledge Catalog supports near real-time metadata discovery for:
- **AlloyDB**: Cluster, instance, database, schema, table, and view metadata. Enabled by default on new clusters (after Feb 2026). Supports keyword and natural language (AI-powered) search.
- **Spanner**: Instances, databases, tables. GA since December 2023.
- **Vertex AI**: Feature groups, features. Preview since March 2024.

### Search Capabilities

| Search Type | Description | Example |
|-------------|-------------|---------|
| **Keyword search** | Specific keywords, filters, defined syntax | `system=AlloyDB AND type=Database` |
| **Natural language search** (Preview) | AI-powered semantic queries | "List all AlloyDB tables related to sales" |
| **Knowledge Catalog filters** | Lake, zone, entry type, aspect type | Filter by zone name, data source |

---

## Tradeoffs

| Decision | Option A | Option B | Tradeoff |
|----------|----------|----------|----------|
| **Dataplex Discovery vs. BigQuery automatic discovery** | Dataplex Discovery (lake-attached) | BigQuery automatic discovery (standalone) | Dataplex Discovery publishes to BQ + Metastore + Catalog; Standalone is simpler for Cloud Storage-only use cases |
| **Auto-discovery vs. manual registration** | Let Discovery scan and register | Manually create tables via API | Auto-discovery scales better; Manual gives full control over table names, schemas, and partition definitions |
| **Discovery on vs. off** | Enable Discovery on assets | Disable Discovery, register manually | Auto-discovery reduces toil but may create overly granular tables if data formats are mixed |
| **Zone-level vs. asset-level configuration** | Configure Discovery at zone level | Configure at individual asset level | Zone-level is simpler to manage; Asset-level allows per-bucket include/exclude patterns |
| **Schema override vs. auto-detection** | Let Discovery infer schema | Override schema via metadata API | Auto-detection handles most cases; Override needed when inference is incorrect (set `userManaged: true`) |

---

## Pricing & Cost Optimization

### Cost Components

| Component | Pricing |
|-----------|---------|
| **Dataplex Discovery scans** | Included with Dataplex (no additional charge for discovery itself) |
| **External tables in BigQuery** | Query costs when reading data (on-demand or reserved) |
| **Cloud Storage operations** | READ operations for scanning objects |
| **Dataproc Metastore** | Instance costs for metastore service |
| **Knowledge Catalog metadata storage** | Charged per metadata volume |

### Optimization Strategies

1. **Use exclude patterns**: Exclude directories/files that don't need discovery (e.g., temp files, logs)
2. **Limit discovery to production buckets**: Don't enable discovery on development/test buckets
3. **Use BigQuery automatic discovery** for simple Cloud Storage cataloging instead of full Dataplex lakes
4. **Consolidate file formats**: Avoid mixing formats within the same directory to prevent excessive table splitting
5. **Control metastore costs**: Only enable Dataproc Metastore if you need Hive-compatible table access

---

## Limitations & Quotas

| Limitation | Detail |
|------------|--------|
| **BigQuery tables per GCS bucket** | Maximum 1,000 per bucket |
| **Table format support** | Iceberg and Delta Lake NOT supported by Discovery |
| **CSV limitations** | Comment rows not supported |
| **JSON format** | Only newline-delimited JSON (NDJSON) supported |
| **Discovery scope** | Applies per-asset (each GCS bucket or BQ dataset attached as an asset) |
| **Schema incompatibilities** | Mixed schemas in same directory cause table splitting (more granular than expected) |
| **Format mixing** | Mixed file formats in same directory cause table splitting |
| **Ingestion to Data Catalog** | Deprecated -- entity ingestion into Data Catalog stops September 30, 2025 |
| **Files excluded by default** | `_SUCCESS`, `_started`, `_committed`, `_metadata`, files starting with `README`, directories starting with `.` |

### Auto-excluded Files and Directories
- `_SUCCESS`, `_started`, `_committed`
- `_metadata`, `_METADATA`, `_Metadata`
- `_common_metadata`, `_COMMON_METADATA`
- Files starting with `README` or `readme`
- Directories starting with `base_`, `delta_`, `delete_delta_`, `bucket_` (followed by number)
- Directories starting with `.`

---

## Security & Compliance

- **IAM for Discovery**: Requires `Dataplex Administrator` role (`roles/dataplex.admin`) or equivalent permissions to configure discovery
- **Lake-level security propagation**: Security policies set at the lake level automatically propagate to all managed resources including discovered tables
- **VPC Service Controls**: Discovery operates within VPC-SC perimeters
- **Data access**: Discovery scans data to extract metadata but does not move or copy data content
- **External table security**: Discovered external tables inherit BigQuery dataset-level permissions; upgrade to BigLake tables for column-level and row-level security
- **Metadata access control**: Discovered entries in Knowledge Catalog follow entry group IAM policies

---

## Operational Excellence & Reliability

### Handling Discovery Issues

1. **Incorrect schema inference**: Override via metadata API with `userManaged: true` to prevent overwrite in subsequent scans
2. **Too-granular table grouping**: Fix format or schema differences in expected table root path, or use exclude patterns
3. **Custom table names**: Set via metadata API
4. **Manual table registration**: Create tables via metadata API while keeping Discovery enabled for schema/partition updates

### Discovery Configuration

- **Include/exclude patterns**: Specify at zone or asset level to control which files are scanned
- **Zone-level defaults**: Configure default discovery settings that apply to all assets in a zone
- **Asset-level overrides**: Override zone defaults for specific assets

### Monitoring

- **Discovery status**: Check Discovery scan status via Dataplex console or API
- **Metadata freshness**: Monitor when metadata was last updated
- **Search verification**: Use Knowledge Catalog Search to verify discovered assets appear correctly

---

## Best Practices

1. **Enable Discovery on production data zones**: Automatically register all production data assets for searchability
2. **Use consistent file formats within directories**: Avoid mixing Avro, Parquet, and CSV in the same directory to prevent table splitting
3. **Use Hive-style partitioning**: Structure directories as `key=value` for optimal partition discovery
4. **Set exclude patterns for temp files**: Exclude staging files, work-in-progress, and temporary outputs from discovery
5. **Upgrade external tables to BigLake**: After discovery creates external tables, upgrade to BigLake for fine-grained access control
6. **Use BigQuery automatic discovery for standalone GCS**: When you don't need full Dataplex lake management, use standalone discovery
7. **Enrich discovered metadata with aspects**: After discovery registers entries, attach business metadata via aspect types
8. **Monitor schema drift**: Use curated zones to detect when new data doesn't conform to expected schemas
9. **Combine Discovery with business glossary**: Link discovered technical assets to business terms for semantic searchability
10. **Override incorrect schemas immediately**: When Discovery infers wrong schemas, set `userManaged: true` to prevent re-inference

---

## Alternatives & Comparison

| Feature | Dataplex Discovery | BigQuery Automatic Discovery | Manual Registration | Apache Hive Metastore |
|---------|-------------------|----------------------------|--------------------|-----------------------|
| **Scope** | GCS + BQ in Dataplex lakes | GCS (standalone) | Any source | Hive-compatible data |
| **Automation** | Fully automated | Fully automated | Manual API calls | DDL statements |
| **Schema inference** | Automatic | Automatic | User-provided | User-provided |
| **Output** | BQ + Metastore + Catalog | Knowledge Catalog entries | Depends on target | Metastore only |
| **File format support** | Parquet, Avro, ORC, JSON, CSV | Similar | Any | Parquet, Avro, ORC, CSV |
| **Governance** | Integrated with Dataplex | Basic | Depends | Separate |
| **Best for** | Enterprise data lakes | Simple GCS cataloging | Custom sources | Spark/Hive workloads |

### AlloyDB / Spanner Discovery vs. Custom Cataloging
- **Built-in discovery**: Near real-time, no custom code, automatic schema sync. Available for AlloyDB, Spanner, Vertex AI.
- **Custom cataloging**: Required for non-GCP sources. Use Knowledge Catalog API to create custom entries with governed entry types.

---

## Exam Tips & Pitfalls

1. **Discovery is about metadata extraction, not data movement**: Discovery scans data to extract metadata (schema, partitions) but does NOT move or copy the data itself.
2. **Two types of discovery**: Dataplex Discovery (lake-attached, publishes to BQ + Metastore + Catalog) vs. BigQuery automatic discovery (standalone, GCS only, publishes to Catalog).
3. **Iceberg/Delta Lake NOT supported**: If a question mentions Iceberg or Delta Lake format discovery, the answer is NOT Dataplex Discovery. Consider Iceberg-specific tools.
4. **1,000 table limit per bucket**: Knowledge Catalog Discovery supports up to 1,000 BigQuery tables per Cloud Storage bucket.
5. **Discovery creates external tables, NOT native tables**: Discovered GCS data appears as external tables in BigQuery. For better performance, load into native tables or upgrade to BigLake.
6. **`userManaged: true` prevents schema overwrite**: If you manually correct a schema, set this flag to prevent the next Discovery scan from overwriting your corrections.
7. **Data Catalog ingestion is deprecated**: Entity ingestion into Data Catalog from Discovery stops September 2025. External tables in BigQuery continue to work via Knowledge Catalog.
8. **Natural language search is Preview**: AI-powered semantic search is available but in Preview. Keyword search with filters is GA.
9. **Zone configuration vs. asset configuration**: Discovery can be configured at both levels. Asset-level overrides zone-level settings.
10. **Format mixing causes table splitting**: If a question describes tables being split into too many small tables, the answer is likely mixed file formats or schema incompatibilities in the same directory.

---

## References

- [Discover Data (Knowledge Catalog Discovery)](https://docs.cloud.google.com/dataplex/docs/discover-data)
- [Knowledge Catalog Metadata Management](https://docs.cloud.google.com/dataplex/docs/metadata)
- [Discover and Catalog Cloud Storage Data (BigQuery Automatic Discovery)](https://docs.cloud.google.com/bigquery/docs/automatic-discovery)
- [AlloyDB Knowledge Catalog Integration](https://docs.cloud.google.com/alloydb/docs/knowledge-catalog-integration)
- [Search Syntax for Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs/search-syntax)
- [Knowledge Catalog Terminology (Lakes, Zones, Assets)](https://docs.cloud.google.com/dataplex/docs/terminology)
- [Manage Aspects and Enrich Metadata](https://docs.cloud.google.com/dataplex/docs/enrich-entries-metadata)
- [Knowledge Catalog Deprecations](https://docs.cloud.google.com/dataplex/docs/deprecations)
- [BigLake Introduction](https://docs.cloud.google.com/bigquery/docs/biglake-intro)
- [Knowledge Catalog Best Practices](https://docs.cloud.google.com/dataplex/docs/best-practices)

---

# Data Governance on Google Cloud Platform

## Executive Summary

Data governance on GCP encompasses the policies, processes, and technologies that ensure data is managed securely, meets quality standards, and complies with regulations throughout its lifecycle. GCP provides a comprehensive governance stack centered on **Dataplex Knowledge Catalog** for metadata governance, **BigQuery** for access control enforcement (column-level security via policy tags, row-level security via access policies, and dynamic data masking), **Sensitive Data Protection (DLP)** for classification, **Data Lineage API** for tracking data movement, and **IAM** for identity-based access control. Together, these services enable organizations to implement data stewardship, enforce least-privilege access, track lineage end-to-end, classify sensitive data, and maintain compliance. Understanding the interplay between these services -- particularly column-level security, row-level security, and data masking -- is critical for the Professional Data Engineer exam.

---

## Architecture

### GCP Data Governance Stack

```
+-----------------------------------------------------------------------+
|                        Data Governance Layer                           |
|                                                                       |
|  +-------------------+  +-------------------+  +-------------------+  |
|  | Knowledge Catalog |  | Sensitive Data    |  | Data Lineage API  |  |
|  | (Metadata Gov)    |  | Protection (DLP)  |  | (Lineage Tracking)|  |
|  +-------------------+  +-------------------+  +-------------------+  |
|                                                                       |
|  +-------------------+  +-------------------+  +-------------------+  |
|  | Policy Tags &     |  | Row-Level         |  | Dynamic Data      |  |
|  | Column-Level      |  | Security          |  | Masking           |  |
|  | Security          |  | (Access Policies) |  | (Masking Rules)   |  |
|  +-------------------+  +-------------------+  +-------------------+  |
|                                                                       |
|  +-------------------+  +-------------------+  +-------------------+  |
|  | IAM               |  | VPC Service       |  | Cloud Audit       |  |
|  | (Identity-Based)  |  | Controls          |  | Logs              |  |
|  +-------------------+  +-------------------+  +-------------------+  |
+-----------------------------------------------------------------------+
```

### Column-Level Security (Policy Tags)

Column-level security restricts access to specific columns using **policy tags** organized in **taxonomies**:

1. **Create a taxonomy** (e.g., "Business Criticality") with policy tags (e.g., "High", "Medium")
2. **Assign policy tags to columns** via schema annotations
3. **Enforce access control** on the taxonomy
4. **Grant `Fine-Grained Reader` role** on specific policy tags to authorized users

Key points:
- Only ONE policy tag per column
- Enforced at query time in addition to dataset-level ACLs
- Users need BOTH dataset permission AND policy tag permission
- Policy tags work with both Data Catalog API and Knowledge Catalog

### Row-Level Security (Row Access Policies)

Row-level security filters table rows based on user identity:

```sql
CREATE ROW ACCESS POLICY region_filter
ON project.dataset.table
GRANT TO ("user:analyst@example.com", "group:us-team@example.com")
FILTER USING (region = "US");
```

Key characteristics:
- One table can have **multiple** row access policies
- Works like a WHERE clause: matches data VISIBLE to grantees
- Users NOT in any grantee list see NO rows
- Supports **subquery-based policies** referencing lookup tables
- Coexists with column-level security and dataset/table/project-level access

### Dynamic Data Masking

Data masking obscures sensitive column data while allowing access to surrounding data:

**Two approaches**:
1. **Policy tag-based masking**: Create taxonomy > policy tags > data policies with masking rules > assign to columns
2. **Direct column masking** (Preview): Apply data policy directly to a column without taxonomies

**Masking options**:
- `NULL`: Replace with null
- `DEFAULT_VALUE`: Replace with type-specific default
- `SHA256`: Hash the value
- `ALWAYS_NULL`: Always return null
- `DATE_YEAR_MASK`: Mask date to year only
- `Custom masking routine`: User-defined function (UDF)

**Role interaction**:
- `Fine-Grained Reader` --> sees unmasked (original) data
- `Masked Reader` --> sees masked data
- Neither role --> access denied

### Data Lineage

Data Lineage tracks where data comes from, how it's transformed, and where it moves:

**Automatic lineage sources**:
| Service | Lineage Coverage |
|---------|-----------------|
| **BigQuery** | Copy jobs, load jobs, DDL (CREATE TABLE AS SELECT, CREATE VIEW, etc.), DML (INSERT, MERGE, UPDATE, DELETE) |
| **Cloud Composer** | Environment-level lineage integration |
| **Cloud Data Fusion** | Pipeline lineage |
| **Dataflow** | Job lineage events |
| **Dataproc** | Spark and Hive lineage |
| **Looker** (Preview) | BigQuery source lineage |
| **Vertex AI** | Artifacts, parameters, models, datasets, pipeline components |

**Custom lineage**: Use the Data Lineage API for unsupported sources, or import OpenLineage events.

**Lineage levels**: Table-level and column-level lineage supported.

### Sensitive Data Protection (DLP)

Sensitive Data Protection classifies and protects sensitive data:

- **Inspection**: Scan BigQuery, GCS, Datastore for 150+ built-in infoTypes (SSN, credit cards, emails, etc.)
- **De-identification**: Tokenize, mask, or encrypt sensitive values
- **Custom infoTypes**: Regular expressions, dictionaries, metadata labels
- **Inspection templates**: Reusable scan configurations
- **Data profiles**: Automated profiling of BigQuery tables at org/folder/project level with sensitivity and risk scoring

---

## Tradeoffs

| Decision | Option A | Option B | Tradeoff |
|----------|----------|----------|----------|
| **Column-level security vs. authorized views** | Policy tags on columns | Authorized views filtering columns | Policy tags are more granular and reusable; Views are flexible but harder to manage at scale |
| **Row-level security vs. separate tables** | Row access policies | Store each audience's data in separate tables | RLS is more flexible and centralized; Separate tables provide strongest isolation but duplicate data |
| **Row-level security vs. authorized views** | Row access policies | Authorized views with WHERE clauses | RLS is enforced at the engine level; Views can be vulnerable to crafted queries and side-channel attacks |
| **Data masking vs. column-level security** | Masking (show obscured data) | Full column access denial | Masking lets users see structure/patterns; Full denial is more secure but reduces usability |
| **Automatic lineage vs. manual lineage** | Enable Data Lineage API (auto) | Use Data Lineage API manually | Auto covers integrated services; Manual needed for custom sources but requires code |
| **DLP inspection vs. Dataplex profiling** | Sensitive Data Protection | Dataplex data profiling | DLP for PII/sensitivity detection; Dataplex for statistical profiling. Use both together. |
| **Policy tag-based masking vs. direct column masking** | Taxonomy + policy tags + data policies | Data policy directly on column | Policy tag-based is GA and supports column-level security simultaneously; Direct is simpler but Preview |

---

## Pricing & Cost Optimization

### Cost Components

| Service | Pricing Model |
|---------|--------------|
| **Column-level security** | No additional cost (BigQuery feature) |
| **Row-level security** | No additional cost (BigQuery feature) |
| **Data masking** | No additional cost (BigQuery feature) |
| **Data lineage** | Per lineage events processed (Knowledge Catalog pricing) |
| **Sensitive Data Protection** | Per GB inspected (~$1-3/GB depending on method) |
| **Knowledge Catalog metadata** | Per metadata storage volume |
| **Policy tags/taxonomies** | No additional cost (Data Catalog feature) |

### Optimization Strategies

1. **Control lineage ingestion**: Disable lineage for development projects or high-volume workloads that don't need tracking
2. **Use SDP sampling**: For large tables, sample data for inspection instead of scanning 100%
3. **Reuse inspection templates**: Create templates once, reuse across jobs to avoid redundant configuration
4. **Limit lineage scope**: Enable Data Lineage API only on production projects to avoid unnecessary billing
5. **Use custom execution identity**: Route profiling/quality scan costs through BigQuery for unified billing
6. **Organize policy tags hierarchically**: Use taxonomy hierarchy to manage many columns with few tags

---

## Limitations & Quotas

### Column-Level Security
- Only ONE policy tag per column
- May not be available with certain BigQuery edition reservations
- Policy tags are regional resources

### Row-Level Security
- Not compatible with Legacy SQL (must use GoogleSQL)
- Cannot apply to JSON columns
- Wildcard table queries not supported
- Cannot reference tables that themselves have row-level security
- 100 MB limit on subquery results per policy
- Not compatible with table sampling or table previewing
- Subquery row access policies not compatible with BigQuery Storage Read API
- Cannot apply to temporary tables

### Data Masking
- Up to 9 data policies per policy tag (1 reserved for column-level security)
- Custom masking UDF must be pre-created
- Data masking only compatible with non-subquery row access policies

### Data Lineage
- BigQuery lineage appears within 24 hours after job completion
- Lineage not recorded for BigQuery Data Transfer Service recurring load jobs
- Enabled per-project (not per-service) -- enabling triggers lineage for ALL integrated services
- Column-level lineage in Preview for some sources

### Data Lineage API Quotas

| Quota | Default |
|-------|---------|
| Read requests per project per user per region per minute | 1,000 |
| Write requests per project per user per region per minute | 6,000 |
| OpenLineage requests per project per user per region per minute | 3,000 |

---

## Security & Compliance

### Defense-in-Depth Access Control

```
Project-level IAM (coarse)
  |
  v
Dataset-level ACLs
  |
  v
Table-level IAM
  |
  v
Column-level security (policy tags)
  |
  v
Row-level security (access policies)
  |
  v
Data masking (masked values)
```

Each layer is **additive**: a user needs permissions at ALL applicable levels.

### Compliance Capabilities

- **Data classification**: Use SDP to auto-classify data with sensitivity and risk scores
- **Data residency**: BigQuery datasets and GCS buckets are regional; choose locations for compliance
- **Encryption**: BigQuery encrypts all data at rest and in transit; CMEK supported
- **Audit logging**: Cloud Audit Logs record all data access and admin activities
- **VPC Service Controls**: Create security perimeters around data services
- **Data stewardship**: Use Knowledge Catalog business glossaries and aspects to document data ownership and responsibilities

### Key IAM Roles for Governance

| Role | Purpose |
|------|---------|
| `datacatalog.categoryAdmin` (Data Catalog Policy Tag Admin) | Create/manage taxonomies and policy tags, set IAM on tags |
| `datacatalog.categoryFineGrainedReader` (Fine-Grained Reader) | Access data in columns with policy tags |
| `bigquery.maskedReader` (Masked Reader) | Access masked data in columns |
| `bigquery.admin` / `bigquery.dataOwner` | Create data policies, manage access |
| `bigquerydatapolicy.admin` (Data Policy Admin) | Create/manage masking data policies |
| `datalineage.viewer` (Data Lineage Viewer) | View lineage graphs |
| `dataplex.catalogViewer` (Catalog Viewer) | View catalog entries and lineage details |

---

## Operational Excellence & Reliability

### Lineage Operations

- **Enable per-project**: `gcloud services enable datalineage.googleapis.com`
- **Control lineage ingestion**: Configure at organization, folder, or project level. First explicit configuration in the hierarchy takes effect.
- **OpenLineage integration**: Import lineage events from external tools via OpenLineage standard
- **SQL display**: Custom lineage processes can include a `sql` key in attributes for code visualization in lineage graphs

### Governance Monitoring

- **Audit logs**: Monitor data access patterns for compliance
- **Data quality scans**: Integrate with Dataplex auto data quality for continuous validation
- **Policy propagation**: Dataplex propagates lake-level security policies to all managed resources and monitors for external changes
- **Alert on policy changes**: Use Cloud Monitoring to alert on IAM policy modifications

### BigLake Integration

Upgrade Cloud Storage assets from external tables to **BigLake tables** to enable:
- Row-level security
- Column-level security
- Column data masking
- Fine-grained access control on data lake files

---

## Best Practices

1. **Implement defense-in-depth**: Layer project > dataset > table > column > row access controls for comprehensive security
2. **Use policy tags for sensitive columns**: Create a classification taxonomy (e.g., PII-High, PII-Medium, Public) and apply consistently
3. **Combine column security with masking**: Use Fine-Grained Reader for full access users and Masked Reader for users who need structure but not raw values
4. **Enable data lineage on production projects**: Auto-track data movement for compliance and troubleshooting
5. **Use row-level security for multi-tenant tables**: Instead of separate tables per tenant, use row access policies with subquery-based lookup tables
6. **Classify data with SDP before applying controls**: Run SDP inspection to identify sensitive columns, then apply policy tags based on findings
7. **Assign Masked Reader at data policy level**: Not at project level, to prevent over-permissioning
8. **Use TRUE filter for service accounts**: Grant service accounts the TRUE filter for operations requiring full table access (e.g., table copying, ETL)
9. **Document governance with Knowledge Catalog**: Use business glossaries, aspects, and entry links to document data ownership, classification, and usage policies
10. **Manage quality rules as code**: Use Dataplex auto data quality with YAML-based rule configuration and version control

---

## Alternatives & Comparison

| Feature | BigQuery Native (Policy Tags + RLS) | Authorized Views | Separate Tables | BigLake + Dataplex |
|---------|-------------------------------------|-----------------|-----------------|-------------------|
| **Column security** | Policy tags | Column selection in view | Different tables per audience | Policy tags on BigLake tables |
| **Row security** | Row access policies | WHERE clause in view | Separate tables | Row access policies |
| **Data masking** | Dynamic masking rules | Masking in view SQL | N/A | Dynamic masking |
| **Flexibility** | High | High | Low | Highest |
| **Security** | Strong | Moderate (side-channel risks) | Strongest (full isolation) | Strong |
| **Management overhead** | Low | Medium (many views) | High (data duplication) | Low |
| **Best for** | Most use cases | Ad-hoc sharing | External partners | Data lake governance |

### Sensitive Data Protection vs. Dataplex Profiling

| Capability | Sensitive Data Protection | Dataplex Data Profiling |
|-----------|--------------------------|------------------------|
| **PII detection** | 150+ infoTypes (SSN, CC, email, etc.) | Basic sensitivity detection |
| **Statistical profiling** | Risk and sensitivity scores | Full column statistics (min, max, distribution) |
| **De-identification** | Tokenization, masking, encryption | N/A |
| **Custom patterns** | Custom infoTypes (regex, dictionary) | N/A |
| **Scope** | BigQuery, GCS, Datastore | BigQuery, Iceberg |
| **Best for** | Compliance, PII protection | Data understanding, quality rules |

---

## Exam Tips & Pitfalls

1. **Column-level security uses policy tags; row-level security uses access policies**: These are two completely different mechanisms. Don't confuse them.
2. **Fine-Grained Reader sees raw data; Masked Reader sees masked data; No role = denied**: This three-tier interaction is heavily tested.
3. **Only ONE policy tag per column**: You cannot apply multiple policy tags to the same column. Use taxonomy hierarchy instead.
4. **Row access policies use GoogleSQL only**: Legacy SQL is NOT supported. Queries with Legacy SQL against RLS tables will fail.
5. **Data lineage is project-level, not service-level**: Enabling the Data Lineage API enables lineage for ALL integrated services in that project, not just one.
6. **BigQuery lineage has 24-hour delay**: Lineage information appears within 24 hours after the BigQuery job completes.
7. **TRUE filter for service accounts**: For ETL/service operations needing full table access, grant a row access policy with a TRUE filter. Otherwise, the service account sees no rows.
8. **Subquery RLS policies are NOT compatible with Storage Read API**: The BigQuery Storage Read API only supports simple filter predicates in row access policies.
9. **Authorized views vs. RLS tradeoff**: Both can be vulnerable to side-channel attacks. RLS provides better security for dashboards with mixed-permission users. Separate tables are best for complete isolation (e.g., external partners).
10. **Policy tags = Data Catalog API (unchanged)**: Policy tag and taxonomy APIs remain in Data Catalog and do NOT need migration to Knowledge Catalog.
11. **Data masking is additive to column-level security**: Masking is applied ON TOP of row-level security. A masked user sees filtered rows with masked values.
12. **SDP for PII, Dataplex for stats**: If the question asks "find SSNs or credit card numbers," the answer is Sensitive Data Protection. If it asks "understand data distribution," the answer is Dataplex profiling.
13. **Upgrade external tables to BigLake for governance**: External tables don't support column-level or row-level security. BigLake tables do.
14. **Up to 9 data policies per policy tag**: With 1 reserved for column-level access control, leaving 8 for masking rules.
15. **Data lineage supports OpenLineage**: If you already use OpenLineage, you can import events into Knowledge Catalog.

---

## References

- [Introduction to Column-Level Security](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro)
- [Restricting Access with Column-Level Security](https://docs.cloud.google.com/bigquery/docs/column-level-security)
- [Introduction to Row-Level Security](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro)
- [Managing Row-Level Security](https://docs.cloud.google.com/bigquery/docs/managing-row-level-security)
- [Introduction to Data Masking](https://docs.cloud.google.com/bigquery/docs/column-data-masking-intro)
- [Mask Column Data](https://docs.cloud.google.com/bigquery/docs/column-data-masking)
- [Best Practices for Policy Tags](https://docs.cloud.google.com/bigquery/docs/best-practices-policy-tags)
- [About Data Lineage](https://docs.cloud.google.com/dataplex/docs/about-data-lineage)
- [Data Lineage Considerations](https://docs.cloud.google.com/dataplex/docs/lineage-considerations)
- [Track Lineage Quickstart](https://docs.cloud.google.com/dataplex/docs/track-lineage-quickstart)
- [Use Data Lineage](https://docs.cloud.google.com/dataplex/docs/use-lineage)
- [Lake Security (Dataplex)](https://docs.cloud.google.com/dataplex/docs/lake-security)
- [BigQuery Data Governance Overview](https://docs.cloud.google.com/bigquery/docs/data-governance)
- [Sensitive Data Protection Overview](https://docs.cloud.google.com/sensitive-data-protection/docs/sensitive-data-protection-overview)
- [Creating Inspection Templates (SDP)](https://docs.cloud.google.com/sensitive-data-protection/docs/creating-templates-inspect)
- [Data Profiles for BigQuery (SDP)](https://docs.cloud.google.com/sensitive-data-protection/docs/data-profiles)
- [OpenLineage Integration](https://docs.cloud.google.com/dataplex/docs/open-lineage)
- [Best Practices for Row-Level Security](https://docs.cloud.google.com/bigquery/docs/best-practices-row-level-security)

