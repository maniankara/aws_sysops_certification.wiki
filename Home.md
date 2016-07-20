## References
1. http://blog.rowanudell.com/how-to-get-your-aws-sysops-associate-certification/

## Detailed Syllabus
### 1. Monitoring and Metrics
##### (a) Monitoring and performance:
- Understanding AWS Instance Types, Utilization And Performance [CMP402](https://www.youtube.com/watch?v=SZAvtbrIBAk), [PCF306](https://www.youtube.com/watch?v=7Cyd22kOqWc)
- Creating CloudWatch Alarms [SDD418](https://www.youtube.com/watch?v=pTzv-i1uvvE)
- Installing And Configuring Monitoring Scripts for Amazon EC2 Instances [Monitor memory and disk](http://docs.aws.amazon.com/AmazonCloudWatch/latest/DeveloperGuide/mon-scripts.html)
- Elastic Compute Cloud (EC2) Instance and System Status Checks [Ec2 status checks](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html)
- Monitoring EBS For Performance And Availability [DVO315](https://www.youtube.com/watch?v=ZaOR-ybLJF0)
- Monitoring RDS For Performance And Availability [DAT304](https://www.youtube.com/watch?v=eHg8LD5KNC0)
- Monitoring ElastiCache For Performance And Availability [DAT407](https://www.youtube.com/watch?v=4VfIINg9DYI)
- Use CloudWatch To Monitor An Instance Dedicated To Monitoring [dedicated instances](https://www.youtube.com/watch?v=Rj5B--a-kvY)
- Monitoring The Elastic Load Balancer For Performance And Availability [CMP401](https://www.youtube.com/watch?v=91TAx4fmcxk), [SDD403](https://www.youtube.com/watch?v=K-YFw9-_NPE)

#####(b) Monitor and manage billing:
- AWS Billing And Linking AWS Accounts [DMG203](https://www.youtube.com/watch?v=jDjnG97wEqI), [RMG205](https://www.youtube.com/watch?v=TA3Q1F2TWPU), [Linking accounts](https://www.youtube.com/watch?v=fLex8Qgzvpk)
- AWS Billing Dimensions and Metrics For CloudWatch (_covered above_)
- Cost Optimizing [ISM402](https://www.youtube.com/watch?v=i1Uq8_gt2p4)

###2. HA
#####(a) Implement scalability and elasticity:
- Scalability And Elasticity Essentials00:10:37
- Determining Reserved Instance Purchases Based On Business Needs [ENT203](https://www.youtube.com/watch?v=IF4cPhvK51w) [ISM208](https://www.youtube.com/watch?v=R_0BQIeRNHw)
- Upgrading Instances Vs. Auto Scaling [CMP201](https://www.youtube.com/watch?v=4trGuelatMI)
- Elastic Load Balancer [Sticky Sessions](http://docs.aws.amazon.com/ElasticLoadBalancing/latest/DeveloperGuide/elb-sticky-sessions.html)

#####(b) Level of fault tolerance:
- High Availability With Single Instance Applications That Require Elastic IP Addresses [BAC404](https://www.youtube.com/watch?v=XU6KDBQiwEM)
- Understanding RDS Multi-AZ Failover [DAT303](https://www.youtube.com/watch?v=fDtmCBaEQyQ)
- RDS and using [read replicas](https://aws.amazon.com/rds/details/read-replicas/)
- Applying High Availability Bastion Host Instance
- Overview Of Services That Allow Access To The Underlying Operating System
- Elastic Load Balancer Configurations [SDD423](https://www.youtube.com/watch?v=K-YFw9-_NPE)

###3. Analysis
#####(a) Optimize the environment:
- Off-loading Database Workload [BDT316](https://www.youtube.com/watch?v=vCyvIcGJSUY)
- Pre-warming EBS Volumes [STG402](https://www.youtube.com/watch?v=OuyUbvtgfDk) [SDD416](https://www.youtube.com/watch?v=xtuRD2AZt3M)
- Pre-warming The Elastic Load Balancer 

#####(b) Identify performance:
- Resizing Or Changing EBS Root Volume [unofficial](https://www.youtube.com/watch?v=ouYjQ3_I3BA)
- SSL On Elastic Load Balancer[SEC316](https://www.youtube.com/watch?v=8AODa_AazY4)
- Network Bottlenecks

#####(c) Identify potential problems:
- EBS Root Devices On Terminated Instances - Ensuring Data Durability
- Troubleshooting Auto Scaling Issues

###4. Deployment and provisioning
#####(a) Cloud resources

- OpsWorks: Overview[DVO301](https://www.youtube.com/watch?v=WxSu015Zgak)
- OpsWorks: Creating Our First Stack [Getting started](https://www.youtube.com/watch?v=AQWl5jLtsTc), [OpsWorks and BeanStalk](https://www.youtube.com/watch?v=WNLIsqjkvu8)

###5. Data management
#####(a) Creating Backups
- Overview Of Backing Up Services On AWS And Services That Include Backups [Backup and disaster recovery](https://www.youtube.com/watch?v=GxRfhGxKcqw)
- Creating And Scripting Automation For EC2 Snapshots [doc](http://docs.aws.amazon.com/cli/latest/reference/ec2/create-snapshot.html)

#####(b) Managing backups and disaster recovery
- Quickly Recovering From Disasters
- Read Replicas With MySQL RDS Across Regions
- Storing Log Files And Backups

###6. Security
#####(a) Implement security policies:
- S3 Bucket Policies
- Building IAM Policies 
- Network Access Control Lists [SEC303](https://www.youtube.com/watch?v=0WI5sirOvco)
- Using IAM Roles With EC2 [SEC305](https://www.youtube.com/watch?v=Du478i9O_mc), [SEC305 new](https://www.youtube.com/watch?v=ZhvXW-ILyPs)

#####(b) Data integrity:
- MFA On Amazon Web Services (Multifactor Authentication)
- Security Token Service

#####(c) Shared responsibility:
- Understanding The Shared Responsibility Model00:04:16

#####(d) Prepare for security assessments:
- AWS And IT Audits00:06:19

###7. Networking
#####(a) Implement networking features:
- Route53 and DNS Failover00:13:48
- Weighted Routing Policies In Route5300:05:23
- Latency Based Routing 00:04:51
- VPC Essentials00:17:07
- Building A Non-Default VPC00:40:48
- VPC Networking00:07:29
- VPC Security00:18:03
- Configuring A NAT Instance 00:13:19
- DB Subnet Groups00:07:37
- Elastic IP Addresses And Elastic Network Interfaces00:06:33
- Configuring A Web Application In VPC00:40:27

#####(b) Lab 
- Live! Lab: Creating a NAT Instance in a VPC
- Live! Lab: Building a Virtual Private Cloud from Scratch
- Live! Lab: Troubleshooting Connectivity Issues
- Live! Lab: Creating a Virtual Private Cloud with CloudFormation and Launching an EC2 Instance

#####(c) Implement connectivity features:
- AWS Direct Connect & On-premise To VPC Redundancy00:10:48