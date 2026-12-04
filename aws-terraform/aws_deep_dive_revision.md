# AWS Deep Dive --- Quick Revision Notes & Interview Q&A

**Phase 1 · Weeks 1--3 \| Architect / DevOps / Platform Engineering
perspective**

> **How to use this file:** Read the two-line concept notes for a fast
> refresh, then practise the questions aloud. For design questions,
> explain the requirement, architecture, security, availability, failure
> handling, observability, and cost trade-offs.

------------------------------------------------------------------------

# Part 1 --- Quick-glance revision notes

## 1. IAM and workload identity

  -----------------------------------------------------------------------
  Topic                               Two-line revision
  ----------------------------------- -----------------------------------
  **IAM users vs roles**              A user represents a long-lived
                                      identity, commonly for a human or
                                      legacy workload; a role is an
                                      identity with permissions that is
                                      assumed temporarily. Prefer
                                      federation and roles over creating
                                      long-lived IAM users and access
                                      keys.

  **IAM policies**                    Policies are JSON permission
                                      documents containing Effect,
                                      Action, Resource, and optional
                                      Condition. An explicit Deny
                                      overrides an Allow; permissions are
                                      otherwise denied by default.

  **Identity-based vs resource-based  Identity policies attach to users,
  policies**                          groups, or roles and say what that
                                      identity can do. Resource policies
                                      attach to resources such as S3
                                      buckets or KMS keys and say who can
                                      access that resource.

  **AssumeRole**                      An identity calls STS `AssumeRole`
                                      to obtain temporary credentials for
                                      a role. The role's trust policy
                                      decides who may assume it; its
                                      permissions policies decide what it
                                      can do after assumption.

  **STS**                             AWS Security Token Service issues
                                      temporary, limited-duration
                                      credentials for roles and
                                      federation. These credentials
                                      contain an access key, secret key,
                                      and session token, and expire
                                      automatically.

  **Cross-account access**            The target account creates a role
                                      with a trust policy allowing the
                                      source account or principal; the
                                      source principal also needs
                                      permission to call
                                      `sts:AssumeRole`. The caller then
                                      uses temporary role credentials,
                                      with both accounts' guardrails and
                                      resource policies considered.

  **IAM conditions**                  Conditions restrict a permission
                                      using context such as source IP,
                                      VPC endpoint, MFA, tags, time, or
                                      requested region. They make
                                      policies more precise, but
                                      incorrect condition logic can
                                      unintentionally block valid access.

  **Least privilege**                 Grant only the actions, resources,
                                      and conditions required for a
                                      workload, and remove unused
                                      permissions. Use CloudTrail and IAM
                                      Access Analyzer / policy analysis
                                      to refine permissions over time.

  **IRSA for EKS**                    IAM Roles for Service Accounts maps
                                      a Kubernetes service account to an
                                      IAM role using the cluster's OIDC
                                      provider. A pod obtains a projected
                                      service-account token and exchanges
                                      it through STS for temporary role
                                      credentials.

  **EKS Pod Identity**                EKS Pod Identity associates a
                                      Kubernetes namespace/service
                                      account with an IAM role through
                                      the EKS Pod Identity Agent and AWS
                                      service. It provides temporary
                                      credentials to pods without static
                                      keys; check regional, cluster, and
                                      agent prerequisites.
  -----------------------------------------------------------------------

### IAM mental model

-   **Trust policy:** who can assume the role?
-   **Permissions policy:** what can the assumed role do?
-   **STS:** how does the caller get temporary credentials?
-   **Resource policy / SCP / permissions boundary / session policy:**
    what additional limits or grants apply?

