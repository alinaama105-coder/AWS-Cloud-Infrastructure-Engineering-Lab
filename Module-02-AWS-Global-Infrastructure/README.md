# Module 02 — AWS Global Infrastructure and Resilience

<img src="04-Handwritten-Tables/01-lab-configuration.webp" alt="lab configuration — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Lab detail | Configuration |
| --- | --- |
| Level | Beginner — AWS infrastructure and resilience fundamentals |
| AWS environment | Personal AWS learning account |
| Primary Region | Europe (London), `eu-west-2` |
| Comparison Regions | Europe (Ireland), `eu-west-1`; Europe (Frankfurt), `eu-central-1` |
| Tools | AWS Management Console, AWS CLI v2 and Windows PowerShell 5.1 |
| Scope | Read-only infrastructure discovery, CLI verification and conceptual architecture exercises |
| Evidence | 20 live lab screenshots and 2 annotated conceptual architecture screenshots |
| Status | Complete — 16 practical and design exercises |

</details>

[Back to portfolio](../README.md)

## 1. Project overview

Building on Module 01, I explored how AWS infrastructure is organised geographically and how a virtual network spans Availability Zones within a Region. I used the AWS console to inspect the London Region and its existing default VPC, compared the findings with AWS CLI results in PowerShell, and considered how a web application could remain available during an Availability Zone failure or recover from a regional outage.

My objective as a beginner was to understand the infrastructure before provisioning workloads. The real lab was observational: I did not create any EC2 instances, load balancers, databases, VPCs or disaster recovery resources. The two architecture exercises are proposed designs, not deployed or tested systems.

## 2. Learning objectives

- Distinguish AWS Regions, Availability Zones (AZs), Local Zones and Wavelength Zones.
- Interpret AZ names, consistent AZ IDs, availability and opt-in status.
- Inspect resources across Regions and interpret incomplete inventory results.
- Understand the relationship between a regional VPC, zonal subnets, route tables and internet gateways.
- Compare EC2 instance offerings and verify subnet placement programmatically.
- Discover regional service availability using public Systems Manager parameters.
- Explain Multi-AZ high availability and Multi-Region disaster recovery, including ALB health checks, DNS failover, RTO and RPO.

## 3. Technical fundamentals — what I learned

<img src="04-Handwritten-Tables/02-technical-fundamentals.webp" alt="technical fundamentals — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Concept | What I learned from the exercise |
| --- | --- |
| Region | A geographical AWS deployment area; I used London and compared it with Ireland and Frankfurt. [1] |
| Availability Zone | A distinct fault-isolation location within a Region. Resources spread across multiple AZs can reduce dependence on a single location. [1, 12] |
| AZ ID | A consistent identifier for a physical AZ across AWS accounts. I compared the zone names and IDs in both the console and CLI. [2] |
| Local Zone / Wavelength Zone | Extensions of a Region that place selected services closer to users or telecommunications networks. They are not additional standard AZs. [1] |
| VPC and subnet | A VPC is a regional virtual network; a subnet belongs to one AZ. My existing VPC covered four London AZs. [4–5] |
| Route table / internet gateway | Route tables direct network traffic; an internet gateway enables a VPC to communicate with the internet when the necessary routing and addressing are present. [4–5] |
| High availability | Redundant application targets in multiple AZs can reduce interruption during an AZ failure. [12–13] |
| Disaster recovery | A separate recovery location and a documented recovery procedure can help restore service after a larger failure. [12, 15] |

</details>

## 4. Lab environment and approach

I used the London Region in the AWS Management Console and specified the Region explicitly in AWS CLI commands. I inspected existing default resources without modifying them. The console provided a visual view, while the CLI returned structured data that I could filter, sort and compare using JMESPath.

Displayed resource counts and availability results reflect the lab observations.

## 5. Practical implementation — AWS Management Console

### Step 1 — Identify London Availability Zones

