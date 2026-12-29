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

### Create EKS IAM role

![create_role_select_trusted_entity.png](../media/pics/docu/11_kubernetes_aws_eks/create_role_select_trusted_entity.png)
![create_role_add_permission.png](../media/pics/docu/11_kubernetes_aws_eks/create_role_add_permission.png)
![create_role_name_review_create.png](../media/pics/docu/11_kubernetes_aws_eks/create_role_name_review_create.png)

### Create VPC for worker nodes

![cloudformation.png](../media/pics/docu/11_kubernetes_aws_eks/cloudformation.png)
https://docs.aws.amazon.com/eks/latest/userguide/creating-a-vpc.html
![cloudformation_create_stack.png](../media/pics/docu/11_kubernetes_aws_eks/cloudformation_create_stack.png)
![cloudformation_specify_stack_details.png](../media/pics/docu/11_kubernetes_aws_eks/cloudformation_specify_stack_details.png)
![cloudformation_configure_stack_options.png](../media/pics/docu/11_kubernetes_aws_eks/cloudformation_configure_stack_options.png)
![cloudformation_review_create.png](../media/pics/docu/11_kubernetes_aws_eks/cloudformation_review_create.png)
![cloudformation_review_create_2.png](../media/pics/docu/11_kubernetes_aws_eks/cloudformation_review_create_2.png)
![cloudformation_review_create_3.png](../media/pics/docu/11_kubernetes_aws_eks/cloudformation_review_create_3.png)
![cloudformation_creation_complete.png](../media/pics/docu/11_kubernetes_aws_eks/cloudformation_creation_complete.png)
![cloudformation_outputs.png](../media/pics/docu/11_kubernetes_aws_eks/cloudformation_outputs.png)

### Create EKS cluster

![create_eks_cluster_configure_cluster.png](../media/pics/docu/11_kubernetes_aws_eks/create_eks_cluster_configure_cluster.png)
![create_eks_cluster_configure_cluster_2.png](../media/pics/docu/11_kubernetes_aws_eks/create_eks_cluster_configure_cluster_2.png)
![create_eks_cluster_configure_cluster_3.png](../media/pics/docu/11_kubernetes_aws_eks/create_eks_cluster_configure_cluster_3.png)
![create_eks_cluster_specify_networking.png](../media/pics/docu/11_kubernetes_aws_eks/create_eks_cluster_specify_networking.png)
![create_eks_cluster_specify_networking_2.png](../media/pics/docu/11_kubernetes_aws_eks/create_eks_cluster_specify_networking_2.png)
![create_eks_cluster_configure_observability.png](../media/pics/docu/11_kubernetes_aws_eks/create_eks_cluster_configure_observability.png)
![create_eks_cluster_select_add_ons.png](../media/pics/docu/11_kubernetes_aws_eks/create_eks_cluster_select_add_ons.png)
![create_eks_cluster_configure_selected_add_ons_settings.png](../media/pics/docu/11_kubernetes_aws_eks/create_eks_cluster_configure_selected_add_ons_settings.png)
![create_eks_cluster_review_create.png](../media/pics/docu/11_kubernetes_aws_eks/create_eks_cluster_review_create.png)
![create_eks_cluster_review_create_2.png](../media/pics/docu/11_kubernetes_aws_eks/create_eks_cluster_review_create_2.png)
![create_eks_cluster_review_create_3.png](../media/pics/docu/11_kubernetes_aws_eks/create_eks_cluster_review_create_3.png)
![create_eks_cluster_review_create_4.png](../media/pics/docu/11_kubernetes_aws_eks/create_eks_cluster_review_create_4.png)