## 2. AWS networking

  -----------------------------------------------------------------------
  Topic                               Two-line revision
  ----------------------------------- -----------------------------------
  **VPC**                             A VPC is a logically isolated
                                      network in one AWS Region, with a
                                      CIDR range that you divide into
                                      subnets. Route tables, gateways,
                                      network controls, and endpoints
                                      determine how resources
                                      communicate.

  **Public vs private subnet**        A subnet is public when its
                                      associated route table has a route
                                      to an Internet Gateway; a public IP
                                      alone does not make a subnet
                                      public. A private subnet has no
                                      direct IGW route and commonly uses
                                      NAT for outbound IPv4 internet
                                      access.

  **Route tables**                    Route tables decide the next hop
                                      for traffic based on the most
                                      specific matching destination
                                      (longest-prefix match). Each subnet
                                      is associated with one route table,
                                      explicitly or through the VPC main
                                      route table.

  **Internet Gateway (IGW)**          An IGW is attached to a VPC and
                                      enables internet communication for
                                      resources with suitable public
                                      addressing and routes. The subnet
                                      route table needs a default route
                                      to the IGW, and security controls
                                      must permit the traffic.

  **NAT Gateway**                     A NAT Gateway lets instances in
                                      private subnets initiate outbound
                                      IPv4 connections without accepting
                                      unsolicited inbound internet
                                      connections. It is placed in a
                                      public subnet and needs an Elastic
                                      IP and an IGW route; use one per AZ
                                      for resilient designs.

  **Network ACL (NACL)**              A NACL is a stateless subnet-level
                                      filter, so inbound and outbound
                                      rules must allow both directions,
                                      including return ephemeral ports.
                                      Rules are evaluated in ascending
                                      rule-number order, and the first
                                      match applies.

  **Security Groups**                 Security groups are stateful,
                                      allow-only virtual firewalls
                                      attached to ENIs/resources. Return
                                      traffic is automatically allowed;
                                      design rules around required
                                      sources, destinations, and ports
                                      rather than broad CIDRs.

  **VPC endpoints**                   Endpoints provide private
                                      connectivity from a VPC to
                                      supported AWS services without
                                      traversing the public internet.
                                      Gateway endpoints support
                                      S3/DynamoDB through route tables;
                                      interface endpoints use PrivateLink
                                      ENIs and security groups.

  **Transit Gateway (TGW)**           TGW is a regional network hub
                                      connecting VPCs and on-premises
                                      networks through attachments and
                                      route tables. It simplifies
                                      hub-and-spoke connectivity, but
                                      routing, segmentation, propagation,
                                      and inter-region needs must be
                                      designed deliberately.

  **DNS / Route 53**                  DNS translates names to records;
                                      Route 53 provides public and
                                      private hosted zones, health
                                      checks, and routing policies. For
                                      VPC workloads, verify VPC DNS
                                      support/hostnames, resolver rules,
                                      private zones, and caching/TTL
                                      behaviour.

  **ALB vs NLB**                      ALB operates at Layer 7 and
                                      supports HTTP/HTTPS routing by
                                      host, path, and headers, plus
                                      features such as redirects and WAF
                                      integration. NLB operates at Layer
                                      4 for TCP/UDP/TLS, offers very high
                                      performance and static IP options,
                                      and preserves source IP in common
                                      configurations.
  -----------------------------------------------------------------------

### Networking mental model

Trace a packet in order: **DNS → route table → gateway/endpoint → NACL →
security group → listener/target → application**. For a failure, check
both the forward path and return path.

## 3. Compute and containers

  -----------------------------------------------------------------------
  Topic                               Two-line revision
  ----------------------------------- -----------------------------------
  **EC2**                             EC2 provides virtual machines with
                                      selectable instance families,
                                      sizes, storage, networking, and
                                      operating systems. Choose based on
                                      CPU, memory, storage, network,
                                      accelerator, licensing, and
                                      workload characteristics---not just
                                      vCPU count.

  **Auto Scaling Group (ASG)**        An ASG maintains a desired number
                                      of EC2 instances across selected
                                      Availability Zones and replaces
                                      unhealthy instances. Scaling
                                      policies can react to metrics,
                                      schedules, or predictive signals;
                                      use health checks and lifecycle
                                      hooks carefully.

  **AMI**                             An Amazon Machine Image is a
                                      template containing the
                                      operating-system image and
                                      configuration needed to launch
                                      instances. Build versioned,
                                      patched, hardened golden AMIs and
                                      automate their promotion and
                                      rollback.

  **Launch Template**                 A Launch Template defines EC2
                                      launch settings such as AMI,
                                      instance type, key pair, security
                                      groups, IAM profile, storage, and
                                      user data. ASGs can reference
                                      template versions so changes are
                                      controlled and reproducible.

  **Spot Instances**                  Spot uses spare EC2 capacity at a
                                      discount, but AWS can interrupt it
                                      when capacity is needed. Use
                                      diversified instance types/AZs,
                                      capacity-optimized allocation,
                                      interruption handling, and
                                      resilient/stateless workloads.

  **ECS**                             ECS is AWS's managed container
                                      orchestration service; tasks run on
                                      Fargate or EC2 capacity and are
                                      grouped into services. It
                                      integrates with IAM task roles,
                                      load balancers, service discovery,
                                      and deployment controls, with less
                                      Kubernetes operational surface.

  **EKS**                             EKS is AWS-managed Kubernetes
                                      control plane; worker capacity runs
                                      on managed/self-managed nodes or
                                      Fargate profiles. You still design
                                      cluster networking, identity,
                                      add-ons, upgrades, policies,
                                      observability, and workload
                                      operations.
  -----------------------------------------------------------------------

### ECS vs EKS --- interview distinction

-   Choose **ECS** when you want AWS-native container orchestration with
    a simpler operational model and do not need Kubernetes
    APIs/ecosystem.
-   Choose **EKS** when Kubernetes portability, ecosystem tooling,
    custom controllers, or an existing Kubernetes operating model is
    important.
-   Both can run containers; neither automatically makes applications
    highly available---replicas, placement, health checks, storage, and
    dependencies matter.