**What and why:** Region and AZ selection determine where workloads run and which failure domains they depend on. [1–2]

**Implementation:** Opened the London EC2 dashboard and reviewed the listed AZ names and IDs.

![Console evidence 01 — London Availability Zone mapping](01-AWS-Console/01-london-availability-zone-mapping.webp)

*Evidence C01 — Regional EC2 dashboard and zone mapping.*

**Result:** Four standard AZs were listed: `eu-west-2a`, `eu-west-2b`, `eu-west-2c` and `eu-west-2d`. The EC2 dashboard showed zero instances and zero running instances in London at the time of capture.

### Step 2 — Explore AWS Global View

**What and why:** AWS Global View provides a cross-Region perspective of supported EC2 and VPC resources. [3]

**Implementation:** Opened Region Explorer in AWS Global View and reviewed the global resource summary.

![Console evidence 02 — Global resource summary](01-AWS-Console/02-global-resource-summary.webp)

*Evidence C02 — Global summary showing compute, storage, networking and security categories.*

**Result:** The displayed summary reported zero compute resources, zero storage resources, 391 networking resources and 34 security resources. An error banner was present, so these figures must be treated as partial observations, not a complete or authoritative account-wide inventory. Default networking resources can exist even if I have not launched an EC2 instance.

### Step 3 — Investigate the Global View error

**What and why:** An administrator needs to distinguish a failed inventory request from the absence of resources.

**Implementation:** Expanded the error banner to inspect the service and Region messages.

![Console evidence 03 — Outposts service subscription error](01-AWS-Console/03-outposts-service-subscription-error.webp)

*Evidence C03 — Outposts requests reported that the account access key required a service subscription.*

**Result:** The reported errors concerned Outposts across multiple Regions. I did not subscribe to Outposts or change account permissions. The message does not establish that the other services failed or that the account was compromised. I continued with the relevant London EC2 and VPC views and later verified the relevant resource data through the CLI.

### Step 4 — Compare AWS Regions and opt-in status

**What and why:** AWS Regions have different sets of AZs and zone extensions. Not every Region is enabled for a given account. [1]

**Implementation:** Opened **Regions and Zones** in AWS Global View and inspected Region codes, status and zone counts.

![Console evidence 04 — Regional infrastructure comparison](01-AWS-Console/04-regional-infrastructure-comparison.webp)

*Evidence C04 — Region list containing enabled-by-default and disabled Regions.*

**Result:** The console displayed 35 Region entries at capture. London, Ireland and Frankfurt were enabled by default. This count is not the number of Regions enabled in my account and is not a claim about the current total number of AWS Regions.

### Step 5 — Inspect London Region details and zone health

**What and why:** The detailed Region view separates standard AZs from zone extensions and identifies whether a zone requires opt-in. [1–2]

**Implementation:** Selected London from the Region list, clicked **View details**, and opened the Zones tab.

![Console evidence 05 — London Region selection](01-AWS-Console/05-london-region-selection.webp)

*Evidence C05 — London selected for detailed inspection.*

![Console evidence 06 — London zone health and status](01-AWS-Console/06-london-zone-health-and-status.webp)

*Evidence C06 — Four standard AZs and one Wavelength Zone.*

<img src="04-Handwritten-Tables/03-london-zone-mapping.webp" alt="london zone mapping — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Zone name | Zone ID | Type | Opt-in status |
| --- | --- | --- | --- |
| eu-west-2a | euw2-az2 | Availability Zone | Not required |
| eu-west-2b | euw2-az3 | Availability Zone | Not required |
| eu-west-2c | euw2-az1 | Availability Zone | Not required |
| eu-west-2d | euw2-az4 | Availability Zone | Not required |
| eu-west-2-wl2-man-wlz-1 | euw2-wl2-man-wlz1 | Wavelength Zone | Not opted in |

</details>

