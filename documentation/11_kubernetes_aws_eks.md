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
| EKS with Node Group    | semi-managed  |
| EKS with Fargate       | fully-managed |

**Setting up EKS cluster**

1. *Control plane notes* - Provision an EKS cluster.
2. *Worker nodes* - Create Node Group of EC2 instances (or Fargate).
3. Connect Node Group to EKS cluster.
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

- EKS cluster needs specific networking config.
- Kubernetes specific and AWS specific networking rules.
- Default VPC not optimized for it.
- Worker nodes need specific firewall configuration.
- **Best practice:** Configure *public* subnets and *private* subnets.
- Through IAM role you give Kubernetes permission to change VPC config.

![cloudformation.png](../media/pics/docu/11_kubernetes_aws_eks/cloudformation.png)

VPC user guide: https://docs.aws.amazon.com/eks/latest/userguide/creating-a-vpc.html (get template URL)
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

### Connect *kubectl* with EKS cluster

```bash
% aws configure list
NAME       : VALUE                    : TYPE             : LOCATION
profile    : <not set>                : None             : None
access_key : ****************NI3Z     : shared-credentials-file : 
secret_key : ****************3YlL     : shared-credentials-file : 
region     : eu-central-1             : config-file      : ~/.aws/config
```

```bash
% aws eks update-kubeconfig --name eks-cluster-test
Added new context arn:aws:eks:eu-central-1:699289397297:cluster/eks-cluster-test to /Users/saschaschwiewagner/.kube/config
```

```bash
cat /Users/saschaschwiewagner/.kube/config
```

```bash
% kubectl get nodes
No resources found
```

```bash
% kubectl get ns
NAME              STATUS   AGE
default           Active   64m
external-dns      Active   59m
kube-node-lease   Active   64m
kube-public       Active   64m
kube-system       Active   64m
```

```bash
% kubectl cluster-info
Kubernetes control plane is running at https://2FB4D3239A5AAB9715E524CA03751491.gr7.eu-central-1.eks.amazonaws.com
CoreDNS is running at https://2FB4D3239A5AAB9715E524CA03751491.gr7.eu-central-1.eks.amazonaws.com/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```

### Create EC2 IAM role for Node Group

**Create role**

![create_role_node_group_select_trusted_entity.png](../media/pics/docu/11_kubernetes_aws_eks/create_role_node_group_select_trusted_entity.png)
![create_role_node_group_add_permissions.png](../media/pics/docu/11_kubernetes_aws_eks/create_role_node_group_add_permissions.png)
Permissions needed:
- AmazonEKSWorkerNodePolicy
- AmazonEC2ContainerRegistryReadOnly
- AmazonEKS_CNI_Policy

![create_role_node_group_name_review_create.png](../media/pics/docu/11_kubernetes_aws_eks/create_role_node_group_name_review_create.png)
![create_role_node_group_name_review_create_2.png](../media/pics/docu/11_kubernetes_aws_eks/create_role_node_group_name_review_create_2.png)

**Create Node Group**

![create_node_group.png](../media/pics/docu/11_kubernetes_aws_eks/create_node_group.png)
![create_node_group_configure_node_group.png](../media/pics/docu/11_kubernetes_aws_eks/create_node_group_configure_node_group.png)
![create_node_group_set_compute_scaling.png](../media/pics/docu/11_kubernetes_aws_eks/create_node_group_set_compute_scaling.png)
![create_node_group_set_compute_scaling_2.png](../media/pics/docu/11_kubernetes_aws_eks/create_node_group_set_compute_scaling_2.png)
![create_node_group_specify_networking.png](../media/pics/docu/11_kubernetes_aws_eks/create_node_group_specify_networking.png)
![create_node_group_review_create.png](../media/pics/docu/11_kubernetes_aws_eks/create_node_group_review_create.png)
![create_node_group_review_create_2.png](../media/pics/docu/11_kubernetes_aws_eks/create_node_group_review_create_2.png)