## 4. Storage

  -----------------------------------------------------------------------
  Topic                               Two-line revision
  ----------------------------------- -----------------------------------
  **S3**                              S3 is durable object storage for
                                      files, backups, logs, artifacts,
                                      and data lakes; objects live in
                                      buckets and are accessed through
                                      APIs. Use versioning, lifecycle
                                      policies, encryption,
                                      block-public-access, bucket
                                      policies, replication, and
                                      appropriate storage classes.

  **EBS**                             EBS provides persistent block
                                      volumes for EC2, typically attached
                                      within one AZ; it behaves like a
                                      disk that the OS formats and
                                      mounts. Select volume
                                      type/size/IOPS/throughput, snapshot
                                      for backup, and plan encryption and
                                      AZ-level recovery.

  **EFS**                             EFS is managed, elastic NFS file
                                      storage that can be mounted by
                                      multiple Linux clients across AZs.
                                      Use mount targets, security groups,
                                      access points, encryption,
                                      lifecycle tiers, and
                                      throughput/performance modes
                                      appropriate to the workload.
  -----------------------------------------------------------------------

### Storage selection

-   **S3:** object data, API access, massive scale, not a mounted POSIX
    disk by default.
-   **EBS:** block device for a specific compute instance / AZ-oriented
    architecture.
-   **EFS:** shared file system for multiple Linux instances or
    containers.

## 5. Databases

  -----------------------------------------------------------------------
  Topic                               Two-line revision
  ----------------------------------- -----------------------------------
  **RDS**                             RDS is a managed relational
                                      database service for engines such
                                      as PostgreSQL, MySQL, MariaDB,
                                      Oracle, and SQL Server. Multi-AZ
                                      provides high availability through
                                      a standby/failover design; read
                                      replicas are primarily for read
                                      scaling and can also support DR
                                      patterns.

  **Aurora**                          Aurora is an AWS relational
                                      database compatible with MySQL or
                                      PostgreSQL, with a distributed
                                      storage architecture and separate
                                      compute/storage layers. It supports
                                      Multi-AZ storage replication,
                                      reader instances, and managed
                                      failover; select provisioned or
                                      Serverless v2 based on workload.

  **DynamoDB basics**                 DynamoDB is a serverless managed
                                      NoSQL key-value/document database
                                      designed for low-latency,
                                      high-scale access. Model around
                                      partition and sort keys and access
                                      patterns; use GSIs/LSIs, TTL,
                                      conditional writes, transactions,
                                      streams, and on-demand or
                                      provisioned capacity as needed.
  -----------------------------------------------------------------------

### Database mental model

-   Relational (RDS/Aurora): structured schema, SQL, joins/transactions,
    relational constraints.
-   DynamoDB: access-pattern-first data modelling; avoid assuming
    arbitrary joins or scans are cheap.
-   **Multi-AZ is availability; read replicas are read scaling**---do
    not describe them as interchangeable.

## 6. Security and audit

  -----------------------------------------------------------------------
  Topic                               Two-line revision
  ----------------------------------- -----------------------------------
  **KMS**                             AWS KMS manages cryptographic keys
                                      and performs or controls
                                      cryptographic operations used by
                                      AWS services and applications. Key
                                      policies, IAM policies, grants,
                                      rotation, aliases, and encryption
                                      context govern key use; losing key
                                      access can make encrypted data
                                      unusable.

  **Secrets Manager**                 Secrets Manager securely stores and
                                      retrieves secrets such as database
                                      credentials and API keys, with
                                      rotation integrations and version
                                      staging. Grant access through IAM,
                                      retrieve at runtime, cache safely,
                                      and avoid logging secret values.

  **Systems Manager Parameter Store** Parameter Store stores
                                      configuration values and
                                      parameters, with SecureString
                                      encryption through KMS for
                                      sensitive values. It is useful for
                                      hierarchical configuration and
                                      simpler secret/config use cases;
                                      compare advanced features,
                                      rotation, and cost with Secrets
                                      Manager.

  **CloudTrail**                      CloudTrail records AWS account
                                      activity and API events, helping
                                      answer who did what, when, and from
                                      where. Enable an organization-wide
                                      multi-region trail, protect and
                                      retain logs in a secured S3 bucket,
                                      and alert on high-risk events.
  -----------------------------------------------------------------------

### Security mental model

Use federation/roles, least privilege, private networking, encryption at
rest/in transit, secret rotation, centralized audit logs, and
preventive/detective guardrails. A secure design must also protect the
logs and keys that make investigations possible.