**Result:** The five zone entries were marked available; only four were standard AZs. Availability and opt-in are different fields: an available Wavelength Zone is not necessarily enabled for my account.

### Step 6 — Open the London VPC service

**What and why:** Opening the intended service in the correct Region helps avoid inspecting or managing resources in the wrong scope.

**Implementation:** Selected **Open Europe (London)** and chose VPC in the service console dialog.

![Console evidence 07 — VPC service selection](01-AWS-Console/07-vpc-service-selection.webp)

*Evidence C07 — Opening the VPC console in eu-west-2.*

**Result:** The VPC dashboard opened in the intended Region. This navigation did not create or modify resources.

### Step 7 — Establish the VPC resource baseline

**What and why:** Understanding the existing network inventory is important before designing or launching cloud workloads. [4–5]

**Implementation:** Opened the regional VPC dashboard and reviewed the resource counters.

![Console evidence 08 — VPC infrastructure inventory](01-AWS-Console/08-vpc-infrastructure-inventory.webp)

*Evidence C08 — Existing London network resources.*

<img src="04-Handwritten-Tables/04-vpc-resource-inventory.webp" alt="vpc resource inventory — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Resource | Observed quantity |
| --- | ---: |
| VPCs | 1 |
| Subnets | 4 |
| Route tables | 1 |
| Internet gateways | 1 |
| Network ACLs | 1 |
| Security groups | 1 |
| DHCP option sets | 1 |
| NAT gateways | 0 |
| VPC peering connections | 0 |
| VPC endpoints | 0 |

</details>

**Result:** Established that the London environment already contained default networking resources. I did not create a custom network in this module.

### Step 8 — Inspect subnet placement, CIDR ranges and routing

**What and why:** Subnet placement determines the AZ in which a network interface and its associated zonal resource can reside. Public subnet routing and IP assignment also affect potential internet connectivity. [4–5]

**Implementation:** Opened **Subnets** and inspected the subnet state, IPv4 CIDR blocks, AZs, available addresses, route table, network ACL and public IPv4 assignment settings.

![Console evidence 09 — London subnet discovery](01-AWS-Console/09-london-subnet-discovery.webp)

*Evidence C09 — Four existing subnets marked available.*

![Console evidence 10 — Subnet Availability Zone mapping](01-AWS-Console/10-subnet-availability-zone-mapping.webp)

*Evidence C10 — CIDR blocks, AZ identities and available IPv4 addresses.*

![Console evidence 11 — Subnet routing and security configuration](01-AWS-Console/11-subnet-routing-and-security-configuration.webp)

*Evidence C11 — Public internet access, shared route table and ACL, and automatic public IPv4 assignment.*

<img src="04-Handwritten-Tables/05-subnet-addressing.webp" alt="subnet addressing — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Availability Zone | Subnet IPv4 CIDR | Available IPv4 addresses |
| --- | --- | ---: |
| eu-west-2a | 172.31.16.0/20 | 4,091 |
| eu-west-2b | 172.31.32.0/20 | 4,091 |
| eu-west-2c | 172.31.0.0/20 | 4,091 |
| eu-west-2d | 172.31.48.0/20 | 4,091 |

</details>

**Result:** Each AZ contained one default public subnet. A /20 contains 4,096 IPv4 addresses; the observed usable count of 4,091 is consistent with five addresses reserved by AWS. [4] All four were configured to auto-assign public IPv4 addresses. This does not mean that every future instance will be reachable from the internet: addressing, routing, security groups, network ACLs and applicable public-access settings must all be considered.

### Step 9 — Inspect default VPC configuration and resource map

**What and why:** The VPC resource map helps visualise how a regional network connects subnets in multiple AZs to routing and external connectivity. [4–5]

**Implementation:** Opened **Your VPCs**, selected the existing VPC, reviewed its details and switched to the Resource map tab.

![Console evidence 12 — VPC configuration](01-AWS-Console/12-vpc-configuration.webp)

