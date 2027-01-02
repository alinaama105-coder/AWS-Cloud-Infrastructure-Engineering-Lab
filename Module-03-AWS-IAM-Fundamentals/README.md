# Module 03: AWS Identity and Access Management (IAM) Fundamentals

<img src="03-Technical-Tables/01-lab-configuration-professional.webp" alt="Lab configuration: personal AWS account, global IAM console, London CLI Region, PowerShell, seven exercises and nine evidence screenshots" width="80%">

[Back to portfolio](../README.md)

## 1. Project overview

Building on the previous infrastructure modules, I assessed the identity and security baseline of my personal AWS account. The exercise focused on understanding existing identities, evaluating the scope of an AWS-managed EC2 read-only policy, securing root sign-in with multi-factor authentication (MFA), and verifying the active command-line identity.

This is a personal cloud engineering lab, not an employer or production environment. The inventory and policy exercises were observational; registering a virtual MFA device was the security configuration change. No IAM users, groups, customer-managed policies or custom roles were created, and no workload infrastructure was deployed.

## 2. Learning objectives

- Distinguish authentication (identity verification) from authorisation (permission evaluation).
- Identify root credentials, IAM users, groups, roles and managed policies.
- Establish an account security baseline, including MFA and access-key status.
- Interpret IAM policy statements, effects, actions, resources and wildcards.
- Recognise the difference between a read-only policy and effective least-privilege permissions.
- Verify the active AWS identity and CLI configuration in Windows PowerShell.

## 3. Technical fundamentals: what I learned

<img src="03-Technical-Tables/02-identity-model-professional.webp" alt="Identity model: root user, IAM user, group, role, IAM policy and MFA" width="80%">

IAM is a global AWS service. Its identities and permissions are not confined to the London Region shown in my CLI configuration. Authentication establishes who is making a request; authorisation determines what that identity is allowed to do. A role's trust policy controls which principals can assume it, while its permissions determine what the assumed role can do.

## 4. Lab environment and approach

I used my personal AWS Management Console and AWS CLI v2 in Windows PowerShell 5.1. I reviewed the account before making a change, examined the policy using both the console summary and JSON views, registered MFA for root sign-in, and then checked the CLI identity. All results are specific to the lab at the time of capture.

## 5. Practical implementation: AWS Management Console

### Step 1: Establish the IAM account baseline

**What and why:** An initial inventory reveals existing identities and priorities for securing the account.

**Implementation:** Opened the global IAM dashboard and reviewed the security recommendations and identity inventory.

![Console evidence 01: IAM security baseline](01-AWS-Console/01-iam-security-baseline.webp)

*Evidence C01: Annotated account security recommendations and IAM resource counts before MFA enrolment.*

**Result:** The dashboard reported zero IAM users, zero user groups, three roles, zero customer-managed policies and zero identity providers. It recommended adding root MFA and confirmed that the root user had no active access keys. Zero customer-managed policies does not mean that AWS-managed policies are unavailable.

### Step 2: Inspect the IAM user inventory

**What and why:** IAM users are distinct identities in an account. When they hold long-term credentials, those credentials require careful management.

![Console evidence 02: IAM user inventory](01-AWS-Console/02-iam-user-inventory.webp)

*Evidence C02: IAM user list with no existing users.*

**Result:** No IAM users were listed. The root user is separate from the IAM user inventory. I did not create an additional user. Temporary credentials through federation or roles are preferred for routine human access [1].

### Step 3: Inspect the IAM group inventory

**What and why:** IAM groups simplify management of common permissions for multiple IAM users.

![Console evidence 03: IAM group inventory](01-AWS-Console/03-iam-group-inventory.webp)

*Evidence C03: IAM user group inventory showing no existing groups.*

**Result:** No IAM user groups were configured. Groups can carry permissions for member IAM users, but cannot be assumed as roles and do not themselves have sign-in credentials. Group creation and permission assignment are reserved for the next practical module.

### Step 4: Identify existing service-linked roles

**What and why:** AWS services sometimes need IAM roles to act on an account's behalf. Service-linked roles are associated with a particular service.

![Console evidence 04: Service-linked roles](01-AWS-Console/04-service-linked-role-inventory.webp)

*Evidence C04: Existing service-linked roles and their trusted AWS services.*

**Result:** The three listed roles related to Resource Explorer, AWS Support and Trusted Advisor. Their trusted entities were AWS services. I inspected the inventory only, without changing their permissions or trust relationships. This is not evidence of a custom role deployment or assumed-role test.

### Step 5: Evaluate the AWS-managed EC2 read-only policy

**What and why:** A support or monitoring engineer might need visibility into compute infrastructure without permission to modify it. An AWS-managed policy provides a starting point for that use case.

**Implementation:** Filtered the policy catalogue for `AmazonEC2ReadOnlyAccess` and opened its permission summary.

![Console evidence 05: Managed policy search](01-AWS-Console/05-managed-policy-discovery.webp)

*Evidence C05: AWS-managed EC2 read-only policy identified; the list showed it was not in use.*

![Console evidence 06: Managed policy permissions summary](01-AWS-Console/06-managed-policy-permissions-summary.webp)

