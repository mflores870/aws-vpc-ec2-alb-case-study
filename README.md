# AWS VPC, EC2, and Load Balancing Case Study

A hands-on AWS Academy lab focused on advanced load balancing and automatic scaling. This project documents my cloud infrastructure training and the concepts I practiced through a guided lab.

## Project goals

- Understand how a load balancer distributes requests across EC2 instances.
- Practice using a launch template and an Auto Scaling group to manage instances.
- Explore how VPC networking and security groups support application connectivity.

## AWS services and concepts

| Service | Purpose |
| --- | --- |
| Amazon VPC | Provides the network environment for resources. |
| Amazon EC2 | Runs virtual servers for the application. |
| Elastic Load Balancing | Routes incoming traffic to healthy targets. |
| EC2 Auto Scaling | Maintains and adjusts instance capacity according to configuration. |
| Security groups | Control permitted network traffic to associated resources. |

## How the pieces fit together

An Application Load Balancer receives web requests and forwards them to healthy EC2 targets. An Auto Scaling group can manage those instances using a launch template. The VPC and security groups provide the networking and traffic controls around the application.

## Lab evidence

### Launch template

![Successful launch template creation](screenshots/launch-template-success.png)

### EC2 instances

![EC2 instance list with four running instances](screenshots/ec2-instances.png)

The instance list shows four running instances across two Availability Zones. Two status checks were still initializing when I captured it. Account and resource identifiers have been covered.

## Troubleshooting approach

When a web target is unhealthy, I would check the target group health status, the application's listening port and response, security group rules, and the web server logs. I would document the checks and verify the target's health after an authorized fix.

## What I learned

This lab helped me connect compute, networking, load balancing, and scaling concepts. It also reinforced the importance of checking configuration and health information when troubleshooting cloud infrastructure.

## Lab context

This was a guided educational lab completed as part of my cloud computing coursework. No live AWS resources or credentials are included in this repository.