*Evidence C12 — One available VPC with an IPv4 address range of 172.31.0.0/16.*

![Console evidence 13 — VPC network attributes](01-AWS-Console/13-vpc-network-attributes.webp)

*Evidence C13 — Default VPC designation, main route table, main ACL and DHCP option set.*

![Console evidence 14 — Selected VPC details](01-AWS-Console/14-vpc-selected-details.webp)

*Evidence C14 — DNS hostnames and DNS resolution enabled; default tenancy and VPC network attributes.*

![Console evidence 15 — VPC resource map](01-AWS-Console/15-vpc-resource-map.webp)

*Evidence C15 — Four zonal subnets connected to a common route table and an internet gateway.*

**Result:** Confirmed a single default VPC with IPv4 range `172.31.0.0/16`, no IPv6 CIDR shown, DNS support enabled, four subnets, one main route table and one internet gateway. The network map confirms the existing network relationships, but does not demonstrate an application, load balancing or fault-tolerant workload.

## 6. Practical implementation — AWS CLI and PowerShell

### Step 10 — Verify London zone information through the AWS CLI

**What and why:** The CLI provides programmatic verification of console observations and includes zone identifiers, types and opt-in states. [6]

**Command:**

```powershell
aws ec2 describe-availability-zones --region eu-west-2 --all-availability-zones --query "AvailabilityZones[].{Zone:ZoneName,ID:ZoneId,Type:ZoneType,State:State,OptIn:OptInStatus}" --output table --no-cli-pager
```

<img src="04-Handwritten-Tables/06-cli-command-arguments.webp" alt="cli command arguments — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Argument | Purpose |
| --- | --- |
| `--region eu-west-2` | Query the London Region. |
| `--all-availability-zones` | Include zones regardless of the account opt-in status. |
| `--query` | Select and name the five relevant fields. |
| `--output table --no-cli-pager` | Show a readable table directly in the terminal. |

</details>

**Troubleshooting:** The initial attempt returned "Your session has expired." I reauthenticated and successfully repeated the query. An expired session is an authentication issue, not evidence that a Region is unavailable. [11]

![CLI evidence 01 — London availability zone verification](02-AWS-CLI-PowerShell/01-powershell-availability-zone-verification.webp)

*Evidence P01 — Successful read-only query after reauthentication.*

**Result:** The four standard AZs and the Wavelength Zone matched the console findings in Step 5.

### Step 11 — Compare London, Ireland and Frankfurt using PowerShell

**What and why:** Automating the same read-only query across multiple Regions makes comparisons reproducible without manually switching the console context.

**Command (clean version of the executed loop):**