## 7. Monitoring and network observability

  -----------------------------------------------------------------------
  Topic                               Two-line revision
  ----------------------------------- -----------------------------------
  **CloudWatch**                      CloudWatch collects metrics, logs,
                                      and events and supports dashboards,
                                      alarms, and automated actions.
                                      Instrument infrastructure and
                                      applications with meaningful
                                      metrics, structured logs, traces,
                                      and actionable alerts tied to
                                      service objectives.

  **CloudTrail (monitoring use)**     CloudTrail is an audit/API activity
                                      record, not a replacement for
                                      application or infrastructure
                                      metrics. Use it to detect
                                      control-plane changes and
                                      investigate identity,
                                      configuration, and access events.

  **VPC Flow Logs**                   VPC Flow Logs capture metadata
                                      about IP traffic to/from VPC,
                                      subnet, or ENI network interfaces.
                                      They help diagnose
                                      accepted/rejected traffic and
                                      traffic patterns, but do not
                                      capture packet payloads or replace
                                      packet-level inspection.
  -----------------------------------------------------------------------

### Monitoring distinction

-   **CloudWatch:** how is the system behaving? Metrics, logs, alarms.
-   **CloudTrail:** who changed/called what in AWS?
-   **VPC Flow Logs:** what network flows were accepted or rejected?

------------------------------------------------------------------------

# Part 2 --- Architecture and troubleshooting interview questions with answers

## A. IAM and identity

### 1. What is the difference between an IAM user and an IAM role?

**Answer:** An IAM user is a persistent identity and may have long-lived
credentials. A role is assumed and provides temporary credentials; for
workloads and federated humans, roles are generally safer because
credentials expire and can be centrally controlled.

### 2. What is the difference between a trust policy and a permissions policy?

**Answer:** The trust policy defines which principals can assume a role
(`sts:AssumeRole`, or the relevant web-identity action). The permissions
policy defines what actions the role can perform after it is assumed.

### 3. How does AWS evaluate IAM permissions?

**Answer:** By default, access is implicitly denied. An applicable Allow
is required, but any applicable explicit Deny overrides it; boundaries,
session policies, SCPs, resource policies, and service-specific rules
can further affect the result.

### 4. Identity-based policy vs resource-based policy?

**Answer:** An identity policy is attached to an IAM identity and grants
that identity permissions. A resource policy is attached to a resource
and names the principals allowed or denied access, such as an S3 bucket
policy or KMS key policy.

### 5. Explain AssumeRole and STS.

**Answer:** A trusted principal calls STS `AssumeRole`; STS validates
the role's trust policy and returns temporary credentials. The caller
uses those credentials to act with the role's permissions until the
session expires.

### 6. How would you design cross-account access?

**Answer:** Create a narrowly scoped role in the target account and
trust the required source account role or principal. Permit
`sts:AssumeRole` in the source identity policy, enforce external ID/MFA
or conditions where appropriate, use short sessions, and audit with
CloudTrail.

### 7. What is an external ID and when is it useful?

**Answer:** An external ID is a value included in an AssumeRole request
and checked by the target role's trust policy. It helps prevent the
confused-deputy problem when a third-party service assumes roles in
multiple customer accounts; it is not a password.

### 8. What is least privilege?

**Answer:** Grant only required actions on specific resources under
required conditions. Start narrow, observe actual API calls, use access
analysis, and periodically remove unused permissions.

### 9. How do IAM conditions help?

**Answer:** Conditions add context restrictions such as `aws:SourceIp`,
`aws:RequestedRegion`, resource tags, MFA, or VPC endpoint IDs. They
reduce the scope of a permission but must be tested because missing
context keys or incorrect operators can deny legitimate requests.

### 10. How does a pod access S3 without storing AWS credentials?

**Answer:** Associate the Kubernetes service account with an IAM role
using IRSA or EKS Pod Identity. The pod receives temporary credentials
through the supported identity flow, and the role grants only the
required S3 actions on the required bucket/prefix.

### 11. IRSA vs EKS Pod Identity?

**Answer:** IRSA uses the cluster OIDC provider and a web-identity token
exchanged with STS. EKS Pod Identity uses the EKS Pod Identity Agent and
an association between a cluster/service account and role; choose based
on cluster support, operational model, and integration requirements.

### 12. How would you troubleshoot AccessDenied from a pod?

**Answer:** Confirm the pod's service account, role
association/annotation, token projection, agent or OIDC setup, and the
role trust policy. Then inspect the role's identity policy, bucket
policy, KMS key policy, SCP/boundary/session restrictions, requested
resource ARN, and CloudTrail event.

## B. Networking

### 13. Explain a VPC architecture for a production application.

**Answer:** Use a VPC with non-overlapping CIDRs and public and private
subnets spread across at least two AZs. Put internet-facing load
balancers in public subnets, application nodes in private subnets, and
databases in isolated private subnets; add NAT/endpoints, routing,
security groups, NACLs, DNS, and flow logs.

### 14. What makes a subnet public?

**Answer:** Its associated route table has a route to an Internet
Gateway, typically `0.0.0.0/0`. A resource also needs suitable public
addressing and security rules for direct internet communication.

