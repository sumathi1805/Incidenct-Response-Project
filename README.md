# Automated EC2 Quarantine and Incident Response with AWS GuardDuty and Systems Manager in secure VPC environment
### This project implements an automated cloud threat response framework in AWS to detect, isolate, and alert on compromised EC2 instances in real time.
Amazon GuardDuty continuously monitors AWS accounts and workloads for malicious or unauthorized activities. When a threat is detected, it generates a finding, which triggers an Amazon EventBridge rule. The rule invokes an AWS Systems Manager (SSM) Automation document that quarantines the affected EC2 instance by attaching a restricted security group, effectively isolating it from the network.
## Services 
  * VPC (Virtual Private Cloud)
  * EC2 (Elastic Compute Cloud)
  * S3 (Simple Storage Service)
  * VPC Endpoints
  * IAM Role
  * SSM Automation (Systems Manager)
  * AWS EventBridge
  * GuardDuty
  * SNS (Simple Notification Service)
  * ELB (Elastic Load Balancer)   --------->(optional)
  * ASG (Auto Scaling Group)      --------->(optional)

![incident-Response-Project](https://github.com/user-attachments/assets/360c802a-df60-488a-8beb-3c96f3ce238b)

# Description
## 1. Virtual Private Cloud
The Amazon VPC serves as the secure foundation of the project, providing an isolated network environment for all deployed AWS resources. It is designed with both public and private subnets to maintain network segmentation and security. The public subnet allows limited access to internet-facing resources, while the private subnet houses sensitive instances such as application servers, which cannot be accessed directly from the internet. Network routing, security groups, and network ACLs within the VPC are configured to tightly control communication between subnets and other AWS services.
## 2. EC2
#### =======> Bastion Host:  
The Bastion Host is deployed in the public subnet and acts as a secure entry point for system administrators. Instead of directly accessing EC2 instances in the private subnet, administrators first connect to the Bastion Host using SSH, and from there, they can securely reach private instances. This approach significantly reduces the attack surface and ensures that administrative access is tightly monitored and restricted. 
#### =======> Appserver:
The EC2 instances in the private subnet run the main application or workload. These instances are isolated from public internet access to minimize the risk of intrusion. They communicate with AWS service S3 through VPC Endpoints, ensuring all traffic stays within the AWS private network. In case any instance is identified as compromised, it will be automatically quarantined using an SSM automation workflow.
## 3. S3
Amazon S3 is used to securely store the application data which is fetched to EC2 instance(Appserver).Through VPC Endpoints, S3 is accessed privately without routing traffic over the internet, maintaining compliance and data confidentiality.
> **Bucket Policy:**
> ```json
> {
>     "Version": "2012-10-17",
>     "Statement": [
>         {
>             "Sid": "AllowVPCEndpointOnly",
>             "Effect": "Allow",
>             "Principal": "*",
>             "Action": [
>                 "s3:GetObject",
>                 "s3:ListBucket"
>             ],
>             "Resource": [
>                 "arn:aws:s3:::bucket-name",
>                 "arn:aws:s3:::bucket-name/*"
>             ],
>             "Condition": {
>                 "StringEquals": {
>                     "aws:SourceVpce": "vpce-3456789"
>                 }
>                 
>             }
>         }
>     ]
> }
> ```

## 4. VPC Endpoints
VPC Endpoints provide private connectivity between the VPC and supported AWS services like S3, SSM, SSMmessages and EC2messages . This setup ensures that all traffic between your EC2 instances and these services stays within the AWS network.By removing dependence on public internet routes, VPC Endpoints enhance both security and performance.
**(_used default endpoint policy_)**
## 5. SSM Automation 
SSM Automation executes the response playbook when invoked by EventBridge. The automation document (YAML format) named as **_Guardduty-ec2-Quarantine_** that  removes all existing security groups from the compromised instance and attaches a special quarantine security group that blocks all inbound  except **_bastion host SG_** which is for only allow administrator access and outbound traffic. It can also send notifications, capture instance metadata, and optionally run further diagnostic steps. This ensures the threat is contained immediately while maintaining full audit visibility.
## 6. AWS EventBridge
Amazon EventBridge acts as the event-driven automation layer. It receives GuardDuty findings and evaluates them against predefined event patterns. When a finding matches—for example, a threat involving an EC2 instance—EventBridge triggers an AWS Systems Manager (SSM) Automation document **(_Guardduty-ec2-Quarantine_)**. This integration enables real-time incident response without manual intervention, allowing the system to automatically isolate the affected instance.
> **The Event Pattern used to filter EC2 findings is:**
> 
> ```json
> {
>   "source": ["aws.guardduty"],
>   "detail-type": ["GuardDuty Finding"],
>   "detail": {
>     "resource": {
>       "instanceDetails": {
>         "instanceId": [{
>           "exists": true
>         }]
>       }
>     }
>   }
> }
> ```

 * When selecting input parameters,specify security group, IAM role and instance details which fetched to SSM  automation document  for quarantine instance.
 * **_quarantine-sg_**  ------> Only deny all inbound and outbound traffic except bastion host server which is only aloow for administrator access.
 * **_SSM Automation role_** ---> Look json file above.
 * **_Input Parameters : input path_**
     * > {
       >  "instanceId": "$.detail.resource.instanceDetails.instanceId"
       > }

  * **_Input Parameters : input template_**
    

> This is the JSON structure passed by EventBridge to the SSM Automation Document. It maps the dynamic `instanceId` extracted from the GuardDuty finding to the corresponding parameters in the runbook.
> 
> ```json
> {
>     "InstanceId": [
>         "<instanceId>"
>     ],
>     "QuarantineSecurityGroupId": [
>         "sg-quarantine-id"
>     ],
>     "AutomationAssumeRole": [
>         "arn:aws:iam::123456789012:role/SSMAutomationRole"
>     ],
>     "SnsTopicArn": [
>         "arn:aws:sns:us-east-1:123456789012:GuardDutyAlertTopic"
>     ]
> }
> ```
## 7. AWS GuardDuty
Amazon GuardDuty is the core security monitoring service in this project. It continuously analyzes AWS CloudTrail logs, VPC Flow Logs, and DNS logs to identify unusual or potentially malicious activity within the environment. When GuardDuty detects a suspicious behavior—such as an EC2 instance making outbound connections to a known malicious IP—it generates a security finding. These findings are sent as structured events to Amazon EventBridge for automated processing.
## 8. SNS
Amazon SNS provides real-time notifications whenever an automation workflow is triggered. When an EC2 instance **_(Appserver)_** is quarantined by the SSM document, SNS sends alerts to the security team via email.

## Key Features

* Automated threat detection using GuardDuty
* Event-driven incident response using EventBridge
* Automatic EC2 isolation using SSM Automation
* Secure architecture with private subnets and VPC endpoints
* Real-time notifications using SNS

## Use Case

This solution helps organizations automatically respond to security threats by isolating compromised EC2 instances, reducing response time, and minimizing potential damage without manual intervention.

## Challenges & Learnings
### Challenges

- Configuring IAM permissions for SSM Automation to modify EC2 security groups
- Creating accurate EventBridge rules to filter EC2-related GuardDuty findings
- Ensuring isolation without blocking administrative access

### Learnings

- Gained hands-on experience with automated incident response in AWS
- Learned integration between GuardDuty, EventBridge, and SSM
- Improved understanding of secure VPC architecture and network isolation

## Outcome

This project demonstrates how to build an automated, scalable, and secure incident response system in AWS that detects threats and responds in real time without manual intervention.







