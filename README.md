


# Deploying a Microservices Application on Kubernetes (EKS) with a Jenkins CI/CD Pipeline

An end-to-end DevOps project that provisions an **Amazon EKS** cluster and deploys a **11-microservice e-commerce application** ("Online Boutique") to it, with **Jenkins** driving the CI/CD pipeline and **Docker Hub** as the image registry.


<img width="700" height="500" alt="architecture-3d" src="https://github.com/user-attachments/assets/ed88babd-d04e-4eb6-9abb-3c1e7729324a" />

---

**Technology Details**

**GitHub:**

Hosts the project's source code, Kubernetes manifests, and Jenkinsfile. Jenkins pulls from this repository (via webhook or polling) to trigger the pipeline whenever changes are pushed, giving the project version control and a single source of truth for both application code and infrastructure-as-code.

**Jenkins:**

The automation server that orchestrates the entire CI/CD process. Installed directly on an EC2 instance via the official pkg.jenkins.io RPM repository and run as a systemd service. Configured with a Multibranch Pipeline, which auto-discovers one branch per microservice so each service (frontend, cartservice, checkoutservice, etc.) can be built, tested, and deployed independently without a shared, monolithic pipeline. The pipeline logic itself lives in a Jenkinsfile, keeping the build/deploy steps versioned alongside the code.

**Docker:**

Used to containerize each microservice into a lightweight, portable, and reproducible image. Docker was installed on the same EC2 instance as Jenkins, and the jenkins user was granted access to the Docker socket (chmod 777 /var/run/docker.sock) so pipeline stages can build and run Docker commands directly. Running each service as its own container guarantees consistent behavior across development, testing, and the EKS environment.

**Docker Hub:**