### 15. How does a private EC2 instance access the internet?

**Answer:** Route its subnet's default IPv4 route to a NAT Gateway in a
public subnet; that public subnet routes to the IGW. The instance needs
outbound security-group permission and return traffic is statefully
handled; deploy NAT per AZ for resilient production designs.

### 16. Does a NAT Gateway allow inbound internet traffic to a private instance?

**Answer:** No, it supports connections initiated from the private side
and their return traffic. For inbound application traffic, use a public
load balancer, proxy, VPN, or another deliberately designed ingress
path.

### 17. Security Group vs NACL?

**Answer:** A security group is stateful and attached to network
interfaces; it supports allow rules. A NACL is stateless and
subnet-level, supports allow and deny rules, and needs explicit
return-path rules including ephemeral ports.

### 18. What is the difference between an IGW and NAT Gateway?

**Answer:** An IGW provides internet connectivity for appropriately
addressed resources in a VPC. A NAT Gateway allows private IPv4
resources to initiate outbound internet connections without exposing
them to unsolicited inbound connections.

### 19. Gateway endpoint vs interface endpoint?

**Answer:** Gateway endpoints for S3 and DynamoDB add routes to route
tables and do not use PrivateLink ENIs. Interface endpoints create
private ENIs using PrivateLink, are controlled by security groups, and
support many other AWS services.

### 20. Why use VPC endpoints?

**Answer:** They keep supported service traffic on AWS private
networking, reduce reliance on NAT/internet egress, and can reduce cost.
Restrict access with endpoint policies, resource policies, DNS, and
security groups where applicable.

### 21. What is Transit Gateway?

**Answer:** It is a regional hub that connects multiple VPCs and
on-premises networks through attachments. It simplifies large network
topologies, while TGW route tables provide segmentation and controlled
propagation between network domains.

### 22. ALB vs NLB --- when would you use each?

**Answer:** Use ALB for HTTP/HTTPS applications needing host/path/header
routing, HTTP-aware features, or WAF integration. Use NLB for
TCP/UDP/TLS workloads, high-throughput low-latency traffic, static IP
needs, or protocols not understood at Layer 7.

### 23. How would you troubleshoot DNS resolution failure in a VPC?

**Answer:** Check the record and hosted zone, VPC DNS support/hostnames,
resolver rules and associations, DHCP options, security controls, and
whether the client uses the expected resolver. Also check TTL/cache,
private hosted-zone associations, and endpoint private DNS settings.

### 24. What is the longest-prefix-match rule?

**Answer:** When multiple routes match a destination, the route with the
most specific (longest) CIDR prefix wins. This is why a specific route
can take precedence over a default route.

## C. Compute and containers

### 25. What is an Auto Scaling Group?

**Answer:** An ASG maintains a desired number of EC2 instances and
replaces unhealthy instances. It can scale based on metrics, schedules,
or predictive policies and should span multiple AZs for availability.

### 26. How do you make an EC2-based application highly available?

**Answer:** Place instances in an ASG across multiple AZs behind an
ALB/NLB, use health checks, and keep instances replaceable from a
versioned AMI/Launch Template. Store durable state outside the instance
and make deployments and scaling safe.

### 27. What is the difference between an AMI and a Launch Template?

**Answer:** An AMI is the machine image used to boot an instance. A
Launch Template describes how to launch it, including the AMI ID plus
instance type, networking, IAM profile, storage, and user data.

### 28. How do you use Spot Instances safely?

**Answer:** Use Spot for fault-tolerant, stateless, interruptible, or
queue-based workloads, with diversified instance types and AZs. Handle
interruption notices, drain workloads gracefully, checkpoint progress,
and retain On-Demand capacity for critical baseline demand.

### 29. ECS vs EKS --- how do you choose?

**Answer:** ECS is a simpler AWS-native orchestrator with less
Kubernetes platform overhead. EKS is appropriate when Kubernetes APIs,
ecosystem tools, portability, or existing Kubernetes expertise are
strategic requirements; compare operational effort as well as feature
fit.

### 30. What are the main components of EKS?

**Answer:** EKS provides the managed Kubernetes control plane; worker
workloads run on managed/self-managed EC2 nodes or supported Fargate
profiles. Supporting components include VPC networking, IAM integration,
CNI, CoreDNS, kube-proxy, add-ons, ingress/load balancing, and
observability.

### 31. How would you secure an EKS cluster?

**Answer:** Restrict API endpoint access, use IAM federation and
least-privilege RBAC, and give pods scoped IAM roles through IRSA or Pod
Identity. Enforce network policies and security groups, use private
nodes, encrypt secrets, scan/sign images, apply admission/pod security
controls, patch nodes/add-ons, and audit with CloudTrail and Kubernetes
logs.

### 32. How would you upgrade an EKS cluster safely?

