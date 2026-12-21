# AWS CloudScale — Highly Available & Scalable Web Application

## Project Overview

CloudScale is an AWS-based web infrastructure project designed to demonstrate high availability, load balancing, automatic instance replacement, and cloud monitoring.

The application is hosted on multiple Amazon EC2 instances behind an internet-facing Application Load Balancer (ALB). An Auto Scaling Group manages the EC2 instances to maintain the desired capacity.

## AWS Services Used

- **Amazon EC2:** Hosts the web application.
- **Application Load Balancer:** Distributes incoming HTTP traffic across EC2 instances.
- **Auto Scaling Group:** Maintains the desired number of EC2 instances and replaces unhealthy instances.
- **Launch Template:** Defines the EC2 instance configuration and user data.
- **Amazon CloudWatch:** Monitors CPU utilization and Auto Scaling group metrics.
- **Amazon VPC:** Provides the networking environment.
- **Security Groups:** Control inbound and outbound traffic.

## Architecture

1. Users access the application through the Application Load Balancer DNS.
2. The ALB forwards HTTP requests to registered EC2 instances.
3. EC2 instances host the website using Apache HTTP Server.
4. The Auto Scaling Group maintains a desired capacity of two instances.
5. The scaling policy targets an average CPU utilization of 50%.
6. CloudWatch provides infrastructure monitoring.

## Configuration

| Component | Configuration |
|---|---|
| Region | US East (N. Virginia) |
| Instance Type | t3.micro |
| Operating System | Amazon Linux 2023 |
| Web Server | Apache HTTP Server |
| Load Balancer | Application Load Balancer |
| Target Group Protocol | HTTP |
| Target Group Port | 80 |
| Desired Capacity | 2 |
| Minimum Capacity | 2 |
| Maximum Capacity | 3 |
| CPU Target | 50% |
| Instance Warmup | 180 seconds |

## Implementation & Testing

- Created and configured a custom VPC with public subnets across two Availability Zones.
- Created a Launch Template for EC2 web servers.
- Deployed EC2 instances using an Auto Scaling Group.
- Configured an internet-facing Application Load Balancer.
- Registered EC2 instances with the Target Group.
- Verified Target Group health checks.
- Tested automatic EC2 instance replacement after terminating an instance.
- Configured a CPU-based target tracking scaling policy.
- Monitored CPU utilization using CloudWatch.

**Note:** The CPU target tracking policy was configured and enabled. Actual CPU-triggered scale-out behavior was not tested.

## Screenshots

### 1. CloudScale Website
![CloudScale Website](01-CloudScale-Website.png)

### 2. Application Load Balancer
![ALB Details](02-ALB-Detailss.png)

### 3. Target Group Health
![Target Group Health](03-Target-Group-Health.png)

### 4. Auto Scaling Group Instances
![Auto Scaling Instances](04-Auto-Scaling-Instances.png)

### 5. Launch Template
![Launch Template](05-Launch-Template.png)

### 6. CPU Scaling Policy
![CPU Scaling Policy](06-CPU-Scaling-Policy.png)

### 7. CloudWatch CPU Metrics
![CloudWatch CPU Metrics](07-CloudWatch-CPU-Metrics.png)

### 8. Auto Scaling Replacement Test
![Auto Scaling Replacement](08-Auto-Scaling-Replacement.png)

## Key Learnings

- Understanding AWS load balancing.
- Working with EC2 Launch Templates.
- Configuring Auto Scaling Groups.
- Understanding Availability Zones and high availability.
- Configuring health checks.
- Monitoring CPU utilization with CloudWatch.
- Understanding automatic instance replacement.

## Project Status

Core infrastructure deployment, health checks, monitoring, and automatic instance replacement have been completed successfully.

**Built as part of my AWS Cloud Engineering learning journey.**
