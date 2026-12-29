# Azure DevOps Assignment - Implementation Evidence

This document summarizes the implementation of the Azure DevOps workflow, from source control and infrastructure provisioning through CI/CD, GitOps deployment, and monitoring. The screenshots are retained as evidence for each stage.

## 1. Source Code Management

The application source code and infrastructure configuration are maintained in separate GitHub repositories. This separation makes it easier to manage application changes independently from AWS infrastructure and Kubernetes deployment definitions.

- **Application repository:** [sd4653_msa](https://github.com/cuongnguyenmanh3-bit/sd4653_msa)
- **Infrastructure repository:** [sd4653_aws_infrastructure](https://github.com/cuongnguyenmanh3-bit/sd4653_aws_infrastructure)

## 2. Provision AWS Resources

Provision the AWS infrastructure required to run the CI/CD pipeline and Kubernetes workloads. The setup uses an EC2 instance for Jenkins and an Amazon EKS cluster as the deployment target. Verify that the EKS cluster and its worker nodes are available before deploying applications.

**Evidence:** AWS resource configuration and provisioning screenshots.

<img width="1861" height="748" alt="image" src="https://github.com/user-attachments/assets/13db2a3d-22f1-4f47-b360-793ed40db2f8" />

<img width="1862" height="961" alt="image" src="https://github.com/user-attachments/assets/2367cbeb-f89c-4d0f-aa1e-081ff22fd23a" />

<img width="1827" height="967" alt="image" src="https://github.com/user-attachments/assets/7c6e80dd-55d9-4f3e-b611-b56f4e890aa4" />

<img width="1854" height="791" alt="image" src="https://github.com/user-attachments/assets/50980022-f39c-4165-bd50-5aed551232ec" />

<img width="1210" height="189" alt="image" src="https://github.com/user-attachments/assets/83977664-e820-4985-8f9c-bc7afffbbf1d" />

<img width="1029" height="271" alt="image" src="https://github.com/user-attachments/assets/1e648269-8240-4b59-a6bb-bc565feaf295" />



## 3. Install Docker and Jenkins

Install Docker to support container image builds and Jenkins to automate the build and deployment workflow. Jenkins runs on the EC2 instance and executes pipeline stages such as source checkout, application build, container image creation, and publishing. Confirm that the Jenkins service is running and that its web interface is accessible.

**Evidence:** Docker and Jenkins installation screenshot.

**Screenshot 3.1 - Docker and Jenkins setup evidence: records the installation or service verification performed on the EC2 host.**

<img width="1286" height="437" alt="image" src="https://github.com/user-attachments/assets/079d0268-c818-41ee-b359-7520ef3cfa2d" />


## 4. Configure Azure DevOps CI/CD

Configure a Jenkins pipeline connected to the application repository. The pipeline automates the steps required to build and package the application, produce a Docker image, and publish it to the configured container registry. The deployment workflow can then update the Kubernetes manifests in Git so that Argo CD detects the desired application version.

Review the Jenkins console output and stage results to confirm that each configured stage completes successfully. The screenshots below document the pipeline configuration and execution.

<img width="958" height="132" alt="image" src="https://github.com/user-attachments/assets/5a5cd60b-77aa-4607-8b26-baf1c5238613" />


## 5. Deploy Application to AKS
Install Argo CD inside the Amazon EKS cluster to manage Kubernetes deployments using GitOps. Although `kubectl` commands may be executed from EC2, Argo CD itself runs as Kubernetes workloads on EKS worker nodes.

Configure an Argo CD Application to reference the repository path containing the Kubernetes manifests. Argo CD compares the desired state stored in Git with the live state in EKS and synchronizes changes according to the application's sync policy. Verify that the application reaches **Synced** and **Healthy** status and that its pods are running.

<img width="922" height="112" alt="image" src="https://github.com/user-attachments/assets/4fc9dbb7-d4c7-467c-83c2-9289134e8036" />

<img width="1906" height="321" alt="image" src="https://github.com/user-attachments/assets/8314d88c-6e48-410a-8928-531039141efb" />


## 6. Set Up Prometheus and Grafana to Monitor EKS Resources

Deploy Prometheus and Grafana for observability of the EKS environment. Prometheus collects metrics from Kubernetes components and configured exporters, while Grafana provides dashboards for exploring resource usage and workload health.

Use the dashboards to inspect relevant metrics such as CPU usage, memory consumption, and pod or node status. Verify that Prometheus targets are healthy and that Grafana can query the configured Prometheus data source.

<img width="1568" height="539" alt="image" src="https://github.com/user-attachments/assets/7b41d732-21ae-4e04-aae0-a98a3f7f4917" />

<img width="988" height="183" alt="image" src="https://github.com/user-attachments/assets/5f6f32e5-29f1-4fad-8495-69374eb6b2ed" />

<img width="889" height="136" alt="image" src="https://github.com/user-attachments/assets/b69ce480-c761-4a4b-a00c-3ecaffe4daf5" />

<img width="1905" height="774" alt="image" src="https://github.com/user-attachments/assets/72a7c555-3852-4f0d-ad9a-add2a178bf35" />

<img width="1314" height="71" alt="image" src="https://github.com/user-attachments/assets/85eac455-26d9-4d7e-b2c5-e653fe66c027" />
<img width="1871" height="902" alt="image" src="https://github.com/user-attachments/assets/9e6e66ca-5d4c-4a30-9585-8fa58276de84" />




