# AWS Application Load Balancer & Auto Scaling Group Lab

## Project Overview
This project demonstrates a highly available and scalable web infrastructure on AWS using an Application Load Balancer (ALB) and an Auto Scaling Group (ASG). 

## Architecture Details
* **Load Balancer:** Configured an AWS Application Load Balancer (ALB) to distribute incoming traffic.
* **Auto Scaling:** Set up an Auto Scaling Group with a minimum of 1 instance and a maximum of 2 or more instances.
* **Scaling Policies:** Implemented scale-out policies based on CPU utilization.
* **Testing:** Successfully performed stress testing on the EC2 instances to verify that the Auto Scaling Group triggers and provisions new instances automatically when traffic spikes.
