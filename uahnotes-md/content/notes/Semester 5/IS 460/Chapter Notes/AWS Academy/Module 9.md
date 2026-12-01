---
title: Module 9
---

## AWS Well-Architected Framework

- Guide for designing secure, high-performing, resilient, efficient infrastructure 
- Consistent approach to evaluating and implementing cloud architecture
- Provide best practices learned through consumers
- Pillars: Operational excellence, Security, Reliability, Performance efficiency, Cost optimization

### Operational Excellence Pillar

- Focus
  - Run and monitor systems to deliver business, and to continually improve supporting processes and procedures
- Key topics
  - Manage and automating changes
  - Responding to events
  - Defining standards to successfully manage daily operations

#### Design principles

- Perform operations as code
- Annotate documentation
- Make frequent, small, reversible changes
- Refine operations procedures frequently
- Anticipate failure
- Learn from all operational events and failures

#### Questions

- Prepare
  - Determine priorities
  - Design workload so you can understand its state
  - Reduce defects, ease remediation, improve production
  - Mitigate deployment risks
  - How do you know that you are able to support a workload
- Operate
  - Understanding the health of a workload
  - Understand health of operations
  - Manage workloads and operations events
- Evolve
  - How do you evolve operations

### Security Pillar

- Focus
  - Protect information, systems, assets, while delivering business value through risk assessment and mitigation strategies
- Key topics
  - Identifying and managing who can do what
  - Establish controls to detect security events
  - Protect systems and services
  - Protect confidentiality and integrity of data

#### Design principles

- Implement strong identity foundation
- Enable traceability
- Apply security at all layers
- Automate security best practices
- Protect data in transit and at rest
- Keep people away from data
- Prepare for security events

#### Security questions

- IAM
  - Manage credentials and authentication
  - Control human access
  - Control programmatic access
- Detective controls
  - Detect and investigate security events
  - Defend against security threats
- Infrastructure protection
  - How do you protect your networks
  - Protect compute resources
- Data protection
  - Classify data
  - Protect data at rest
  - Protect data in transit
- Incident response
  - Respond to an incident

### Reliability pillar

- Focus
  - Prevent and quickly recover from failures to meet business and customer demand
- Key topics
  - Setting up
  - Cross-project requirements
  - Recovery planning
  - Handling change

#### Reliability design principles

- Test recovery procedures
- Automatically recover from failure
- Scale horizontally to increase aggregate system availability
- Stop guessing capacity
- Manage change in automation

#### Reliability questions

- Foundations
  - Manage service limits
  - Manage network topology
- Change management
  - How does system adapt to changes in demand
  - Monitor resources
  - Implement change
- Failure management
  - How to back up data
  - Does system withstand component failure
  - Test resilience 
  - Plan for disaster recovery

### Performance Efficiency

- Focus
  - Use IT and computing resources efficiently to meet system requirements and to maintain efficiency as demand changes and tech evolves 

- Key topics
  - Select right resource types and sizes based on workload requirements
  - Monitoring performance
  - Makes informed decisions to maintain efficiency as business needs evolve

#### Design principles

- Democratize advanced technologies

- Go global in minutes

- Use serverless architectures

- Experiment more often

- Mechanical sympathy

#### Performance efficiency questions

- Selection
  - How do you select the best architecture
  - Select compute solution
  - Select storage solution
  - Select database solution
  - Select network solution
- Review
  - How to evolve your workload to take advantage of new releases
- Monitoring
  - Monitoring resources to ensure they are performing as expected
- Tradeoffs
  - Tradeoffs for improved performance



### Cost optimization pillar

- Focus
  - Run systems to deliver business value at lowest price point
- Key topics
  - Understanding and controlling when money is spent
  - Selecting most appropriate and right number of resource types
  - Analyzing spending over time
  - Scaling to business needs and not overspending

#### Design principles

- Adopt a consumption model
- Measure overall efficiency
- Stop spending money on data center operations
- Analyze and attribute expenditure
- Use managed and application-level services to reduce cost of ownership

#### Cost optimization questions

- Expenditure awareness
  - Governing usage
  - Monitoring usage and cost
  - Decommission resources 
- Cost-effective resources
  - How to evaluate cost when you select services
  - Meet cost targets when you select resource type and size
  - Pricing models to reduce cost
  - Plan for data transfer charges
- Matching supply and demand
  - Match supply of resources with demand
- Optimizing over time
  - Evaluating new services

### Reliability

- Measure of systems ability to provide functionality
- System includes all components, hardware, firmware, software
- Probability that the system will function as intended for a specified period
- Mean time between failures (MTBF) = total time in service/number of failures
- System brought online -> MTTF -> System -> MTTR -> System (component) repaired -> MTBF = MTTF+ MTTR
- Availability
  - Normal operation time / total time
  - Percentage of uptime over time
  - Number of 9s - Five 9s of uptime
- High availability
  - System can withstand some measures of degradation while remaining available
  - Downtime is minimized
  - Minimum human intervention
- 99%+ availability

#### Factors influencing availability

- Fault tolerance
  - Built in redundancy of application components and ability to remain operational
- Scalability
  - Ability of application to accommodate increases in capacity needs without changing design 
- Recoverability
  - Process, policies, procedures related to restoring service after catastrophic event

### AWS Trusted advisor

- Online tool provides real-time guidance to help you provision resources following AWS best practices
- Looks at entire AWS environment and gives real-time recommendations in 5 categories
- 