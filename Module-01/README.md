# Module 01 — Cloud Computing Fundamentals

**Date:** 26 December 2026  
**Level:** Beginner  
**Status:** Learning and practical activities completed  
**Environment:** Personal AWS account, Europe (London) — `eu-west-2`

## Project objective

Develop a foundational understanding of cloud computing and explore the AWS Management Console before deploying infrastructure. This module focuses on service discovery, regional navigation, virtual server specifications and basic cost awareness.

## Theory studied

- Cloud computing and the differences between traditional and cloud infrastructure.
- IaaS, PaaS and SaaS service models.
- Public, private and hybrid cloud deployment models.
- Scalability, elasticity, high availability, fault tolerance and disaster recovery.
- AWS shared responsibility model and pay-as-you-go pricing.
- Core AWS infrastructure services, including EC2, VPC, EBS, S3, RDS, IAM and CloudWatch.

The theory assessment was passed as reported by the learner. No numerical score was recorded.

## Practical learning

All six practical steps were completed through the AWS Management Console. The exercise was observational: no resources were launched or created.

### Step 1 — AWS Console familiarisation

**Purpose:** Understand how AWS provides access to cloud services and account information.

**Activity:** Signed in to the AWS Management Console, examined the Console Home dashboard and reviewed the free-plan credit information.

**Result:** Account access and console navigation were verified.

**Evidence:** `01-aws-console-home.png`

### Step 2 — London region selection

**Purpose:** Understand that AWS resources are managed in geographical regions.

**Activity:** Opened the region selector and chose Europe (London), `eu-west-2`, instead of Stockholm.

**Result:** The London region was subsequently confirmed in the EC2 console.

**Evidence:** `02-aws-region-selection.png`

### Step 3 — EC2 service discovery and dashboard exploration

**Purpose:** Understand how AWS presents virtual servers and related infrastructure resources.

**Activity:** Located Amazon EC2 through the AWS search bar and opened its management dashboard. Reviewed the resource inventory.

**Result:** Verified the initial resource state in the London region.

| Resource | Observed quantity |
|---|---:|
| EC2 instances | 0 |
| Running instances | 0 |
| EBS volumes | 0 |
| Key pairs | 0 |
| Security groups | 1 |
| Elastic IP addresses | 0 |
| Load balancers | 0 |
| Snapshots | 0 |
| Default VPC | Present |

**Evidence:** `03-ec2-service-discovery.png`, `04-ec2-resource-dashboard.png`

### Step 4 — Instance types exploration

**Purpose:** Understand that cloud virtual servers are available with different computing capacities and resource specifications.

**Activity:** Opened EC2 Instance Types and examined the available server configurations, including vCPUs, memory, CPU architecture, local storage, network performance and hourly pricing.

**Result:** The console displayed 865 instance types at the time of the exercise.

**Evidence:** `05-ec2-instance-types.png`

### Step 5 — t3.micro specifications

**Purpose:** Understand the specifications of a small virtual server suitable for evaluating lightweight learning workloads.

**Activity:** Filtered the instance types catalogue for `t3.micro`, selected the matching instance type and examined its detailed characteristics.

| Specification | Observed value |
|---|---|
| Instance family | T3 |
| Instance size | Micro |
| vCPUs | 2 |
| Memory | 1 GiB |
| Architecture | x86_64 |
| Network performance | Up to 5 Gbps |
| Local instance storage | Not listed |
| Supported root device | EBS |
| Hypervisor | Nitro |
| Burstable performance support | True |
| Free Tier eligibility | True (as displayed) |

**Result:** Identified and interpreted the basic specifications and characteristics of an EC2 instance without launching it.

**Evidence:** `06-t3-micro-specifications-and-pricing.png`, `07-t3-micro-instance-details.png`

### Step 6 — Basic EC2 pricing

**Purpose:** Understand the relationship between cloud computing capacity, operating system choice and operational cost.

**Activity:** Compared the London region on-demand hourly prices displayed for `t3.micro`.

| Operating system | Observed hourly price (USD) |
|---|---:|
| Linux | $0.0118 |
| Windows | $0.021 |

**Result:** Recognised that operating system choice and instance specifications influence computing cost. These were console-displayed prices on 26 December 2026, not a guarantee of future pricing or total costs. Storage, data transfer, other charges and applicable credits must be considered separately.

**Evidence:** `06-t3-micro-specifications-and-pricing.png`

## Evidence index

Seven genuine screenshots were captured during the practical session, organised and redacted for publication. The screenshot files are prepared separately and have not yet been uploaded to this repository.

## Outcome

Completed foundational theory and read-only AWS console exploration, identified EC2 resource types and interpreted a virtual server's specifications and basic pricing. No virtual server, storage volume or other infrastructure was deployed.

**Module 01 is complete.** Detailed EC2 configuration and deployment are reserved for a later module.
