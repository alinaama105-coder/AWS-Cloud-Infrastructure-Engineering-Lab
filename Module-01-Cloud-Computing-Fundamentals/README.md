# Module 01 — Cloud Computing Fundamentals

<img src="04-Handwritten-Tables/01-lab-configuration.webp" alt="lab configuration — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Lab detail | Configuration |
| --- | --- |
| Level | Beginner — cloud computing fundamentals |
| AWS environment | Personal AWS account |
| Primary Region | Europe (London), `eu-west-2` |
| Tools | AWS Management Console, Windows 11, Windows PowerShell 5.1, AWS CLI v2.44.8 |
| Scope | Console exploration and read-only cloud resource discovery |
| Evidence | 16 authentic screenshots |
| Status | Introductory learning and practical exercises completed |

</details>

[Back to portfolio](../README.md)

## 1. Project overview

This lab establishes the foundation for administering AWS infrastructure. I explored the AWS console, selected a geographical Region, examined Amazon EC2 resource inventory, compared virtual server specifications and pricing, then reproduced the relevant discovery tasks using the AWS Command Line Interface (CLI) inside PowerShell.

As a beginner, my objective was to understand the AWS environment and learn basic discovery commands before deploying resources.

## 2. Learning objectives

- Understand the basic purpose of cloud computing and Amazon EC2.
- Navigate the AWS console and select a Region.
- Identify basic EC2 instance specifications and compare displayed hourly prices.
- Install and verify AWS CLI v2 on Windows.
- Authenticate to AWS and verify the active identity.
- Discover Regions and EC2 resources programmatically.
- Interpret JSON responses and use JMESPath to extract information into readable tables.

## 3. Technical fundamentals — what I learned

Before working with AWS, I wanted to understand the basic concepts behind the tasks in this lab.

<img src="04-Handwritten-Tables/02-technical-fundamentals.webp" alt="technical fundamentals — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Concept | What I learned from the exercise |
| --- | --- |
| Cloud computing | AWS provides computing resources without requiring me to buy a physical server. |
| AWS Region | I selected London (`eu-west-2`) as the geographical location for my learning environment. |
| Amazon EC2 | EC2 provides virtual servers in the cloud. I explored the service and its instance catalogue without launching a server. |
| Instance type | A configuration such as `t3.micro` specifies computing capacity. I identified its two vCPUs and 1 GiB of memory. |
| Cloud pricing | I compared the displayed Linux and Windows hourly rates and understood that cost depends on the selected resources. |
| AWS CLI | I installed the command-line tool and used it within PowerShell to retrieve information from AWS. |
| AWS account security | I verified the signed-in identity and learned that protecting account access is part of my responsibility as an AWS customer. |

</details>

These are introductory concepts. The following practical exercises show how I explored them using my own AWS learning account.

## 4. Lab environment and approach

The lab used a personal account through the browser and local Windows PowerShell. The console Region was set to London, and the CLI was configured to use the same Region. The AWS CLI is a separate executable invoked from PowerShell, not a native PowerShell cmdlet. Its commands communicate with AWS APIs.

No EC2 instance, storage volume, network or other new cloud infrastructure was deployed during the documented exercises. The account already contained default networking resources.

## 5. Practical implementation — AWS Management Console

### Step 1 — Access and familiarise with the AWS Console

**What and why:** The console is the browser-based interface for discovering services and administering an account. Understanding the dashboard and credit information helps establish the initial state of a learning account.

**Implementation:** Signed in to the AWS Management Console, opened Console Home and reviewed the service shortcuts and cost/usage widget.

![01 — AWS console home and free-plan credits](01-AWS-Console/01-aws-console-home.png)

*Evidence 01 — Initial console access, with USD 100 in credits displayed at capture.*

**Result:** Verified access to the personal AWS account. The widget showed credits and remaining plan time; this is evidence of the displayed account state, not a promise that every AWS resource is free.

### Step 2 — Select the London Region

**What and why:** A Region is a geographical AWS deployment area. Selecting the intended Region reduces the risk of unintentionally managing infrastructure elsewhere.

**Implementation:** Opened the Region selector and selected Europe (London), `eu-west-2`, instead of Stockholm.

![02 — AWS Region selector highlighting London](01-AWS-Console/02-aws-region-selection.png)

*Evidence 02 — London identified in the Region selector. The subsequent EC2 dashboard confirms the selection.*

**Result:** London was used as the principal Region for the lab. The change selected the console context; it did not migrate or create resources.

### Step 3 — Discover Amazon EC2 and inspect its dashboard

**What and why:** Amazon Elastic Compute Cloud (EC2) allows customers to provision virtual servers. The dashboard provides an overview of existing compute and related resources.

