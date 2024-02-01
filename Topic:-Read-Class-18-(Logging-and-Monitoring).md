Welcome to the Ops401_Reading_Notes- wiki!

Topic: Read Class 18 (Logging and Monitoring)

This topic is important because logging and monitoring cloud networks enables users to better understand, secure, and improve their cloud network environments.

Introduction to AWS CloudWatch:

(1) Explain CloudWatch Events to a non-technical friend.
> CloudWatch is like a club bouncer who is watching (monitoring) and tracking (logging), people's movements/actions (events) inside the club (within a cloud environment) who can flag certain issues (set alarms) as well as initiate other actions to take place (trigger other AWS services).

(2) What do CloudWatch Logs helps us achieve?
> CloudWatch logs can help users achieve access, monitoring, and storing of log files from various AWS services. Moreover, CloudWatch enables the user to centralize and streamline all of these logs from various AWS services under a single service which is also scalable. Due to this, it helps with efficiency and being able to troubleshoot problems in nearly real-time. From here, you can upload the log files into a processing or analyzing system for more information. For larger organizations and businesses this can be extremely beneficial as logging data is crucial for security, compliance, and performance. CloudWatch can also be provisioned without additional costs.

(3) What capabilities does CloudWatch Anomaly detection have?
> CloudWatch Anomaly detection is a metric that can be enabled in order to monitor systems and applications and analyzes them against statistical and machine learning algorithms to establish baselines and from there it can identify what is out of baseline/normal. It's essentially learning the metric's behavior and modeling baselines using past behavior data. From this data it can calculate expected values which generate an Anomaly Detection band with an upper and lower limit. Anything that falls outside of this band, would be considered an anomaly and thus enable you to create alarms to identify, monitor, and mediate these anomalies.


Source Title: Introduction to AWS CloudWatch
Source Link: https://www.citrusconsulting.com/introduction-to-aws-cloudwatch/

## Things I want to know more about
How often are false alarms triggered?
What determines what is considered a false alarm and a true alarm/threat?