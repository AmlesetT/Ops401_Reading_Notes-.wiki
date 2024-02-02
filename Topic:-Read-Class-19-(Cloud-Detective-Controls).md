Welcome to the Ops401_Reading_Notes- wiki!

Topic: Read Class 19 (Cloud Detective Controls)

This topic matters because utilizing different systems that include various security features such as logging, monitoring, and analyzing cloud data offer critical information for preventing security attacks in a resource-preserving and efficient manner.

What is Amazon GuardDuty?:

(1) What are some of the IoCs that GuardDuty can detect?
> The Indicators of Compromise (IoCs) that GuardDuty can detect include: use of "threat intelligence feeds to check for malicious IP addresses and domains, use of identifying unauthorized or unrecognized behavior/patterns from services within AWS environment, escalation of privileges, use of exposed credentials, or communication with malicious IP addresses, domains, and presence of malware on your Amazon EC2 instances and container workloads" (from What is Amazon GuardDuty?).

(2) What are some of the data sources which GuardDuty can use?
> Some of the data sources which GuardDuty can use are: "AWS CloudTrail management events, AWS CloudTrail event logs, VPC flow logs (from Amazon EC2 instances), and DNS logs." Additionally, GuardDuty can process information from sources such as: "Kubernetes audit logs, RDS login activity, S3 logs, EBS volumes, Runtime monitoring, and Lambda network activity logs" (from What is Amazon GuardDuty?).

(3) How does GuardDuty use access behavior to spot potential malicious activity?
> GuardDuty uses access behavior to spot potential malicious activity by identifying differences in usage, for example "unauthorized infrastructure deployments, like instances deployed in a Region that hasn't been used before, or unusual API calls like a password policy change to reduce password strength" (from What is Amazon GuardDuty?).


Source Title: What is Amazon GuardDuty?
Source Link: https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html 

## Things I want to know more about
Between CloudWatch and GuardDuty, which service is more sensitive to security threats?
Is GuardDuty likely to produce false threat triggers, and if so, how often?