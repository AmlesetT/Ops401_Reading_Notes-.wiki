Welcome to the Ops401_Reading_Notes- wiki!

Topic: Read Class 16 (Cloud Identity and Access Management (IAM) with AWS)

This topic is important because it shows other companies the mistakes that were made and how to prevent those from occurring.

Lessons Learned from the Capital One Data Breach (PDF):

(1) What were the three commands used for the attack?
> The 3 commands used for the attack included: get credentials (****-WAF-Role account; IAM account), list buckets (S3 buckets), and download files (using the *****-WAF-Role account to download files).

(2) What misconfiguration of AWS components allowed the attacker to access sensitive data?
> A misconfigured WAF (Web Application Firewall) component of an AWS EC2 instance is what allowed the attacker to access sensitive data.

(3) What are two of the AWS Governance practices that could have prevented such attack?
> Two of the AWS Governance practices that could have prevented such an attack include but are not limited to: (1) "Ensure each application, EC2 instance, or autoscaling group has its own IAM role. Do not share roles across unrelated applications. (2) Review all access paths and permissions from human identities or non-human identities (e.g., EC2 machine) to data storages (e.g., S3 buckets). Use Cloud Infrastructure Entitlement Management (CIEM) solutions to automate the detection of over-privileged identities and over-exposed data" (from Lessons Learned from the Capital One Data Breach (PDF)).


Source Title: Lessons Learned from the Capital One Data Breach (PDF)
Source Link: https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf 

## Things I want to know more about
When using programs like CIEM that automate the detection of over-privileged identities, couldn't an individual hack this to make the system believe they are someone else and thus gain more privilege/access to the system?