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

**Evidence:** Monitoring installation, configuration, and dashboard screenshots.

**Screenshot 6.1 - Monitoring evidence 1: records Prometheus/Grafana installation or initial configuration.**

<img width="985" height="257" alt="image" src="https://github.com/user-attachments/assets/8594b982-379a-4411-987b-2cda61328b86" />

**Screenshot 6.2 - Monitoring evidence 2: captures a command output or status check for monitoring components.**

<img width="1275" height="159" alt="image" src="https://github.com/user-attachments/assets/f1a32a34-0aef-40a9-9274-4f5dda78211f" />

**Screenshot 6.3 - Monitoring evidence 3: documents an additional monitoring configuration or readiness check.**

<img width="1275" height="159" alt="image" src="https://github.com/user-attachments/assets/a24f04c4-57c4-40ab-b707-80ce16495568" />

**Screenshot 6.4 - Monitoring evidence 4: captures the monitoring interface or dashboard used to inspect EKS metrics.**

<img width="1902" height="928" alt="image" src="https://github.com/user-attachments/assets/8373f9c1-93e0-4426-96c3-c19fb9b36a58" />

**Screenshot 6.5 - Monitoring evidence 5: records a monitoring-related command or resource verification.**

<img width="1534" height="164" alt="image" src="https://github.com/user-attachments/assets/6a029d38-a7cd-4f30-8c01-a630c25fd06d" />

**Screenshot 6.6 - Monitoring evidence 6: captures the Grafana or Prometheus view used to examine workload health.**

<img width="1911" height="981" alt="image" src="https://github.com/user-attachments/assets/90b86228-30e9-454c-b22d-63e862e0ae50" />