**Answer:** Review version skew and deprecated APIs, test add-ons and
workloads in non-production, back up critical configuration, and upgrade
control plane and compatible add-ons/nodes in a planned sequence. Use
rolling node replacement, disruption budgets, health checks, and a
rollback/recovery plan.

## D. Storage and databases

### 33. S3 vs EBS vs EFS?

**Answer:** S3 is object storage accessed through APIs, EBS is block
storage attached to compute, and EFS is a shared NFS file system. Select
based on access pattern, sharing, latency, durability, consistency, and
application filesystem requirements.

### 34. How would you secure an S3 bucket?

**Answer:** Enable Block Public Access, disable ACLs where suitable and
use bucket policies with least privilege. Enable encryption (SSE-S3 or
SSE-KMS as required), versioning, access logging/audit, TLS-only access,
and lifecycle/retention controls.

### 35. How do you recover a deleted or overwritten S3 object?

**Answer:** If versioning was enabled, restore a previous object version
or remove the delete marker as appropriate. Without versioning, recovery
depends on replication, backup, retention, or another copy; lifecycle
and replication are not substitutes for a tested recovery plan.

### 36. EBS vs EFS?

**Answer:** EBS provides block storage, typically attached to one
instance at a time for common volume types and scoped to an AZ. EFS
provides shared NFS access for multiple Linux clients across AZs;
application compatibility and performance needs determine the choice.

### 37. RDS Multi-AZ vs read replica?

**Answer:** Multi-AZ is primarily for high availability and managed
failover, typically with a standby that is not used for normal read
scaling. Read replicas serve read traffic and can support reporting or
DR patterns, with replication lag and promotion considerations.

### 38. RDS vs Aurora?

**Answer:** RDS is the managed relational database service for several
engines. Aurora is an AWS-built relational engine compatible with
MySQL/PostgreSQL, with a distributed storage architecture, multiple
readers, and Aurora-specific scaling and failover capabilities.

### 39. When would you choose DynamoDB?

**Answer:** Choose it for key-value/document access patterns needing
predictable low latency and high scale with managed operations. Design
partition/sort keys and indexes around known queries; avoid modelling it
like a relational database with arbitrary joins.

### 40. What causes hot partitions in DynamoDB?

**Answer:** A skewed partition-key distribution sends too much traffic
to a small number of partitions. Use high-cardinality keys, distribute
writes, consider write sharding, and validate access patterns and
capacity metrics.

## E. Security, encryption, and audit

### 41. How does KMS envelope encryption work?

**Answer:** KMS protects a data key rather than encrypting every large
data object directly; the data key encrypts the data, and KMS encrypts
the data key. The encrypted data key is stored with the ciphertext and
must be decrypted through authorized KMS access to recover the plaintext
data key.

### 42. KMS key policy vs IAM policy?

**Answer:** The key policy is the primary resource policy controlling
access to a KMS key. IAM policies can grant permissions when the key
policy enables IAM-based delegation; grants can also provide scoped
access to AWS services and principals.

### 43. Secrets Manager vs Parameter Store?

**Answer:** Secrets Manager is purpose-built for secrets and supports
managed rotation workflows and secret version staging. Parameter Store
is useful for hierarchical configuration and SecureString values; choose
based on rotation, lifecycle, integration, throughput, and cost
requirements.

### 44. How should an application retrieve secrets?

**Answer:** Give its runtime role permission to retrieve only the
required secret, then fetch it at runtime over TLS and cache it for a
controlled period. Never hardcode secrets in source code, AMIs, user
data, container images, or logs.

### 45. What does CloudTrail capture?

**Answer:** CloudTrail records AWS API activity and related event
details such as identity, source, time, and request context. It supports
governance, auditing, and investigations, but it is not a packet capture
or application performance monitoring service.

### 46. How would you centralize AWS audit logs?

**Answer:** Use an organization-wide, multi-region CloudTrail trail and
deliver logs to a dedicated security/log archive account. Apply
restrictive bucket and KMS policies, integrity/retention controls,
monitoring, and alerting for suspicious or sensitive API activity.

## F. Monitoring and troubleshooting

### 47. CloudWatch vs CloudTrail?

**Answer:** CloudWatch monitors operational behaviour through metrics,
logs, alarms, and dashboards. CloudTrail records AWS API activity for
auditing and investigation; use both because they answer different
questions.

### 48. What are VPC Flow Logs useful for?

**Answer:** They show network-flow metadata, including
source/destination addresses, ports, protocol, and accept/reject status.
They help identify blocked paths and traffic patterns, but do not
contain packet payloads and may have delivery delay.

### 49. ALB returns 502 --- how do you troubleshoot?

**Answer:** Check ALB target health, target-group protocol/port,
listener rules, health-check path/codes, and security-group/NACL
reachability. Then inspect application logs and response behaviour,
TLS/backend protocol settings, connection resets/timeouts, container
readiness, and recent deployments; correlate ALB access logs and
CloudWatch metrics.