The public container registry (krish889/*) where all 11 built microservice images are pushed after a successful build. Kubernetes then pulls these exact images by tag when creating pods on the EKS worker nodes, ensuring the same tested artifact runs in the cluster.

**Kubernetes (Amazon EKS):**

The container orchestration platform running the application. Amazon EKS (Elastic Kubernetes Service) provides a fully managed Kubernetes control plane (version 1.34), removing the operational burden of running and patching etcd and the API server manually. Kubernetes handles scheduling, self-healing (via liveness/readiness probes), service discovery, and internal load balancing across the 11 microservice Deployments and Services defined in deployment-service.yml, all isolated inside the webapps namespace.

**eksctl:**

The official AWS CLI-style tool for creating and managing EKS clusters. Used here to provision the MYEKS cluster and its managed node group in a single declarative command, instead of manually configuring VPCs, subnets, IAM roles, and the control plane through the console.

**kubectl:**

The primary Kubernetes command-line client used both interactively (kubectl get nodes, kubectl get svc -n webapps) and inside the Jenkins pipeline (kubectl apply -f deployment-service.yml) to apply manifests, inspect cluster state, and verify that services and pods came up correctly after every deployment.

**AWS EC2:**

Provides the underlying virtual machines for two purposes in this project: (1) a dedicated instance running Jenkins and Docker as the CI/CD control server, and (2) the worker nodes (t3.medium, auto-scaled 2–4) that make up the EKS managed node group and actually run the application pods.

**AWS ELB (Elastic Load Balancer):**

Automatically provisioned by Kubernetes when the frontend-external Service is created with type: LoadBalancer. It exposes the frontend microservice to the public internet on port 80, distributing incoming user traffic across the frontend pods running on the worker nodes.

**Java 21 (Amazon Corretto):**

Amazon's free, production-ready OpenJDK distribution, installed on the Jenkins/Docker EC2 instance. Jenkins itself runs on the JVM, so Java is a prerequisite for the Jenkins service to start.

**Redis:**

Deployed as the redis-cart service (using the official redis:alpine image) to provide fast, in-memory storage for shopping cart data used by cartservice.

**Amazon Linux 2023:**

The AMI type used for the EKS-managed worker nodes, chosen for its tight AWS integration, small footprint, and long-term security patch support.

---

## Application Overview

The application deployed is a cloud-native e-commerce demo composed of 11 independent microservices, each running as its own Kubernetes Deployment and Service:

`frontend` · `cartservice` · `checkoutservice` · `productcatalogservice` · `currencyservice` · `paymentservice` · `shippingservice` · `emailservice` · `recommendationservice` · `adservice` · `redis-cart`

All service images are hosted on Docker Hub and pulled into the cluster during deployment.

---

## 1. Provisioning the Jenkins & Docker Server

An EC2 instance was set up as the Jenkins controller. Git, Java (Amazon Corretto 21), Jenkins, and Docker were installed via a single `tools.sh` script:


<img width="940" height="248" alt="image" src="https://github.com/user-attachments/assets/9994f5ad-629f-480c-b0d9-bcb53f57c984" />

Once installed, both services were verified as active and running:

**Jenkins service status**

<img width="940" height="129" alt="image" src="https://github.com/user-attachments/assets/7d944534-657d-4220-abcb-2776af87d35d" />


**Docker service status**

<img width="940" height="206" alt="image" src="https://github.com/user-attachments/assets/a9e9742f-d0ab-4e8d-94c2-86536dcd3bd7" />

---

2. Provisioning the EKS Cluster

The Kubernetes cluster (MYEKS) was created in the eu-north-1 region using eksctl, spanning three availability zones and initially provisioned without a node group so the control plane and node group could be managed as separate, independent steps:

**eksctl create cluster  --name=MYEKS --region=eu-north-1 --zones=eu-north-1a,eu-north-1b,eu-north-1c  --without-nodegroup**

<img width="940" height="88" alt="image" src="https://github.com/user-attachments/assets/dd0c5a5e-3645-4404-8eec-3fbd53b95dcc" />


The managed node group was then provisioned and attached to the cluster with the following command, granting the nodes SSH access, autoscaling group access, and the IAM policies needed for ECR, App Mesh, external DNS, and ALB ingress:

**eksctl create nodegroup --cluster=MYEKS --region=eu-north-1  --name=MYNODE --node-type=t3.medium --nodes=3 --nodes-min=2 --nodes-max=4 --node-volume-size=20 
--ssh-access  --ssh-public-key=WAS-KP  --managed  --asg-access --external-dns-access --full-ecr-access --appmesh-access --alb-ingress-access**

<img width="940" height="83" alt="image" src="https://github.com/user-attachments/assets/192c9f1d-d7d1-43e9-883f-99de4903338c" />


Cluster nodes came up healthy and in Ready state:

<img width="940" height="409" alt="image" src="https://github.com/user-attachments/assets/9b59bb07-aeef-4386-b238-7ecb9904cda3" />


The cluster is also visible and active in the AWS EKS console:

<img width="940" height="177" alt="image" src="https://github.com/user-attachments/assets/7dfd2229-171c-497c-9afe-0cd1b301d494" />


The managed node group runs on t3.medium instances with autoscaling between 2 and 4 nodes:

<img width="940" height="197" alt="image" src="https://github.com/user-attachments/assets/029472d3-c87b-4949-b1ad-f4b87704032e" />


Corresponding EC2 worker instances backing the node group:



---

## 3. CI/CD Pipeline (Jenkins)

Jenkins is configured with a **Multibranch Pipeline**, with one branch per microservice, allowing each service to be built and deployed independently:


<img width="940" height="411" alt="image" src="https://github.com/user-attachments/assets/15a08233-2dee-4848-9dcd-323c6c7f6565" />



The deployment stage of the pipeline (`Jenkinsfile`) authenticates to the EKS cluster and applies the Kubernetes manifests:

```groovy
pipeline {
    agent any

    stages {
        stage('Deploy To Kubernetes') {
            steps {
                withKubeCredentials(kubectlCredentials: [[
                    caCertificate: '',
                    clusterName: 'MYEKS',
                    contextName: '',
                    credentialsId: 'k8s-token',
                    namespace: 'webapps',
                    serverUrl: 'https://<EKS_API_SERVER>.eu-north-1.eks.amazonaws.com'
                ]]) {
                    sh "kubectl apply -f deployment-service.yml"
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                withKubeCredentials(kubectlCredentials: [[...]]) {
                    sh "kubectl get svc -n webapps"
                }
            }
        }
    }
}
```

---

## 4. Kubernetes Deployment

All 11 microservices, along with their Kubernetes `Deployment` and `Service` objects, are defined in a single manifest: [`deployment-service.yml`](./deployment-service.yml).

Once applied, the `Verify Deployment` stage confirms every service is up, with the `frontend` service exposed internally via `NodePort` and externally via a `LoadBalancer`:

<img width="940" height="182" alt="image" src="https://github.com/user-attachments/assets/ebf9c077-2a49-4993-90ca-cf8d454d4234" />


| Service                 | Type         | Port      |
|--------------------------|--------------|-----------|
| `frontend`               | NodePort     | 80        |
| `frontend-external`      | LoadBalancer | 80        |
| `cartservice`             | ClusterIP    | 7070      |
| `checkoutservice`        | ClusterIP    | 5050      |
| `productcatalogservice`  | ClusterIP    | 3550      |
| `currencyservice`        | ClusterIP    | 7000      |
| `paymentservice`         | ClusterIP    | 50051     |
| `shippingservice`        | ClusterIP    | 50051     |
| `emailservice`           | ClusterIP    | 5000      |
| `recommendationservice`  | ClusterIP    | 8080      |
| `adservice`               | ClusterIP    | 9555      |
| `redis-cart`              | ClusterIP    | 6379      |

---

## How to Reproduce

1. **Set up the CI/CD server**
   ```bash
   sh tools.sh   # installs git, java, jenkins, docker
   ```
2. **Create the EKS cluster**
   ```bash
   eksctl create cluster --name MYEKS --region eu-north-1 --nodegroup-name MYEKS-nodegroup \
     --node-type t3.medium --nodes 3 --nodes-min 2 --nodes-max 4
   ```
3. **Configure Jenkins**
   - Install the Kubernetes CLI plugin and add cluster credentials (`k8s-token`).
   - Create a Multibranch Pipeline pointing to this repository.
4. **Deploy**
   - Trigger the pipeline — it runs `kubectl apply -f deployment-service.yml` and verifies the rollout with `kubectl get svc -n webapps`.
5. **Access the app**
   - Retrieve the external URL from the `frontend-external` LoadBalancer service and open it in a browser.

---

## Final Section — Application Access

Once the `frontend-external` LoadBalancer service provisions its AWS ELB endpoint, the application is publicly accessible. Below are live screenshots of the deployed application:

**Homepage — product listing**

<img width="500" height="469" alt="image" src="https://github.com/user-attachments/assets/fa2e5c16-0aee-4a41-afe4-6d43174de4c2" />


**Product detail page**

<img width="500" height="457" alt="image" src="https://github.com/user-attachments/assets/9b33388b-0795-467e-815f-53b7e9744e4e" />


**Recommended products (recommendationservice + adservice)**

**<img width="500" height="348" alt="image" src="https://github.com/user-attachments/assets/ad7a44f1-23d9-481a-be59-7cb5440119fc" />**

**Cart & shipping details (cartservice + checkoutservice)**

<img width="500" height="429" alt="image" src="https://github.com/user-attachments/assets/e2c534fa-36c2-4583-ab1b-8c7c0499d336" />


---

## Author

**Krish** — [GitHub Profile](https://github.com/Krish951565)
