# Module 02 — AWS Global Infrastructure and Resilience

| Lab detail | Configuration |
| --- | --- |
| Start date | 28 December 2026 |
| Level | Beginner |
| Primary Region | Europe (London), `eu-west-2` |
| Tools | AWS Management Console, AWS CLI, Windows PowerShell |
| Scope | Read-only infrastructure discovery and conceptual resilience design |
| Status | In progress |

[Back to portfolio](../README.md)

## Objectives

- Identify Availability Zones, zone IDs, availability states and opt-in status.
- Compare regional infrastructure and zone types.
- Map existing VPC subnets to Availability Zones.
- Verify AWS infrastructure and EC2 instance offerings through the CLI.
- Design conceptual Multi-AZ and disaster recovery architectures.

## Progress

| Activity | Status |
| --- | --- |
| Console: London zone identifiers and health | Observed |
| Console: Global View and Outposts subscription error | Observed |
| Console: Regional infrastructure comparison | Observed |
| Console: VPC and subnet distribution | Observed |
| Console: VPC resource map | Pending |
| CLI: Zone, regional, instance offering and subnet verification | Pending |
| Regional service availability | Pending |
| Multi-AZ and disaster recovery design | Pending |

## AWS Console evidence — 28 December 2026

The following observations were obtained using my personal AWS account through read-only Console exploration. The screenshots are chronological; account details and resource identifiers are masked. No new infrastructure was deployed.

### Availability Zone mapping

| Availability Zone | AZ ID | Reported state |
| --- | --- | --- |
| eu-west-2a | euw2-az2 | Available |
| eu-west-2b | euw2-az3 | Available |
| eu-west-2c | euw2-az1 | Available |
| eu-west-2d | euw2-az4 | Available |

The AZ name and AZ ID are distinct identifiers. The London dashboard and Global View verified the same mapping.

### Global and regional discovery

| Region | Availability Zones | Local Zones | Wavelength Zones |
| --- | ---: | ---: | ---: |
| London | 4 | 0 | 1 |
| Ireland | 3 | 0 | 0 |
| Frankfurt | 3 | 4 | 0 |
| Paris | 3 | 0 | 2 |
| Stockholm | 3 | 2 | 0 |
| Northern Virginia | 6 | 15 | 0 |

The counts above are observations from the Console, not an assertion about future service coverage. London displayed a Wavelength Zone with a parent of eu-west-2c; its opt-in status was not opted in.

Global View reported an Outposts subscription requirement in 17 Regions. This was an account/service discovery limitation rather than evidence of a client network failure. No subscription or region settings were changed. Global inventory totals may be incomplete.

### VPC and subnet distribution

The London default VPC has IPv4 CIDR `172.31.0.0/16`, with four available default public subnets in four different AZs.

| Subnet IPv4 CIDR | Availability Zone | Zone ID | Available IPv4 addresses |
| --- | --- | --- | ---: |
| 172.31.0.0/20 | eu-west-2c | euw2-az1 | 4091 |
| 172.31.16.0/20 | eu-west-2a | euw2-az2 | 4091 |
| 172.31.32.0/20 | eu-west-2b | euw2-az3 | 4091 |
| 172.31.48.0/20 | eu-west-2d | euw2-az4 | 4091 |

All four subnets shared the same route table and network ACL, showed public internet access, and had automatic public IPv4 assignment enabled. The multi-zone network is a foundation for resilience, not proof of a deployed highly available application. No EC2 instances were launched.

### Screenshot walkthrough

#### Evidence 01

London EC2 dashboard: four AZ names and unique IDs; no EC2 instances in the London baseline.

![London EC2 dashboard: four AZ names and unique IDs; no EC2 instances in the London baseline.](01-AWS-Console/01-london-availability-zone-mapping.webp)

#### Evidence 02

Global View: 0 compute, 0 storage, 391 networking and 34 security resources shown; error means totals may be incomplete.

![Global View: 0 compute, 0 storage, 391 networking and 34 security resources shown; error means totals may be incomplete.](01-AWS-Console/02-global-resource-summary.webp)

#### Evidence 03

Expanded error: Outposts discovery returned a subscription requirement in 17 Regions; no subscription was activated.

![Expanded error: Outposts discovery returned a subscription requirement in 17 Regions; no subscription was activated.](01-AWS-Console/03-outposts-service-subscription-error.webp)

#### Evidence 04

Regional comparison: different AZ, Local Zone and Wavelength Zone counts.

![Regional comparison: different AZ, Local Zone and Wavelength Zone counts.](01-AWS-Console/04-regional-infrastructure-comparison.webp)

#### Evidence 05

London selected in Regions and Zones.

![London selected in Regions and Zones.](01-AWS-Console/05-london-region-selection.webp)

#### Evidence 06

London zone details: four standard AZs available and one available but not opted-in Wavelength Zone, parent eu-west-2c.

![London zone details: four standard AZs available and one available but not opted-in Wavelength Zone, parent eu-west-2c.](01-AWS-Console/06-london-zone-health-and-status.webp)

#### Evidence 07

Opened VPC console in the London Region.

![Opened VPC console in the London Region.](01-AWS-Console/07-vpc-service-selection.webp)

#### Evidence 08

London VPC dashboard: one VPC, four subnets, one route table, one internet gateway, one network ACL and one security group; zero NAT gateways.

![London VPC dashboard: one VPC, four subnets, one route table, one internet gateway, one network ACL and one security group; zero NAT gateways.](01-AWS-Console/08-vpc-infrastructure-inventory.webp)

#### Evidence 09

Four available subnets with non-overlapping /20 IPv4 CIDRs in one VPC.

![Four available subnets with non-overlapping /20 IPv4 CIDRs in one VPC.](01-AWS-Console/09-london-subnet-discovery.webp)

#### Evidence 10

Subnet-to-AZ mapping and 4,091 available IPv4 addresses per subnet.

![Subnet-to-AZ mapping and 4,091 available IPv4 addresses per subnet.](01-AWS-Console/10-subnet-availability-zone-mapping.webp)

#### Evidence 11

All four subnets are default public subnets, share a route table and network ACL, and auto-assign public IPv4 addresses.

![All four subnets are default public subnets, share a route table and network ACL, and auto-assign public IPv4 addresses.](01-AWS-Console/11-subnet-routing-and-security-configuration.webp)

#### Evidence 12

VPC state available; IPv4 CIDR 172.31.0.0/16.

![VPC state available; IPv4 CIDR 172.31.0.0/16.](01-AWS-Console/12-vpc-configuration.webp)

#### Evidence 13

VPC marked default; no IPv6 CIDR displayed; default tenancy.

![VPC marked default; no IPv6 CIDR displayed; default tenancy.](01-AWS-Console/13-vpc-network-attributes.webp)

## Evidence directories

- [AWS Console](01-AWS-Console/)
- [AWS CLI and PowerShell](02-AWS-CLI-PowerShell/)
- [Architecture diagrams](03-Architecture-Diagrams/)

This is a working module, not a completed lab report. 13 redacted Console screenshots are published. PowerShell verification, the VPC resource map and architecture design are still pending. No new cloud infrastructure has been deployed in the documented activities so far.
