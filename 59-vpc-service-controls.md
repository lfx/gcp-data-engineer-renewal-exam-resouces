# 59. VPC Service Controls

## Executive Summary

VPC Service Controls is a Google Cloud security feature that creates **service perimeters** around Google-managed resources to mitigate data exfiltration risks. It acts as a logical firewall for API-level access to GCP services such as BigQuery, Cloud Storage, Spanner, and 100+ other services. VPC Service Controls prevents data from leaving a defined perimeter even if an attacker has valid credentials, stolen OAuth tokens, or has misconfigured IAM permissions. It is one of the most critical security layers tested on the Professional Data Engineer exam.

## Architecture

### Core Components

1. **Access Policy**: A container object that holds service perimeters and access levels. An organization can have one organization-level access policy and up to 50 scoped (folder/project-level) policies.

2. **Service Perimeters**: Define a security boundary around GCP projects and services. Resources inside the perimeter can communicate freely; cross-perimeter communication is blocked by default.
   - **Enforced mode**: Actively blocks requests that violate the perimeter policy.
   - **Dry-run mode**: Logs violations without blocking -- used for testing and impact assessment.

3. **Access Levels**: Defined via Access Context Manager. Classify requests based on attributes such as:
   - Source IP ranges (CIDR blocks)
   - Device attributes (via Endpoint Verification)
   - Geographic location
   - Identity (service accounts, user groups)

4. **Ingress Rules**: Allow API clients **outside** the perimeter to access resources **inside** the perimeter. Supports fine-grained control over identity, source, project, and methods.

5. **Egress Rules**: Allow API clients or resources **inside** the perimeter to access Google Cloud resources **outside** the perimeter. The perimeter does not block access to third-party/internet services.

6. **Bridge Perimeters**: Enable bidirectional communication between projects in different service perimeters. Google now recommends using ingress/egress rules instead as they provide more granular controls.

### How It Works

```
Internet / External
        |
   [Access Level Check] --> Denied or Allowed
        |
   [Service Perimeter Boundary]
        |
   [Ingress Rules] --> Allowed into perimeter
        |
   [Protected GCP Services: BigQuery, GCS, Spanner, etc.]
        |
   [Egress Rules] --> Allowed out of perimeter
```

### VPC Accessible Services

When enabled, limits which Google services can be accessed from network endpoints inside the perimeter. This prevents compromised code from using unsecured services.

### Restricted VIP vs Private VIP

- **Restricted VIP** (`restricted.googleapis.com` -- 199.36.153.4/30): Routes to only VPC-SC-supported services. Recommended for maximum security.
- **Private VIP** (`private.googleapis.com`): Routes to all Google APIs, including those not supported by VPC-SC. Entities inside the network can access unsecured services, creating potential exfiltration paths.

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| Prevents data exfiltration even with valid credentials | Complex to configure, especially at scale |
| Works across 100+ GCP services | Some services have known limitations |
| Dry-run mode allows safe testing | Dry-run does not apply to VIP routing |
| Granular ingress/egress rules | Can break existing workflows if not planned |
| Integrates with Access Context Manager | Access levels do not have a dry-run equivalent |
| Scoped policies for folders/projects | Bridge perimeters are being deprecated in favor of rules |

## Pricing & Cost Optimization

- **VPC Service Controls itself is free** -- no additional charges for creating perimeters, access levels, or policies.
- Costs are indirect:
  - Cloud Logging for audit logs (if exported to sinks)
  - Access Context Manager API calls
  - Operational overhead of managing perimeters
- **Cost optimization tip**: Use dry-run mode extensively before enforcing to avoid costly operational disruptions.

## Limitations & Quotas

### Access Policy Limits

| Type | Limit |
|------|-------|
| Service perimeters per policy | 10,000 (includes bridges) |
| Protected resources per policy | 40,000 |
| Identity groups in ingress/egress | 1,000 |
| Agent identities (Preview) | 3,000 |
| VPC networks referenced | 500 |
| Total rule title character length | 240,000 |

### Service Perimeter Limits

| Type | Limit |
|------|-------|
| Attributes per perimeter (ingress + egress) | 6,000 |

### Organization Limits

| Type | Limit |
|------|-------|
| Organization-level access policy | 1 |
| Scoped access policies | 50 |

### Key Limitations

- A project can belong to only **one enforced perimeter** and **one dry-run perimeter**.
- Dry-run mode does not help understand the impact of restricting to restricted/private VIP.
- Access levels do not have a dry-run equivalent -- you must create new access levels to test changes.
- Some GCP services have **known service-specific limitations** (e.g., Cloud Run does not support IAM-based ingress rules).
- Shared VPC host projects must be included in the perimeter alongside service projects.
- Policy propagation can take up to 15 minutes.

## Security & Compliance