*Evidence C06: Summary shows access to EC2, Auto Scaling, CloudWatch and both load balancer categories.*

**Implementation:** Switched from Summary to JSON to examine the actual actions and resource scope.

![Console evidence 07: IAM policy JSON](01-AWS-Console/07-managed-policy-json.webp)

*Evidence C07: Annotated JSON showing four Allow statements and their action and resource elements.*

Representative statement from the inspected policy [2]:

```json
{
  "Effect": "Allow",
  "Action": [
    "ec2:Describe*",
    "ec2:GetSecurityGroupsForVpc"
  ],
  "Resource": "*"
}
```

<img src="03-Technical-Tables/03-policy-assessment-professional.webp" alt="Policy assessment: allowed EC2 discovery, load balancer discovery, metrics and Auto Scaling discovery; EC2 modification is not granted; resource wildcard covers all applicable resources" width="80%">

**Result:** The policy allows the specified read/list operations for EC2, Elastic Load Balancing, CloudWatch and Auto Scaling. It does not grant actions such as `ec2:RunInstances`, `ec2:TerminateInstances` or security-group modification. The `Resource: "*"` wildcard is broad, and the action prefix `Describe*` covers matching actions. The policy is suitable for understanding the distinction between read and write permissions, but it is not automatically the minimum permission set for every job. Other applicable permissions and explicit denies affect effective access.

**Validation boundary:** These conclusions come from policy inspection, not live allowed/denied tests. The policy was not attached to an identity in this module.

### Step 6: Register root multi-factor authentication

**What and why:** The root user has extensive privileges. Adding another authentication factor reduces the risk that the password alone can be used to sign in.

**Implementation:** Selected a virtual authenticator application, completed the enrolment and reviewed the security credentials page. The enrolment QR code, authentication codes and secret are excluded from public evidence.

![Console evidence 08: Root MFA registration result](01-AWS-Console/08-root-mfa-registration-result.webp)

*Evidence C08: MFA registration success, one virtual device listed and zero root access keys.*

**Result:** AWS confirmed that a virtual MFA device was assigned to the root user. This demonstrates registration, not a subsequent independent MFA sign-in test or ongoing security attestation. Phishing-resistant passkeys or security keys are preferable where practical [1].

## 6. Practical implementation: AWS CLI and PowerShell

### Step 7: Verify the active identity and configuration

**What and why:** Before administering cloud infrastructure, an engineer should verify which credentials and account the CLI is using, rather than assuming the selected console identity is also the CLI identity.

**Commands:**

```powershell
aws login
aws --version
aws sts get-caller-identity
aws configure list
```

![CLI evidence 01: Authenticated identity and CLI configuration](02-AWS-CLI-PowerShell/01-authenticated-identity-verification.webp)

*Evidence P01: Successful browser-based login, CLI version, caller identity, and configuration source. Authentication URL, account identifiers and credential values are masked.*

<img src="03-Technical-Tables/04-cli-verification-professional.webp" alt="CLI results: AWS CLI 2.44.8, Windows PowerShell 5.1, browser-based login, root identity, region eu-west-2 and login-sourced credentials" width="80%">

**Result:** The login completed successfully and the CLI reported version 2.44.8. AWS STS returned the current caller's `UserId`, `Account` and `Arn`. The ARN identified the root user; `aws configure list` showed credentials sourced from login and the configured Region `eu-west-2`. The identity check does not prove that an identity has permission to perform any particular infrastructure action [3].

**Lesson:** Root credentials were used in this initial account-security lab. That is not a recommended routine administration workflow. Future configuration exercises should use an appropriate non-root identity, narrowly scoped permissions and temporary credentials [1].

## 7. Security, cost and evidence considerations

- This was a personal AWS lab; all findings are limited to the observed account configuration.
- The published screenshots retain the original annotations. Personal account identifiers, email, MFA device identifier, sign-in URL and displayed credential fragments are permanently masked. The enrolment QR code is omitted, and the CLI evidence is cropped to the terminal.
- MFA registration changes the account authentication configuration. The inventory and CLI verification commands do not create or modify workload infrastructure.
- IAM identities, IAM policy inspection and virtual MFA do not themselves provision chargeable workload infrastructure. Check pricing before using other services.
- Maintain secure root recovery mechanisms, avoid long-term root access keys and use a separate least-privilege identity for everyday tasks.
- No user, group, custom role, policy attachment or live permission test was performed. These are the next practical exercises rather than claimed results.

## 8. Results and skills acquired

**Conclusion:** I completed all seven exercises in Module 03. The nine authentic, redacted screenshots demonstrate baseline identity discovery, AWS-managed policy analysis, successful virtual MFA registration and CLI identity verification. The module establishes the foundation for practical IAM administration, where appropriately scoped identities and permissions can be configured and tested.

## 9. Further reading

1. [AWS IAM: Security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
2. [AWS managed policy reference: AmazonEC2ReadOnlyAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonEC2ReadOnlyAccess.html)
3. [AWS CLI: STS get-caller-identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html)

---
[Back to portfolio](../README.md)
