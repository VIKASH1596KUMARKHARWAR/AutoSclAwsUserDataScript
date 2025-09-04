# AutoSclAwsUserDataScript

This project contains scripts and configurations for experimenting with **AWS Auto Scaling and EC2 instances**.

## Overview

- The project demonstrates **auto-scaling of EC2 instances** using an Auto Scaling Group (ASG).  
- It includes **user data scripts** that can be executed on instance launch to generate CPU load or perform other tasks.  
- The lab setup also included a **Target Group** and an **Application Load Balancer (ALB)** for routing traffic.

## Key Features

- **Auto Scaling Group (ASG)**: Configured to launch multiple EC2 instances based on load. For the learning exercise, the ASG can be scaled to `0` to stop all instances.  
- **Load Generation Script**: Bash script (`script.txt`) to simulate CPU load on EC2 instances.  
- **Target Group**: Created to associate with instances, but can exist without a load balancer for cost-free reference.  
- **Load Balancer (ALB)**: Used for routing traffic to instances; can be deleted to avoid costs once learning is done.  

## Learning Outcomes

- Understanding **Auto Scaling behavior**: how ASG maintains desired capacity, scales out/in based on policies, and replaces terminated instances.  
- Knowledge of **Load Balancer configuration**: idle timeout, target registration, and routing traffic to EC2 instances.  
- Safe **lab management**: stopping instances and deleting resources to prevent unnecessary AWS charges, while keeping configurations for interview discussions.

## Usage

1. **Launch EC2 instances** using ASG and attach the user-data script for testing.  
2. **Run the load generation script** to observe auto-scaling behavior.  
3. **Scale down ASG to 0** to stop all instances after testing.  
4. Optionally **delete the Load Balancer** to save costs.  