```powershell
$Regions = @("eu-west-2", "eu-west-1", "eu-central-1")

foreach ($Region in $Regions) {
    Write-Host "`nREGION: $Region" -ForegroundColor Cyan
    aws ec2 describe-availability-zones --region $Region --all-availability-zones --query "AvailabilityZones[].{Zone:ZoneName,ID:ZoneId,Type:ZoneType,State:State,OptIn:OptInStatus}" --output table --no-cli-pager
}
```

![CLI evidence 02 — Multi-Region zone comparison](02-AWS-CLI-PowerShell/02-powershell-multi-region-comparison.png)

*Evidence P02 — The loop queried all three Regions. The input was pasted twice in the captured session; the command above is the clean equivalent.*

<img src="04-Handwritten-Tables/07-regional-zone-comparison.webp" alt="regional zone comparison — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Region | Standard AZs | Local Zones returned | Wavelength Zones returned |
| --- | ---: | ---: | ---: |
| London (eu-west-2) | 4 | 0 | 1 |
| Ireland (eu-west-1) | 3 | 0 | 0 |
| Frankfurt (eu-central-1) | 3 | 4 | 0 |

</details>

**Result:** The full terminal output confirmed that Frankfurt returned Local Zones for Athens, Hamburg, Istanbul and Warsaw, all not opted in. The screenshot shows the beginning of Frankfurt's output; the remaining Local Zone entries were present in the captured text output, not visible in this frame. All three Regions returned standard AZs with available state and no opt-in requirement.

### Step 12 — Compare EC2 instance offerings by Availability Zone

**What and why:** An instance type offered in one location is not necessarily offered in every location. Checking offerings before selecting deployment locations helps avoid incompatible design assumptions. [7]

**Command:**

```powershell
aws ec2 describe-instance-type-offerings --region eu-west-2 --location-type availability-zone --filters "Name=instance-type,Values=t3.micro,t3.small,t4g.micro" --query "sort_by(InstanceTypeOfferings,&Location)[].{Zone:Location,InstanceType:InstanceType}" --output table --no-cli-pager
```

![CLI evidence 03 — EC2 instance type offerings](02-AWS-CLI-PowerShell/03-powershell-ec2-instance-type-offerings.webp)

*Evidence P03 — Twelve zone/type offerings returned by the API.*

<img src="04-Handwritten-Tables/08-ec2-instance-offerings.webp" alt="ec2 instance offerings — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Instance type | eu-west-2a | eu-west-2b | eu-west-2c | eu-west-2d |
| --- | --- | --- | --- | --- |
| t3.micro | Offered | Offered | Offered | Offered |
| t3.small | Offered | Offered | Offered | Offered |
| t4g.micro | Offered | Offered | Offered | Offered |

</details>

**Result:** All three types were listed in all four London standard AZs. An offering is not a capacity reservation or an assurance that an immediate launch will succeed. No instance was launched.

### Step 13 — Verify subnet attributes and address availability

**What and why:** CLI output provides independent access to the same underlying subnet attributes visible in the console. Sorting by AZ helps compare network placement. [8]

**Command:**

```powershell
aws ec2 describe-subnets --region eu-west-2 --query "sort_by(Subnets,&AvailabilityZone)[].{Zone:AvailabilityZone,ZoneID:AvailabilityZoneId,CIDR:CidrBlock,AvailableIPs:AvailableIpAddressCount,Default:DefaultForAz,PublicIPv4:MapPublicIpOnLaunch,State:State}" --output table --no-cli-pager
```

![CLI evidence 04 — Subnet verification](02-AWS-CLI-PowerShell/04-powershell-subnet-verification.webp)

*Evidence P04 — Four subnet records sorted by zone.*

**Result:** The CLI returned the same four CIDR ranges, AZ IDs and 4,091 available addresses per subnet as the console. Each returned `Default=True`, `PublicIPv4=True` and state `available`. This cross-check confirmed the existing configuration.

### Step 14 — Discover regional AWS Systems Manager service availability

**What and why:** Public AWS Systems Manager Parameter Store metadata can help discover where a service is offered, supporting architecture planning without deploying that service. [9–10]

**Command:**

```powershell
aws ssm get-parameters-by-path --region eu-west-2 --path /aws/service/global-infrastructure/services/ssm/regions --query "sort(Parameters[].Value)" --output table --no-cli-pager
```

![CLI evidence 05 — SSM regional availability](02-AWS-CLI-PowerShell/05-powershell-ssm-regional-availability.png)

*Evidence P05 — Public regional service metadata returned by Parameter Store.*

**Result:** The response listed Regions associated with Systems Manager, including London, Ireland and Frankfurt. The query reads AWS-published metadata; it does not prove my account is opted in to every listed Region or authorised to use every Systems Manager feature there. It did not create or retrieve any personal application secrets.

## 7. Conceptual architecture exercises — resilience

### Step 15 — Design a Multi-AZ web application

**Scenario:** A company requires a website in London that continues operating if one AZ fails.

**Proposed design:** An Application Load Balancer (ALB) serves two EC2 web servers, one in `eu-west-2a` and one in `eu-west-2b`. Both AZs are enabled for the ALB, with registered application targets and relevant health checks. This uses the actual AZ availability and EC2 offering data discovered earlier in the lab. [12–13]

![Architecture evidence 01 — Annotated Multi-AZ scenario](03-Architecture-Diagrams/01-ai-assisted-multi-az-scenario-annotated.webp)

*Evidence A01 — AI-assisted conceptual exercise, annotated with the failed and surviving targets during the learning session.*

**My assessment:** If the instance in `eu-west-2a` fails and the instance in `eu-west-2b` remains healthy and reachable, the ALB should route requests to the healthy target in `eu-west-2b` after detecting the failure. This assumes sufficient surviving capacity and that application dependencies remain available.

**Lesson:** Deploying a single instance in a single AZ does not provide AZ-level resilience. An ALB is not a substitute for redundant healthy application targets and resilient dependencies. Real deployment would require appropriate security groups, application configuration, monitoring and verification.

**Status:** Conceptual design only. No ALB, EC2 web servers or failover test were deployed.

### Step 16 — Design a Multi-Region disaster recovery scenario

**Scenario:** A company's primary application and database operate in London, with a recovery environment in Ireland.

**Proposed design:** Maintain recovery application infrastructure in Ireland and replicate the database from London to Ireland. Use a Route 53 failover routing configuration to direct new DNS resolutions towards a healthy recovery endpoint when the primary endpoint becomes unhealthy. For supported AWS alias targets, health can be evaluated through the target; other endpoints may use separately configured health checks. [14–15]

![Architecture evidence 02 — Annotated disaster recovery scenario](03-Architecture-Diagrams/02-ai-assisted-disaster-recovery-scenario-annotated.webp)

*Evidence A02 — AI-assisted conceptual disaster recovery diagram annotated to show the intended recovery Region.*

<img src="04-Handwritten-Tables/09-disaster-recovery-assessment.webp" alt="disaster recovery assessment — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Question | My assessment |
| --- | --- |
| Which Region takes over? | Ireland, `eu-west-1`, assuming the recovery environment is ready. |
| Which service handles DNS failover? | Amazon Route 53, with primary and secondary failover records and appropriate health evaluation. |
| What is RTO? | Recovery Time Objective: the maximum acceptable duration of service interruption. |
| What is RPO? | Recovery Point Objective: the maximum acceptable data loss expressed as time. |

</details>

**Lesson:** Cross-Region data replication can involve a delay, meaning recent data may not have reached the recovery Region when the primary fails. Recovery time depends on failure detection, application readiness, database promotion where required, and DNS caching. A suitable TTL may reduce the DNS delay, but it does not guarantee immediate rerouting. Route 53 changes DNS responses; it does not promote a database, replicate data, or automatically make an application ready. A recovery procedure and testing are required. The business must determine acceptable RTO and RPO values before selecting a recovery strategy. [14–15]

**Status:** Conceptual design only. No application, database replication, Route 53 records or regional failover test were deployed. No actual recovery times or data-loss measurements were obtained.

## 8. Command reference

<img src="04-Handwritten-Tables/10-command-reference.webp" alt="command reference — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Command or operation | Function | Evidence |
| --- | --- | --- |
| `aws login` | Re-establish an expired CLI session when required | Step 10 troubleshooting |
| `aws ec2 describe-availability-zones` | Discover standard AZs and zone extensions | P01 |
| PowerShell `foreach` loop | Compare the same AWS query across Regions | P02 |
| `aws ec2 describe-instance-type-offerings` | Verify type offerings by AZ | P03 |
| `aws ec2 describe-subnets` | Read and compare subnet configuration | P04 |
| `aws ssm get-parameters-by-path` | Retrieve public regional service metadata | P05 |

</details>

The discovery commands do not create, modify or delete AWS infrastructure. The login operation establishes temporary local CLI authentication.

## 9. Security, cost and evidence considerations

- This lab used a personal AWS learning environment. Existing resources were inspected rather than newly provisioned.
- AWS account identifiers, account-specific resource identifiers and identifying details were masked in the published console evidence. Original screenshots remain separate from the published copies.
- The PowerShell screenshots document actual query output; the two AI-assisted conceptual diagrams are explicitly distinguished from deployment evidence.
- An available AZ, listed instance type or public service parameter is not a guarantee of capacity, permissions, cost eligibility or deployment success.
- The default public subnet settings were observed, not recommended as a production application architecture. Future designs should restrict external exposure and use appropriate network and identity controls.
- Before provisioning resources, review the AWS plan, available credits, pricing and permissions. Use temporary credentials and a suitable least-privilege non-root identity for routine administration.
- No EC2, ALB, database or DNS failover infrastructure was created for these exercises. No live resilience test or cost estimate was performed.

## 10. Results and skills acquired

<img src="04-Handwritten-Tables/11-learning-outcomes.webp" alt="learning outcomes — handwritten yellow table" width="80%">

<details>
<summary>View copyable text table</summary>

| Learning outcome | Evidence |
| --- | --- |
| Region and AZ identification; zone type and opt-in interpretation | C01, C04–C06, P01–P02 |
| Cross-Region inventory and error interpretation | C02–C03 |
| VPC resource discovery and network inventory | C07–C08 |
| Subnet CIDR, AZ mapping and public-address configuration | C09–C11, P04 |
| VPC details, DNS attributes and network relationships | C12–C15 |
| AWS CLI authentication troubleshooting and JMESPath output | P01–P05 |
| Multi-Region PowerShell automation | P02 |
| EC2 offering verification | P03 |
| Public service metadata discovery | P05 |
| Multi-AZ availability and ALB health-check reasoning | A01 |
| Multi-Region disaster recovery, Route 53, RTO and RPO | A02 |

</details>

**Conclusion:** I completed all 16 infrastructure discovery and conceptual design exercises in Module 02. The practical work strengthened my understanding of regional and zonal boundaries, existing VPC configuration, resource discovery using the AWS CLI, and the distinction between high availability and disaster recovery. The 22 screenshots support the learning outcomes, with 20 live observations and 2 labelled conceptual exercises. This establishes a foundation for later hands-on infrastructure configuration and deployment.

## 11. Technical references and further reading

Official AWS documentation supports the technical explanations. The screenshots and captured command output are the evidence of my actual lab activity.

1. [AWS Regions and Availability Zones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions-availability-zones.html)
2. [AWS — Availability Zone IDs](https://docs.aws.amazon.com/global-infrastructure/latest/regions/az-ids.html)
3. [Amazon EC2 — AWS Global View](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/global-view.html)
4. [Amazon VPC — Default VPC components](https://docs.aws.amazon.com/vpc/latest/userguide/default-vpc-components.html)
5. [Amazon VPC — How Amazon VPC works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html)
6. [AWS CLI — ec2 describe-availability-zones](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-availability-zones.html)
7. [AWS CLI — ec2 describe-instance-type-offerings](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instance-type-offerings.html)
8. [AWS CLI — ec2 describe-subnets](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-subnets.html)
9. [AWS Systems Manager — Public global infrastructure parameters](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-public-parameters-global-infrastructure.html)
10. [AWS CLI — ssm get-parameters-by-path](https://docs.aws.amazon.com/cli/latest/reference/ssm/get-parameters-by-path.html)
11. [AWS CLI — Login using console credentials](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)
12. [AWS Well-Architected Framework — Deploy workloads to multiple locations](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel10-bp01.html)
13. [Elastic Load Balancing — ALB target group health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
14. [Amazon Route 53 — Failover routing](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-failover.html) and [active-passive failover](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-types.html)
15. [AWS Well-Architected Framework — Define recovery objectives](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel13-bp01.html)

---
[Back to portfolio](../README.md)