### 50. EC2 cannot access S3 --- what do you check?

**Answer:** Check DNS, route table, NAT or S3 gateway endpoint, endpoint
policy, security group/NACL egress and return path, and S3 regional
endpoint. Then verify instance profile credentials, IAM permissions,
bucket policy, KMS permissions for SSE-KMS, clock/TLS, and CloudTrail
AccessDenied events.

### 51. A private EC2 instance cannot reach the internet --- how do you troubleshoot?

**Answer:** Confirm the private subnet default route points to a NAT
Gateway in a public subnet, and that the NAT subnet has an IGW route and
an Elastic IP. Check NAT state/AZ, route propagation, NACL ephemeral
ports, security-group egress, DNS, and whether the destination is IPv4
or IPv6.

### 52. How do you investigate intermittent application latency?

**Answer:** Start with user-facing latency/error/traffic metrics, then
break down load balancer, application, database, and dependency latency.
Correlate logs/traces with CPU, memory, network, throttling, connection
pools, database load, scaling events, and recent deployments.

### 53. What is the difference between a metric, log, and trace?

**Answer:** A metric is a time-series measurement useful for alerting
and trends; a log is an event record with detailed context. A trace
follows a request across services and helps identify where latency or
failure occurs.

------------------------------------------------------------------------

# Part 3 --- Scenario / system-design questions

## 54. Design a highly available application on AWS.

**Strong answer structure:** 1. **Entry:** Route 53 with health-based
routing if needed; public ALB across at least two AZs. 2.
**Application:** Stateless EC2 Auto Scaling Group, ECS service, or EKS
deployment in private subnets across AZs; readiness/liveness and
load-balancer health checks. 3. **Data:** RDS/Aurora Multi-AZ for
relational data; DynamoDB for suitable key-value access patterns; S3 for
objects and static assets. 4. **Network:** VPC with public, private-app,
and isolated data subnets; least-privilege security groups; NAT per AZ
or VPC endpoints for AWS service access. 5. **Security:** IAM roles,
workload identity, KMS encryption, Secrets Manager, WAF where
appropriate, private database access, and centralized CloudTrail. 6.
**Operations:** CloudWatch metrics/logs/alarms, tracing, backups, tested
restore, infrastructure as code, rolling/blue-green deployments, and
runbooks. 7. **Resilience:** Multi-AZ first; define RTO/RPO and add
cross-region replication/failover only if business requirements justify
the cost and complexity.

**Key point:** Multi-AZ improves availability within a Region;
multi-region is a separate DR/business-continuity decision.

## 55. How would you secure an EKS cluster?

**Strong answer structure:** - Limit public API endpoint exposure;
prefer private endpoint access or trusted CIDRs. - Use IAM roles for
human access and map them to least-privilege Kubernetes RBAC. - Use IRSA
or EKS Pod Identity for pod-to-AWS access; no static AWS keys in pods. -
Isolate workloads with namespaces, network policies, security groups for
pods where appropriate, and pod security/admission controls. - Scan and
sign images; use trusted registries, non-root containers, read-only
filesystems, and resource limits. - Encrypt Kubernetes secrets with KMS
where configured; retrieve external secrets securely. - Patch Kubernetes
versions, nodes, and add-ons; use disruption budgets and tested
upgrades. - Enable control-plane audit/authenticator logs and
CloudTrail; monitor runtime and workload events.

## 56. How does a pod access S3 without storing AWS credentials?

**Strong answer:** Create a dedicated Kubernetes service account and
associate it with a narrowly scoped IAM role through IRSA or EKS Pod
Identity. The pod's SDK credential provider obtains short-lived
credentials automatically; the role allows only the required S3
bucket/prefix actions, and the bucket/KMS policies are checked too.

## 57. How would you design cross-account AWS access?

**Strong answer:** Keep workloads in separate accounts and create a
target-account role for each access purpose. Trust only the required
source role, allow `sts:AssumeRole` from the source, use external IDs
for third-party access when needed, apply least privilege and
organization guardrails, and centralize CloudTrail auditing.

## 58. ALB is returning 502. What is your troubleshooting sequence?

**Strong answer:** First determine whether targets are healthy and
whether the 502 is generated by the ALB or the application. Verify
listener and target-group configuration, backend protocol/port,
health-check endpoint, security-group/NACL paths, TLS settings, target
resets/timeouts, app/container readiness, and recent changes; inspect
ALB access logs, target health reason codes, CloudWatch metrics, and
application logs.

## 59. EC2 cannot access S3. What would you check?

**Strong answer:** Verify the instance has the intended IAM instance
profile and S3 permissions. Check DNS and the route to an S3 gateway
endpoint or NAT/IGW path, endpoint and bucket policies, security
controls, region, and KMS decrypt permissions if the object uses
SSE-KMS; use CloudTrail and CLI error details to isolate authorization
from connectivity.