```bash
% kubectl get nodes
NAME                                               STATUS   ROLES    AGE   VERSION
ip-192-168-182-148.eu-central-1.compute.internal   Ready    <none>   26s   v1.37.4-eks-5a71a98
ip-192-168-66-47.eu-central-1.compute.internal     Ready    <none>   26s   v1.37.4-eks-5a71a98
```

## Configure autoscaling in EKS cluster

**Create policy**

![create_policy.png](../media/pics/docu/11_kubernetes_aws_eks/create_policy.png)
![create_policy_specify_permissions.png](../media/pics/docu/11_kubernetes_aws_eks/create_policy_specify_permissions.png)
Custom policy: [custom-policy.json](../media/documents/11_kubernetes_aws_eks/custom-policy.json)

![create_policy_review_create.png](../media/pics/docu/11_kubernetes_aws_eks/create_policy_review_create.png)

**Create identity provider**

![identity_provider.png](../media/pics/docu/11_kubernetes_aws_eks/identity_provider.png)
![identity_provider_add.png](../media/pics/docu/11_kubernetes_aws_eks/identity_provider_add.png)
Provider URL from *Amazon/Elastic Kubernetes Service/Clusters/eks-cluster-test/Cluster info*.

**Create role**

![create_role_service.png](../media/pics/docu/11_kubernetes_aws_eks/create_role_service.png)
![create_role_service_select_trusted_entity.png](../media/pics/docu/11_kubernetes_aws_eks/create_role_service_select_trusted_entity.png)
![create_role_service_add_permissions.png](../media/pics/docu/11_kubernetes_aws_eks/create_role_service_add_permissions.png)
![create_role_service_name_review_create.png](../media/pics/docu/11_kubernetes_aws_eks/create_role_service_name_review_create.png)

**Deploy autoscaler**

[autoscaler.yaml](../media/documents/11_kubernetes_aws_eks/autoscaler.yaml)

```bash
kubectl apply -f autoscaler.yaml
```

```bash
kubectl get deployment -n kube-system cluster-autoscaler                  

NAME                 READY   UP-TO-DATE   AVAILABLE   AGE
cluster-autoscaler   1/1     1            1           48m
```

```bash
kubectl get pod -n kube-system  
                      
NAME                                  READY   STATUS    RESTARTS   AGE
aws-node-qrqnp                        2/2     Running   0          42m
cluster-autoscaler-79854d4799-qzcsl   1/1     Running   0          48m
coredns-7cc9cbf968-lpskt              1/1     Running   0          76m
coredns-7cc9cbf968-rrzbv              1/1     Running   0          61m
eks-node-monitoring-agent-9hc7h       1/1     Running   0          42m
eks-pod-identity-agent-dtx6d          1/1     Running   0          42m
kube-proxy-8sgnl                      1/1     Running   0          42m
metrics-server-5644788556-qldbl       1/1     Running   0          61m
metrics-server-5644788556-v254p       1/1     Running   0          76m
```

```bash
kubectl logs -n kube-system cluster-autoscaler-79854d4799-qzcsl
```

**Deploy application (Nginx)**

[nginx.yaml](../media/documents/11_kubernetes_aws_eks/nginx.yaml)

## Create EKS cluster with *Fargate*

- Serverless
- One *Pod* per virtual machine.
- **No** support for stateful applications yet.
- **No** support for DaemonSets yet.

**Create role for Fargate**

AWS service - EKS - EKS-Fargate pod

**Create Fargate profile**

![fargate_profile_configure_fargate_profile.png](../media/pics/docu/11_kubernetes_aws_eks/fargate_profile_configure_fargate_profile.png)
![fargate_profile_configure_pod_selection.png](../media/pics/docu/11_kubernetes_aws_eks/fargate_profile_configure_pod_selection.png)
![fargate_profile_review_create.png](../media/pics/docu/11_kubernetes_aws_eks/fargate_profile_review_create.png)

