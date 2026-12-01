<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# VPC with Public and Private Subnets

**Project Link:** [View Project](https://nextwork.ai/projects/204c41c7-0373-43aa-ab74-e50d61e989d7)

**Author:** Dennis Chigozirim

---

![](https://nextwork.ai/vibrant_orange_loyal_hoiho/uploads/204c41c7-0373-43aa-ab74-e50d61e989d7_ou7l9qt4)

## The Power of Infrastructure as Code

### Project goals and motivation

In this project, I'm building a full VPC networking stack (including subnets, internet gateway, route tables, security groups, and network ACLs) using Terraform and HCL because I want to provision real AWS infrastructure as code that can be easily created, inspected, and destroyed from the terminal.

## Architecture

![Animated architecture of the Terraform-built VPC: Terraform provisions a VPC with an internet gateway, a public subnet with a route to the internet, and a private subnet with no internet route, each guarded by its own network ACL, plus a security group allowing HTTP](architecture.gif)

What Terraform builds in AWS:

- A **VPC** with an **internet gateway** attached.
- A **public subnet** whose route table sends `0.0.0.0/0` to the internet gateway, with a network ACL that allows HTTP and ephemeral return ports.
- A **private subnet** whose route table has no internet route, with a network ACL that only allows traffic from inside the VPC.
- A **security group** that allows HTTP.

The editable source is [`architecture.drawio`](architecture.drawio). Open it in [draw.io](https://app.diagrams.net) to change it.

## Setting Up Terraform and AWS Credentials

### Step overview

In this step, I'm setting up the Terraform CLI and my initial project directory so that I can define my AWS infrastructure in code and verify my AWS credentials are working before building the VPC.

### Verifying AWS credentials

Running the verification command returned my AWS account ID, user ID and ARN, which confirmed the credentials work. Terraform needs credentials because it uses the AWS provider to authenticate with your account and needs permission to create, modify, and destroy the real infrastructure (like the VPC and subnets) you define in your code.

![Setting Up Terraform and AWS Credentials](https://nextwork.ai/vibrant_orange_loyal_hoiho/uploads/204c41c7-0373-43aa-ab74-e50d61e989d7_yfj9m5gt)

### Understanding the provider configuration

The `required_providers` block tells Terraform to define the specific providers (like AWS) that the configuration relies on, including the source address to download it from (e.g., hashicorp/aws) and the acceptable version constraints.

## Defining the VPC, Subnets, and Internet Gateway

### Step overview

In this step, I'm defining the core networking resources—the VPC, internet gateway, and public/private subnets so that I can lay the foundation for the cloud infrastructure and preview the plan before deploying it.

![Defining the VPC, Subnets, and Internet Gateway](https://nextwork.ai/vibrant_orange_loyal_hoiho/uploads/204c41c7-0373-43aa-ab74-e50d61e989d7_0zwv74ee)

### Public vs. private subnet design

The public subnet has a route to the internet gateway (`0.0.0.0/0`) and automatically assigns public IP addresses to resources launched in it, while the private subnet does not have a direct route to the internet (it typically routes outbound traffic through a NAT gateway) and does not assign public IPs.

## Configuring Route Tables for Public and Private Traffic

### Step overview

In this step, I'm adding public and private route tables and associating them with my subnets so that my subnets can know how to route traffic—directing internet-bound traffic through the gateway for the public subnet, while keeping the private subnet's traffic internal.

![Configuring Route Tables for Public and Private Traffic](https://nextwork.ai/vibrant_orange_loyal_hoiho/uploads/204c41c7-0373-43aa-ab74-e50d61e989d7_q8vpnews)

### Routing strategy for each subnet

The public route table has a route that directs internet-bound traffic (`0.0.0.0/0`) to the internet gateway, while the private route table does not have a route to the internet, keeping its traffic internal.

## Securing the Network with Security Groups and ACLs

### Step overview

In this step, I'm setting up a Security Group for HTTP traffic and Network ACLs for subnet-level access so that I can control what traffic is actually allowed to reach my resources, and then run `terraform apply` to provision everything to AWS.

### Public vs. private NACL traffic rules

The public NACL has inbound and outbound rules allowing internet-facing traffic (such as HTTP on port 80 and ephemeral ports for return traffic), while the private NACL only allows internal traffic from within the VPC and blocks direct internet access.

## Tearing Down Infrastructure with a Single Command

### Step overview

In this step, I'm tearing down all 11 AWS resources using the `terraform destroy` command so that I can clean up my infrastructure, verify everything is gone in the AWS Console, and see how one command replaces dozens of manual clicks.

![Tearing Down Infrastructure with a Single Command](https://nextwork.ai/vibrant_orange_loyal_hoiho/uploads/204c41c7-0373-43aa-ab74-e50d61e989d7_56bols94)

### Terraform destroy confirmation

I saw a message that said `Destroy complete! Resources: 11 destroyed.`

## Making the Configuration Reusable with Variables and Outputs

![Making the Configuration Reusable with Variables and Outputs](https://nextwork.ai/vibrant_orange_loyal_hoiho/uploads/204c41c7-0373-43aa-ab74-e50d61e989d7_7rlao8zi)

### Benefits of Terraform variables

In this project extension, I replaced hardcoded values with variables so that anyone on my team can reuse this setup with different CIDR ranges just by passing in new variable values, making the configuration flexible and reusable without changing the underlying code.

## Reflections and Key Takeaways

### Tools and concepts mastered

The key tools I used include Terraform CLI, HCL (HashiCorp Configuration Language), and the AWS CLI. Key concepts I learnt include Infrastructure as Code (IaC), provisioning a VPC networking stack (subnets, route tables, internet gateways, security groups, and NACLs), using variables for reusable configurations, and managing the full lifecycle with `terraform apply` and `terraform destroy`.

### Time and challenges

This project took me approximately 50 minutes to an hour. The most challenging part was getting the route table associations and NACL rules correctly configured so traffic flowed as expected, and remembering to type `yes` to confirm the destroy command.

### Looking ahead

I did this project today to learn how to provision real AWS networking infrastructure using code instead of manual console clicks. Another skill I want to learn is Terraform modules or how to manage remote state with an S3 backend and DynamoDB locking.