## 60. Private subnet EC2 needs internet access. Explain the architecture.

**Strong answer:** Put a NAT Gateway with an Elastic IP in a public
subnet and route that subnet to the IGW. Route private-subnet
`0.0.0.0/0` traffic to the NAT Gateway; use one NAT Gateway per AZ for
fault isolation, and use VPC endpoints for supported AWS services to
reduce NAT traffic and cost.

## 61. How would you reduce AWS infrastructure cost?

**Strong answer:** - Right-size EC2, EBS, RDS, and EKS node capacity
using measured utilization and performance. - Use Savings Plans/Reserved
capacity for steady workloads and Spot for interruption-tolerant
workloads. - Scale non-production environments down or schedule them
off; use autoscaling and cluster bin-packing. - Move suitable S3 data to
lifecycle-managed storage classes and delete orphaned
snapshots/volumes/IPs/load balancers. - Use S3/DynamoDB gateway
endpoints and suitable interface endpoints to reduce NAT data processing
charges where economical. - Review NAT, cross-AZ, cross-region,
data-transfer, log-ingestion, and idle-resource costs. - Set budgets,
cost allocation tags, anomaly detection, and regular showback/chargeback
reviews.

**Key point:** Optimise cost without violating availability,
performance, security, or RTO/RPO requirements.

## 62. How would you design disaster recovery for an AWS application?

**Answer:** Start by agreeing on RTO and RPO, then choose
backup/restore, pilot light, warm standby, or multi-site active/active.
Replicate required data and artifacts, automate infrastructure
deployment, document DNS/failover steps, and regularly test restoration
and failback.

## 63. How do you deploy an application with minimal downtime?

**Answer:** Use rolling, blue/green, or canary deployments behind a load
balancer, with health checks and automated rollback criteria. Keep
database changes backward-compatible, drain connections gracefully, and
monitor error rate and latency during rollout.

## 64. How would you design secure access from an on-premises data centre to AWS?

**Answer:** Use Site-to-Site VPN for encrypted connectivity or Direct
Connect for dedicated private connectivity, often with VPN backup.
Connect through a Transit Gateway or carefully designed VGW
architecture, control routes and CIDRs, segment networks, and monitor
connection and flow logs.

------------------------------------------------------------------------

# Part 4 --- Fast facts to memorise

  -----------------------------------------------------------------------
  Interview prompt                    Short, accurate response
  ----------------------------------- -----------------------------------
  Stateful firewall?                  Security Group

  Stateless subnet firewall?          Network ACL

  Private IPv4 outbound internet?     NAT Gateway (or NAT instance, where
                                      deliberately chosen)

  Private S3 access?                  S3 Gateway VPC Endpoint

  Private access to many AWS APIs?    Interface VPC Endpoint /
                                      PrivateLink

  VPC-to-VPC hub?                     Transit Gateway

  Layer 7 load balancer?              ALB

  Layer 4 load balancer?              NLB

  EC2 fleet replacement/scaling?      Auto Scaling Group

  Reproducible EC2 image?             AMI

  EC2 launch configuration template?  Launch Template

  Object storage?                     S3

  Block storage?                      EBS

  Shared Linux file storage?          EFS

  Managed relational DB?              RDS / Aurora

  Managed key-value/document DB?      DynamoDB

  Encryption key management?          KMS

  Rotatable application secrets?      Secrets Manager

  Hierarchical configuration          Systems Manager Parameter Store
  parameters?                         

  AWS API audit trail?                CloudTrail

  Metrics/logs/alarms?                CloudWatch

  Network flow metadata?              VPC Flow Logs

  Temporary AWS credentials?          STS

  EKS pod AWS identity?               IRSA or EKS Pod Identity
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Part 5 --- Interview answer checklist

Before you finish any architecture answer, cover these points:

-   **Requirements:** traffic, latency, availability, compliance,
    RTO/RPO, and budget.
-   **Network:** VPC CIDRs, AZs, subnet tiers, routing, ingress/egress,
    DNS, and endpoints.
-   **Identity:** human access, workload identity, trust relationships,
    and least privilege.
-   **Data:** storage choice, encryption, backup, restore, replication,
    and consistency.
-   **Resilience:** health checks, autoscaling, failure domains,
    retries, and graceful degradation.
-   **Security:** network segmentation, secrets, KMS, patching, image
    controls, and audit.
-   **Operations:** metrics, logs, traces, alerts, deployment strategy,
    runbooks, and ownership.
-   **Cost:** sizing, commitments, Spot, storage lifecycle, data
    transfer, and idle resources.
-   **Trade-offs:** explain why you selected the design and what you
    deliberately did not choose.

**Final revision target:** Be able to explain every two-line note in
your own words, answer the questions without reading, and draw the
highly available architecture on a whiteboard.