**Deploying Pod through Fargate**

Note: Create a namespace (```kubectl create ns dev```) first, because it must exist before it can be used.

Deployment: [nginx-fargate.yaml](../media/documents/11_kubernetes_aws_eks/nginx-fargate.yaml)

### Delete cluster and all associated resources

1. Delete *Node groups* and *Fargate profiles*.
2. Delete the *EKS cluster*.
3. Delete all associated *roles*.
4. Delete *CloudFormation stack*.

## Create EKS cluster with *eksctl* command line tool

**Install EKS command line tool**

```bash
brew tap weaveworks/tap
brew install aws/tap/eksctl
```

**Credentials for AWS user**

Check *~/.aws/config* exists with ```aws configure list```.

**Create EKS cluster**

*CLI command*

```bash
eksctl create cluster \
--name demo-cluster \
--version 1.37 \
--region eu-central-1 \
--nodegroup-name demo-nodes \
--node-type t2.micro \
--nodes 2 \
--nodes-min 1 \
--nodes-max 3
```

*YAML file*

```yaml
Player Version: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: basic-cluster 
  region: eu-north-1

nodeGroups:
- name: ng-1
  instanceType: m5.large 
  desiredCapacity: 10
- name: ng-2
  instanceType: m5.xlarge 
  desiredCapacity: 2
```

Create EKS cluster with command ```eksctl create cluster -f cluster.yaml```.

## Deploy to EKS cluster from Jenkins pipeline

### Install *kubectl* command line tool inside Jenkins container

1. SSH into the server where Jenkins is running.
2. ```docker ps``` to get the container ID.
3. Go into the container ```docker exec -u 0 -it <container ID> bash```.
4. Install *kubectl* on Jenkins with command ```curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl; chmod +x ./kubectl; mv ./kubectl /usr/local/bin/kubectl```

### Install *aws-iam-authenticator* tool inside Jenkins

1. Install *aws-iam-authenticator* on Jenkins with command ```curl -Lo aws-iam-authenticator https://github.com/kubernetes-sigs/aws-iam-authenticator/releases/download/v0.6.11/aws-iam-authenticator_0.6.11_linux_amd64```
2. ```chmod +x ./aws-iam-authenticator```
3. ```mv ./aws-iam-authenticator /usr/local/bin```

### Create *kubeconfig* file to connect to EKS cluster

1. Config file: [config](../media/documents/11_kubernetes_aws_eks/config)
2. Create ```mkdir .kube``` in Jenkins home directory.
3. Copy config file to Jenkins server with command ```docker cp config "YOUR DOCKER CONTAINER ID":/var/jenkins_home/.kube/```

### Add AWS credentials on Jenkins

**Best practice**
- Create AWS IAM user for Jenkins.
- Limited permissions.

**Add credentials in Jenkins directly**

- Get credentials form *.aws/credentials* file.
- Create credential ```jenkins_aws_access_key_id``` (Secret text).
- Create credential ```jenkins_aws_secret_access_key``` (Secret text).

### Update Jenkinsfile

```
...
        stage('deploy') {
            environment {
                AWS_ACCESS_KEY_ID = credentials('jenkins_aws_access_key_id')
                AWS_SECRET_ACCESS_KEY = credentials('jenkins_aws_secret_access_key')
            }
            steps {
                script {
                   echo 'deploying docker image...'
                   sh 'kubectl create deployment nginx-deployment --image=nginx'
                }
            }
        }
...
```

## Complete CI/CD pipeline with EKS and DockerHub

**Deployment**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: $APP_NAME  # Set in Jenkinsfile
  labels:
    app: $APP_NAME
