---
title: Module 10
---

## Auto Scaling

### Elastic Load balancing

- Distributes incoming application or network traffic across multiple targets in single Avaliability zone or across multiple availability zones
- Scales load balancer as traffic to application changes over time
- 3 types of load balancer
  - Application load balancer - OSI layer 7
  - Network load balancer - OSI layer 4
  - Classic load balancer
- With application and network load balance and network load balancer, register targets in target groups, route traffic to target groups
- With classic load balancers, register instance with load balancer
- Highly available, containerized applications, elasticity and scalability, VPC, Hybrid environments, invoking lambda functions
- Can monitor via CloudWatch metrics, Access logs, AWS CloudTrail logs

### Amazon CloudWatch

- Need insight into AWS resources
- Monitors
  - AWS resources
  - Applications running on AWS
- Collects and tracks
  - Standard metrics
  - Custom metrics
- Alarms
  - Send notifications to Amazon SNS topic
  - Perform EC2 auto scaling or EC2 actions
  - Can be created on static threshold, anomaly detection, metric math
  - Can specify actions as well
- Events
  - Define rules to match changes in AWS environment and route events to one or more target functions for processing.

### Amazon EC2 auto-scaling

- Important to provision resources
- Auto scaling helps maintain app availability
- Automatically add or remove EC2 instances according to conditions defined
- Detects impaired EC2 instances and unhealthy apps, replaces without intervention
- Provides many scaling options
- Auto scaling group - collection of EC2 instances treated as logical grouping for auto scaling and management
- Launch config -> Auto scaling group -> When
- Needs at least a day of data in order to make predictions
- Monitors applications and automatically adjusts capacity to maintain steady, predictable, performance at lowest possible cost
- Provide simple, powerful user interface - Amazon EC2 instance, spot fleets, Elastic container service tasks, Amazon DynamoDB tables and indexes, Amazon Aurora replicas