**Implementation:** Searched for EC2 using the console search bar and selected the service result.

![03 — EC2 discovered in console search](01-AWS-Console/03-ec2-service-discovery.png)

*Evidence 03 — Selecting EC2 from the search results.*

Opened the dashboard in London and inspected the regional resource counters and availability information.

![04 — EC2 dashboard and initial regional inventory](01-AWS-Console/04-ec2-resource-dashboard.png)

*Evidence 04 — Regional resource inventory before any deployment.*

<img src="04-Handwritten-Tables/03-ec2-resource-inventory.webp" alt="ec2 resource inventory — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Resource | Observed quantity |
| --- | ---: |
| EC2 instances | 0 |
| Running instances | 0 |
| EBS volumes | 0 |
| Key pairs | 0 |
| Security groups | 1 |
| Elastic IP addresses | 0 |
| Load balancers | 0 |
| Snapshots | 0 |
| Default VPC | Present |

</details>

**Result:** Established an initial baseline: no EC2 instances in the London Region, with default networking resources already present. The resource counts are a point-in-time regional observation.

### Step 4 — Explore EC2 instance types

**What and why:** An instance type specifies a virtual server's resource characteristics. Engineers choose different combinations of processor, memory, network and storage to suit workloads.

**Implementation:** Opened **Instance Types** from the EC2 navigation pane and inspected the catalogue.

![05 — EC2 instance types catalogue](01-AWS-Console/05-ec2-instance-types.png)

*Evidence 05 — Catalogue columns for CPU, architecture, memory, storage, networking and prices.*

**Result:** The console displayed 865 instance types at the time of capture. This catalogue demonstrated that AWS offers different configurations rather than a single standard virtual server.

### Step 5 — Inspect t3.micro specifications

**What and why:** T3 instances are general-purpose burstable compute instances; understanding a small instance's limits is useful before choosing a learning workload.

**Implementation:** Filtered the catalogue for `t3.micro`. Read the matching row, then selected the instance type to inspect details.

![06 — Filtered t3.micro specifications and pricing](01-AWS-Console/06-t3-micro-specifications-and-pricing.png)

*Evidence 06 — Filtered instance type, basic resource specifications and displayed hourly prices.*

![07 — Detailed t3.micro instance attributes](01-AWS-Console/07-t3-micro-instance-details.png)

*Evidence 07 — Instance family, supported root device, Nitro hypervisor and burstable performance.*

<img src="04-Handwritten-Tables/04-t3-micro-specifications.webp" alt="t3 micro specifications — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Specification | Observed value |
| --- | --- |
| Instance family / size | T3 / micro |
| vCPUs | 2 |
| Memory | 1 GiB |
| Architecture | x86_64 |
| Advertised network performance | Up to 5 Gbps |
| Supported root device | EBS |
| Local instance storage | Not listed |
| Hypervisor | Nitro |
| Burstable performance support | True |
| Free Tier eligibility | True, as displayed |

</details>

**Result:** Identified compute, memory, architecture and storage characteristics without launching an instance. Burstable performance does not imply unrestricted sustained CPU performance; network performance is also a maximum, not a guaranteed rate.

### Step 6 — Interpret basic EC2 pricing

**What and why:** On-demand compute cost depends on the instance type, Region and operating system. Pricing awareness helps avoid unnecessary spending.

**Implementation:** Compared the hourly Linux and Windows prices in Evidence 06.

<img src="04-Handwritten-Tables/05-ec2-pricing.webp" alt="ec2 pricing — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Operating system | Displayed on-demand hourly price (USD) |
| --- | ---: |
| Linux | $0.0118 |
| Windows | $0.021 |

</details>

**Result:** Windows had a higher displayed hourly compute rate. These prices reflect the lab observations and are not a current quote or total cost estimate. Storage, data transfer, public IPv4 addresses, additional CPU credits where applicable, and other services may contribute to charges. Eligibility and credits must be checked before deployment.

*Evidence: screenshot 06 above.*

## 6. Practical implementation — AWS CLI and PowerShell

### Step 7 — Diagnose the missing CLI and install AWS CLI v2

**What and why:** The AWS CLI lets administrators issue commands to AWS APIs from a terminal. Before using it, the executable must be installed and discoverable.

**Implementation:** The initial `aws --version` attempt in Command Prompt was not recognised. In PowerShell, I checked whether the command was available:

```powershell
Get-Command aws -ErrorAction SilentlyContinue
```

`Get-Command` looks for the executable or command. The error option suppresses a missing-command error; no output was returned. I then opened the AWS CLI v2 Windows setup wizard and installed the CLI.

