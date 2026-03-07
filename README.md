# Project Overview

This project demonstrates the deployment of a Java application on AWS using modern DevOps tools and practices. The goal was to design a secure, scalable, and highly available infrastructure, automate infrastructure provisioning, implement CI/CD pipelines, and deploy containerized applications using Kubernetes.

The project showcases Infrastructure as Code, containerization, automated deployments, and monitoring in a cloud-native environment.

# Architecture

The application is deployed in a secure AWS environment using a custom VPC architecture with public and private subnets to support multi-environment workloads such as Dev, Test, and Production.

Key AWS components used in this project include:

Amazon VPC

EC2 Instances

Application Load Balancer

Auto Scaling Groups

IAM Roles and Policies

This architecture ensures high availability, scalability, and secure network communication.

# DevOps Implementation
Infrastructure as Code

Infrastructure provisioning was automated using Terraform with modular configurations to enable consistent and repeatable deployments across environments.

Containerization

The Java application was containerized using Docker, ensuring portability and consistency across different environments.

Container Orchestration

The containerized application was deployed to Kubernetes using YAML manifests, enabling efficient container management and scaling.

CI/CD Pipeline

A complete CI/CD pipeline was implemented using Jenkins to automate the build, test, and deployment process. This helped streamline application delivery and reduced manual deployment effort.

# High Availability & Deployment Strategy

To ensure reliability and zero downtime:

Configured rolling updates for application deployments

Implemented readiness and liveness probes for container health monitoring

Integrated Application Load Balancer and Auto Scaling Groups to handle traffic spikes and maintain availability

Monitoring and Observability

Application and infrastructure monitoring were implemented using:

Prometheus for metrics collection

Grafana for visualization and dashboards

These tools help monitor system health, track performance metrics, and detect issues in real time.

# Key Outcomes

Automated cloud infrastructure using Terraform

Implemented an end-to-end CI/CD pipeline

Deployed containerized Java application using Kubernetes

Achieved scalable and highly available cloud architecture








