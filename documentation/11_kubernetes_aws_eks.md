# Kubernetes on AWS - EKS

## Container services in AWS

Container orchestration tools for managing, scaling and deploying containers.

### AWS ECS (Elastic Container Service)

- Container orchestration service.
- Manages the whole container lifecycle.
- Containers are hosted on EC2 instances.
- *ECS Cluster* manages the EC2 instances.

### AWS Fargate

- Alternative to EC2 instances.
- Serverless way to launch containers. No server in your AWS account. It is managed by AWS.
- No need to provision and manage servers.
- On demand.
- Only the infrastructure resources needed to run your containers.
- Pay only for what you use.
- Easily scales up and down without fixed resources.

### AWS EKS (Elastic Kubernetes Service)

- Manage Kubernetes cluster on AWS infrastructure.
- Deploys and manages Kubernetes control plane notes.
- Kubernetes control plane services already installed.
- High availability. Control plane notes replicated across availability zones.

|                        | Info          |
|------------------------|---------------|
| EKS with EC2 instances | self-managed  |
| EKS with Nodegroup     | semi-managed  |
| EKS with Fargate       | fully-managed |

**Setting up EKS cluster**

1. *Control plane notes* - Provision an EKS cluster.
2. *Worker nodes* - Create Nodegroup of EC2 instances (or Fargate).
3. Connect Nodegroup to EKS cluster.
4. Deploy containerized application.

### AWS ECR (Elastic Container Registry)

- Store, manage and deploy Docker container images.
- Alternative to DockerHub, Nexus, etc.
- Integrates well with other AWS services.

## Create EKS cluster with AWS Management Console