![08 — Initial command check and AWS CLI installer](02-AWS-CLI-PowerShell/08-aws-cli-diagnostic-and-setup.png)

*Evidence 08 — PowerShell troubleshooting and AWS CLI setup wizard.*

**Result:** Diagnosed that PowerShell could not discover the CLI before installation.

### Step 8 — Verify the installation

**What and why:** A version check confirms that the executable is available and identifies the installed release.

**Command (standard syntax):**

```powershell
aws --version
```

![09 — AWS CLI version verification](02-AWS-CLI-PowerShell/09-aws-cli-version-verification.png)

*Evidence 09 — Successful CLI version output: AWS CLI 2.44.8, Python 3.14.10, Windows 11, AMD64.*

**Result:** The installed executable responded successfully. The screenshot contains a duplicated fragment in the entered command; the output confirms the version, and the code block shows the correct standard syntax.

### Step 9 — Configure the CLI Region and start browser-based authentication

**What and why:** AWS API operations require an authenticated context. The default Region determines where regional calls are directed when a Region is not specified. Browser-based CLI login obtains temporary credentials from the console sign-in flow.

**Command:**

```powershell
aws login
```

The CLI reported that no Region was configured and prompted for one. I selected `eu-west-2` to match the console.

![10 — AWS CLI initial Region prompt](02-AWS-CLI-PowerShell/10-aws-cli-region-configuration.png)

*Evidence 10 — Initial login prompt requesting an AWS Region. The completed London selection is shown in Evidence 12.*

The browser then displayed the successful credential-sharing confirmation.

![11 — Successful AWS browser authentication](02-AWS-CLI-PowerShell/11-aws-browser-authentication-success.png)

*Evidence 11 — Browser sign-in flow reported success.*

![12 — CLI profile update and optional AI integration declined](02-AWS-CLI-PowerShell/12-aws-cli-login-confirmation.png)

*Evidence 12 — London Region entered, default CLI profile updated, and optional AI coding-agent integration declined. Authentication URL and identity details are redacted.*

**Result:** The CLI default profile was associated with the personal AWS account. The actual lab used the account root identity during initial setup. This is recorded transparently, not recommended as an everyday administrative practice; future work should use an appropriate non-root identity and least-privilege permissions.

### Step 10 — Verify the authenticated AWS identity

**What and why:** AWS Security Token Service (STS) can identify the principal making API calls. Checking identity before operating on resources helps prevent work in the wrong account.

**Command:**

```powershell
aws sts get-caller-identity
```

![13 — STS identity verification with sensitive values masked](02-AWS-CLI-PowerShell/13-aws-cli-identity-verification.png)

*Evidence 13 — The response returned UserId, Account and Arn fields. Identifying values are redacted.*

**Result:** The authenticated identity was successfully returned. This confirms who the CLI was using, rather than proving that the principal had only read-only permissions. Root use was identified and must not become the routine operating model.

### Step 11 — Discover enabled AWS Regions

**What and why:** Region discovery helps administrators determine the regional scope available to an account. Querying the response is useful when a complete API object contains more fields than needed.

**Command:**

```powershell
aws ec2 describe-regions --query "Regions[*].RegionName" --output table
```

<img src="04-Handwritten-Tables/06-region-discovery-arguments.webp" alt="region discovery arguments — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Argument | Purpose |
| --- | --- |
| `describe-regions` | Retrieve Region information from EC2. |
| `--query "Regions[*].RegionName"` | Extract each Region name using JMESPath. |
| `--output table` | Display the extracted values as a readable table. |

</details>

![14 — AWS CLI Region discovery](02-AWS-CLI-PowerShell/14-aws-cli-region-discovery.png)

*Evidence 14 — Region codes returned in table format, including eu-west-2.*

**Result:** The account returned a list of 17 enabled Regions, including London. This was not a list of every AWS Region globally and did not enable additional Regions.

### Step 12 — Verify the regional EC2 inventory

**What and why:** Reading existing resources before infrastructure changes provides a baseline for the intended account and Region.

**Command:**

```powershell
aws ec2 describe-instances --region eu-west-2
```

![15 — EC2 inventory verification in London](02-AWS-CLI-PowerShell/15-aws-cli-ec2-inventory-verification.png)

*Evidence 15 — JSON output containing an empty Reservations array.*

**Result:**

```json
{
    "Reservations": []
}
```

No EC2 instances were returned in the London Region during the query. This agreed with the Management Console baseline in Evidence 04. The result does not establish that other Regions or unrelated AWS services contain no resources.

### Step 13 — Retrieve t3.micro specifications programmatically

**What and why:** Engineering workflows often need structured resource specifications rather than manually reading a console. The CLI can retrieve the same information through an API and select relevant fields for comparison.