spec:
  replicas: 2
  selector:
    matchLabels:
      app: $APP_NAME
  template:
    metadata:
      labels:
        app: $APP_NAME
    spec:
      imagePullSecrets:
        - name: my-registry-key  # see below -> create credentials for DockerHub
      containers:
        - name: $APP_NAME
          image: jackocodes/demo-app:$IMAGE_NAME
          imagePullPolicy: Always
          ports:
            - containerPort: 8080
```

**Service**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: $APP_NAME
spec:
  selector:
    app: $APP_NAME
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

**Jenkinsfile**

```
...
        stage('deploy') {
            environment {
                AWS_ACCESS_KEY_ID = credentials('jenkins_aws_access_key_id')
                AWS_SECRET_ACCESS_KEY = credentials('jenkins-aws_secret_access_key')
                APP_NAME = 'java-maven-app'
            }
            steps {
                script {
                   echo 'deploying docker image...'
                   sh 'envsubst < kubernetes/deployment.yaml | kubectl apply -f -'
                   sh 'envsubst < kubernetes/service.yaml | kubectl apply -f -'
                }
            }
        }
...
```

**NOTE:** *envsubst* needs to be installed in the Jenkins container with command ```apt-get install gettext-base```
(*gettext-base* includes *envsubst*).

### Create credentials for DockerHub

Create the credentials once for each namespace in EKS.

```bash
kubectl create secret docker-registry my-registry-key \
--docker-server=docker.io \
--docker-username=jackocodes \
--docker-password=xxxx
```

## Complete CI/CD pipeline with EKS and ECR

**Create ECR repository**

- Unlimited number of private repositories. In DockerHub only one private repository is available.
- Repository per application.

![ecr_create_repo.png](../media/pics/docu/11_kubernetes_aws_eks/ecr_create_repo.png)

**ECR push commands**

![ecr_push_commands.png](../media/pics/docu/11_kubernetes_aws_eks/ecr_push_commands.png)

*Get ECR password*
```bash
aws ecr get-login-password --region eu-central-1
```
**NOTE:** This password will only be valid within the next 12 hours.

*ECR URL*

```699289397297.dkr.ecr.eu-central-1.amazonaws.com```

**Create credentials in Jenkins**

- Create new *global* credential in Jenkins. 
- Set *Username* to **AWS** and past **ECR password** (see above). 
- Set an ID (e.g., *ecr-credentials*).

**Create Secret for ECR**

```bash
kubectl create secret docker-registry aws-registry-key \
--docker-server=699289397297.dkr.ecr.eu-central-1.amazonaws.com \
--docker-username=AWS \
--docker-password=<ECR password (see above)>
```

*Update Deployment*

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: $APP_NAME
  labels:
    app: $APP_NAME
spec:
  replicas: 2
  selector:
    matchLabels:
      app: $APP_NAME
  template:
    metadata:
      labels:
        app: $APP_NAME
    spec:
      imagePullSecrets:
        - name: aws-registry-key  # Set key
      containers:
        - name: $APP_NAME
          image: $DOCKER_REPO:$IMAGE_NAME  # Use env for Docker repo
          imagePullPolicy: Always
          ports:
            - containerPort: 8080
```

**Update Jenkinsfile**

```
pipeline {
...
    environment {
        DOCKER_REPO_SERVER = '699289397297.dkr.ecr.eu-central-1.amazonaws.com'
        DOCKER_REPO = "${DOCKER_REPO_SERVER}/java-maven-app"
    }
    stages {
...
        stage('build image') {
            steps {
                script {
                    echo "building the docker image..."
                    withCredentials([usernamePassword(credentialsId: 'ecr-credentials', passwordVariable: 'PASS', usernameVariable: 'USER')]){
                        sh "docker build -t ${DOCKER_REPO}:${IMAGE_NAME} ."
                        sh 'echo $PASS | docker login -u $USER --password-stdin ${DOCKER_REPO_SERVER}'
                        sh "docker push ${DOCKER_REPO}:${IMAGE_NAME}"
                    }
                }
            }
        }
...
    }
}
```