- **Defense in Depth**: VPC-SC complements IAM, VPC firewalls, and organization policies. It protects against scenarios where IAM alone is insufficient (stolen tokens, misconfigured permissions, malicious insiders).
- **Data Residency**: Helps enforce data boundaries for regulatory compliance (GDPR, HIPAA, etc.).
- **Audit Logging**: All perimeter violations are logged in Cloud Audit Logs. Dry-run violations include `metadata.dryRun = True`.
- **Organizational Policies**: Can enforce VPC-SC usage across the organization.
- **Works with CMEK and DLP**: Combine VPC-SC with Cloud KMS CMEK and DLP for comprehensive data protection.

## Operational Excellence & Reliability

- **Dry-run before enforcing**: Always test with dry-run mode. Create perimeters with only a dry-run configuration first, evaluate audit logs, then enforce.
- **Incremental rollout**: Add projects and services to perimeters incrementally.
- **Monitoring**: Set up Cloud Monitoring alerts on VPC-SC violation logs.
- **Emergency access**: Pre-configure emergency ingress rules with specific access levels for break-glass scenarios.
- **Automation**: Use Terraform or gcloud CLI to manage perimeters as code for reproducibility.

## Best Practices

1. **Start with dry-run mode** for every new or modified perimeter.
2. **Use ingress/egress rules instead of bridge perimeters** for more granular control.
3. **Use the restricted VIP** (`restricted.googleapis.com`) for maximum security.
4. **Include Shared VPC host projects** in the perimeter with service projects.
5. **Batch protected resource additions** in groups of 10,000 or fewer to avoid timeouts.
6. **Coordinate dry-run enforcement** across teams -- enforcing all dry-run configs applies to all modified perimeters.
7. **Use scoped policies** for multi-team organizations to delegate perimeter management.
8. **Test access levels independently** before applying them to perimeters.
9. **Document all ingress/egress rules** with meaningful titles (up to 240,000 total characters).
10. **Monitor quota utilization** via the Google Cloud console's VPC Service Controls quota page.

## Alternatives & Comparison

| Feature | VPC Service Controls | VPC Firewall Rules | IAM |
|---------|---------------------|-------------------|-----|
| Scope | API-level access to GCP services | Network-level (IP/port) | Identity-based permissions |
| Protects against | Data exfiltration, stolen credentials | Network intrusion | Unauthorized access |
| Granularity | Service + project + identity | IP + port + protocol | Resource + action + identity |
| Works with managed services | Yes (100+ services) | No (only VM-based) | Yes |
| Can prevent authorized user exfiltration | Yes | No | No |

**When to use VPC-SC**: Always use for production workloads handling sensitive data, especially in regulated industries. It is the primary tool for preventing data exfiltration from managed services.

## Exam Tips & Pitfalls

1. **Exam favorite**: Questions about preventing data exfiltration from BigQuery or GCS almost always point to VPC Service Controls.
2. **Dry-run mode**: Know that it logs but does not block. It only logs requests that would be denied by the dry-run config but are NOT already denied by the enforced config.
3. **Bridge perimeters vs ingress/egress rules**: Google recommends ingress/egress rules. Bridges are bidirectional and less granular.
4. **Restricted VIP**: If asked about maximum security for API access, choose restricted VIP.
5. **Access levels**: Based on request context (IP, device, location), NOT on identity alone.
6. **Project membership**: A project can only be in ONE enforced perimeter. Moving a project between perimeters requires careful sequencing.
7. **Shared VPC**: Host project MUST be in the same perimeter as service projects.
8. **Perimeter ≠ VPC**: VPC-SC perimeters are about API access, not network connectivity. They work at a different layer.
9. **Not free from IAM**: VPC-SC does not replace IAM. Both are needed. VPC-SC adds a perimeter check ON TOP of IAM.
10. **Propagation delay**: Policy changes can take up to 15 minutes to take effect.

## References

- [VPC Service Controls Overview](https://docs.cloud.google.com/vpc-service-controls/docs/overview)
- [Service Perimeters](https://docs.cloud.google.com/vpc-service-controls/docs/service-perimeters)
- [Ingress and Egress Rules](https://docs.cloud.google.com/vpc-service-controls/docs/ingress-egress-rules)
- [Dry-Run Mode](https://docs.cloud.google.com/vpc-service-controls/docs/dry-run-mode)
- [Supported Products](https://docs.cloud.google.com/vpc-service-controls/docs/supported-products)
- [Quotas and Limits](https://docs.cloud.google.com/vpc-service-controls/quotas)
- [Private Connectivity](https://docs.cloud.google.com/vpc-service-controls/docs/private-connectivity)
- [Access Context Manager](https://docs.cloud.google.com/access-context-manager/docs/overview)
- [Troubleshooting](https://docs.cloud.google.com/vpc-service-controls/docs/troubleshooting)