**Command:**

```powershell
aws ec2 describe-instance-types --instance-types t3.micro --region eu-west-2 --query "InstanceTypes[*].{Type:InstanceType,vCPUs:VCpuInfo.DefaultVCpus,MemoryMiB:MemoryInfo.SizeInMiB}" --output table
```

<img src="04-Handwritten-Tables/07-instance-type-arguments.webp" alt="instance type arguments — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Argument | Purpose |
| --- | --- |
| `--instance-types t3.micro` | Limit the request to the selected instance type. |
| `--region eu-west-2` | Use the London regional context. |
| `--query` | Project the type, default vCPUs and memory into named fields. |
| `--output table` | Format the result for human review. |

</details>

![16 — t3.micro specifications retrieved through the AWS CLI](02-AWS-CLI-PowerShell/16-aws-cli-t3-micro-specification-verification.png)

*Evidence 16 — The CLI returned the t3.micro type, 2 vCPUs and 1024 MiB of memory.*

<img src="04-Handwritten-Tables/08-cli-console-comparison.webp" alt="cli console comparison — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Field | CLI result | Console comparison |
| --- | --- | --- |
| Type | t3.micro | Matches |
| vCPUs | 2 | Matches |
| Memory | 1024 MiB | Matches 1 GiB |

</details>

**Result:** The API and console evidence were consistent. The query retrieved specifications only; it did not specify an instance ID or launch an EC2 server.

## 7. Command reference

<img src="04-Handwritten-Tables/09-command-reference.webp" alt="command reference — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Command or operation | Function | Evidence |
| --- | --- | --- |
| `Get-Command aws -ErrorAction SilentlyContinue` | Local executable discovery | 08 |
| `aws --version` | Local version verification | 09 |
| `aws login` | Region selection and browser authentication | 10–12 |
| `aws sts get-caller-identity` | Identify authenticated principal | 13 |
| `aws ec2 describe-regions` with query and table format | Discover enabled Regions | 14 |
| `aws ec2 describe-instances --region eu-west-2` | Read regional inventory | 15 |
| `aws ec2 describe-instance-types` with filters and query | Retrieve instance specifications | 16 |

</details>

The last four AWS API operations are discovery/identity operations, not deployment commands. The login step changes the local profile and establishes temporary credentials; it is not itself a read-only AWS resource query.

## 8. Security and cost considerations

- Used a personal AWS account for the training exercise, not a client's AWS infrastructure.
- No cloud resources were launched. Console and CLI discovery still involve normal AWS authentication and network requests.
- Root credentials were used during the initial CLI sign-in, which is a security limitation of this lab. Before further hands-on AWS administration, use a suitable federated or non-root identity with temporary credentials, MFA and least-privilege permissions.
- MFA configuration, root logout and IAM policy setup were outside the verified activities in this module.
- The optional AI coding-agent integration was declined.
- The evidence has been cropped and identifying values, authentication URLs and account details redacted for publication. Never publish access keys, session tokens or credential caches.
- Use only networks and devices authorised for personal learning. Normal browsing and AWS API activity can still be logged or restricted by network administrators.
- Review the current plan, credits, pricing and cost controls before provisioning resources. No-cost deployment is not guaranteed.

## 9. Results and skills acquired

<img src="04-Handwritten-Tables/10-learning-outcomes.webp" alt="learning outcomes — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Learning outcome | Evidence |
| --- | --- |
| Console navigation and Region selection | 01–03 |
| EC2 inventory and instance type discovery | 04–05 |
| Instance sizing and price interpretation | 06–07 |
| Windows CLI troubleshooting and installation | 08–09 |
| CLI Region selection and browser-based login | 10–12 |
| Active identity validation | 13 |
| Read-only regional and resource discovery | 14–15 |
| JMESPath projection and structured output | 14, 16 |
| Cross-checking console and CLI observations | 04, 06, 15–16 |

</details>

## 10. Conclusion

Module 01 introduced me to cloud computing and basic AWS navigation and discovery. I explored the management console, interpreted EC2 resource and pricing information, installed the AWS CLI in Windows, authenticated, and verified regional and instance information programmatically.

All 16 screenshots document actual learning activity. No infrastructure was deployed. Account hardening, network design and EC2 provisioning are reserved for later practical modules.

## 11. Further reading

Official AWS documentation used for reference and further study:

- [AWS — Overview of Amazon Web Services (official whitepaper)](https://docs.aws.amazon.com/pdfs/whitepapers/latest/aws-overview/aws-overview.pdf)
- [Amazon EC2 User Guide — What is Amazon EC2?](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [AWS CLI v2 — Installing or updating the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

---
[Back to portfolio](../README.md)
