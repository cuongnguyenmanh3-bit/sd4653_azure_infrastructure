# Azure DevOps Assignment - Implementation Evidence

This document summarizes the implementation of the Azure DevOps workflow, from source control and infrastructure provisioning through CI/CD, AKS deployment, and monitoring. The screenshots are retained as evidence for each stage.

## 1. Source Code Management

The application source code and infrastructure configuration are maintained in separate repositories, so application changes can be managed independently from Azure infrastructure and Kubernetes definitions.

- **Application repository:** https://github.com/cuongnguyenmanh3-bit/sd4653_msa
- **Infrastructure repository:** https://github.com/cuongnguyenmanh3-bit/sd4653_azure_infrastructure

The application has three services: `frontend`, `backend`, and `mongo` (public image `mongo:4.2.0`).

## 2. Provision Azure Resources

Provision the Azure resources required to run the pipeline and Kubernetes workloads: a resource group, an Azure Container Registry (ACR) for images, and an Azure Kubernetes Service (AKS) cluster as the deployment target. Grant AKS permission to pull from ACR, then verify that the worker nodes are `Ready`.

```bash
kubectl get nodes
```

**Evidence:**

> **1.** GitHub repository containing the Terraform infrastructure configuration and state files.

<img width="1861" height="748" alt="image" src="https://github.com/user-attachments/assets/13db2a3d-22f1-4f47-b360-793ed40db2f8" />

> **2.** Terraform execution plan showing the AKS cluster to be created and the existing Azure resources being refreshed.

<img width="1862" height="961" alt="image" src="https://github.com/user-attachments/assets/2367cbeb-f89c-4d0f-aa1e-081ff22fd23a" />

> **3.** Terraform apply displaying the planned AKS cluster configuration.

<img width="1827" height="967" alt="image" src="https://github.com/user-attachments/assets/7c6e80dd-55d9-4f3e-b611-b56f4e890aa4" />

> **4.** Terraform apply completing the AKS cluster creation and displaying resource outputs.

<img width="1854" height="791" alt="image" src="https://github.com/user-attachments/assets/50980022-f39c-4165-bd50-5aed551232ec" />

> **5.** Azure CLI listing the container registry, virtual network, and AKS cluster with succeeded status.

<img width="1210" height="189" alt="image" src="https://github.com/user-attachments/assets/83977664-e820-4985-8f9c-bc7afffbbf1d" />

> **6.** AKS credentials configured with `kubectl`, the worker node reported as `Ready`, and Kubernetes namespaces listed.

<img width="1029" height="271" alt="image" src="https://github.com/user-attachments/assets/1e648269-8240-4b59-a6bb-bc565feaf295" />

> **7.** Azure portal resource list showing the AKS cluster, ACR, and virtual network.

<img width="1904" height="654" alt="image" src="https://github.com/user-attachments/assets/c790d7d5-67e9-4095-8afe-852cc503539b" />


## 4. Configure Azure DevOps CI/CD

The CI pipeline builds the `frontend` and `backend` Docker images and pushes them to ACR. The CD pipeline deploys Kubernetes manifests to AKS.

### CI pipeline

Source: [azure-pipelines-ci.yml](https://github.com/cuongnguyenmanh3-bit/sd4653_msa/blob/main/azure-pipelines-ci.yml)

```yaml
trigger:
  branches:
    include:
      - main

pr:
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest

variables:
  dockerRegistryServiceConnection: acr-service-connection
  imageTag: $(Build.BuildId)

stages:
  - stage: CI
    displayName: Build and push application images
    jobs:
      - job: DockerImages
        displayName: Frontend and backend Docker images
        steps:
          - checkout: self

          - task: Docker@2
            displayName: Build frontend
            inputs:
              command: build
              containerRegistry: $(dockerRegistryServiceConnection)
              repository: sd4653/frontend
              Dockerfile: $(Build.SourcesDirectory)/src/frontend/Dockerfile
              buildContext: $(Build.SourcesDirectory)/src/frontend
              tags: |
                $(imageTag)
                latest

          - task: Docker@2
            displayName: Build backend
            inputs:
              command: build
              containerRegistry: $(dockerRegistryServiceConnection)
              repository: sd4653/backend
              Dockerfile: $(Build.SourcesDirectory)/src/backend/Dockerfile
              buildContext: $(Build.SourcesDirectory)/src/backend
              tags: |
                $(imageTag)
                latest

          - task: Docker@2
            displayName: Push frontend
            condition: and(succeeded(), ne(variables['Build.Reason'], 'PullRequest'))
            inputs:
              command: push
              containerRegistry: $(dockerRegistryServiceConnection)
              repository: sd4653/frontend
              tags: |
                $(imageTag)
                latest

          - task: Docker@2
            displayName: Push backend
            condition: and(succeeded(), ne(variables['Build.Reason'], 'PullRequest'))
            inputs:
              command: push
              containerRegistry: $(dockerRegistryServiceConnection)
              repository: sd4653/backend
              tags: |
                $(imageTag)
                latest
```

### CD pipeline

Source: [azure-pipelines-cd.yml](https://github.com/cuongnguyenmanh3-bit/sd4653_azure_infrastructure/blob/main/pipelines/azure-pipelines-cd.yml)

```yaml
trigger:
  branches:
    include:
      - main
  paths:
    include:
      - kubernetes/*

pool:
  vmImage: ubuntu-latest

steps:
- checkout: self

- task: KubectlInstaller@0
  inputs:
    kubectlVersion: latest

- task: KubernetesManifest@1
  displayName: Deploy to AKS
  inputs:
    action: deploy
    connectionType: azureResourceManager
    azureSubscriptionConnection: azure-service-connection
    azureResourceGroup: rg-sd4653-devops
    kubernetesCluster: aks-sd4653
    namespace: sd4653
    manifests: |
      $(Build.SourcesDirectory)/kubernetes/deployment.yaml
      $(Build.SourcesDirectory)/kubernetes/service.yaml
```

**Evidence:**

> **1.** Azure DevOps pipeline editor showing the CI YAML and Docker image build tasks.

<img width="1912" height="952" alt="image" src="https://github.com/user-attachments/assets/37c832c5-222f-4f32-846a-0dfdea87a216" />

> **2.** Azure DevOps build log showing the successful Docker image build and push job.

<img width="1840" height="666" alt="image" src="https://github.com/user-attachments/assets/3dc92101-f633-465b-9b3a-524ce41ac09f" />

> **3.** Azure CLI listing the `frontend` and `backend` repositories in ACR.

<img width="958" height="132" alt="image" src="https://github.com/user-attachments/assets/5a5cd60b-77aa-4607-8b26-baf1c5238613" />


## 5. Deploy Application to AKS

The pipeline deploys the Kubernetes manifests to the `sd4653` namespace on AKS. The `frontend`, `backend`, and `mongo` services are internal (`ClusterIP`), while `msa-service` is exposed through an Azure Load Balancer. Verify that the pods are running and that the application opens using the external IP.

```bash
kubectl get pods -n sd4653
kubectl get svc -n sd4653
```

**Evidence:**

> **1.** Azure DevOps deployment pipeline YAML for installing `kubectl` and deploying manifests to AKS.

<img width="1914" height="957" alt="image" src="https://github.com/user-attachments/assets/e13147ea-b678-4891-8001-76b21ccd73df" />

> **2.** Azure Pipeline deployment job showing successful checkout, `kubectl` setup, and AKS manifest deployment.

<img width="1910" height="674" alt="image" src="https://github.com/user-attachments/assets/9f23e619-8077-41dc-9977-6e18108e3ce6" />

> **3.** Terminal output showing Kubernetes services and their ClusterIP or LoadBalancer addresses.

<img width="922" height="112" alt="image" src="https://github.com/user-attachments/assets/4fc9dbb7-d4c7-467c-83c2-9289134e8036" />

> **4.** Deployed Todo web application opened through the external Azure Load Balancer IP.

<img width="1906" height="321" alt="image" src="https://github.com/user-attachments/assets/8314d88c-6e48-410a-8928-531039141efb" />

## 6. Set Up Prometheus and Grafana to Monitor AKS Resources

Deploy Prometheus and Grafana in the `monitoring` namespace using the `kube-prometheus-stack` Helm chart. Prometheus collects metrics from Kubernetes components and exporters, while Grafana provides dashboards for resource usage and workload health.

```bash
kubectl get pods -n monitoring
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
# In a second terminal
kubectl port-forward -n monitoring svc/monitoring-grafana 3001:80
```

Verify that the application-relevant Prometheus targets are healthy and that Grafana can query the Prometheus data source. Inspect CPU usage, memory consumption, and pod and node status. Some control plane targets may show as down because AKS manages the control plane.

**Evidence:**

> **1.** Helm installation output for deploying the `kube-prometheus-stack` in the `monitoring` namespace.

<img width="1568" height="539" alt="image" src="https://github.com/user-attachments/assets/7b41d732-21ae-4e04-aae0-a98a3f7f4917" />

> **2.** Monitoring namespace pods running successfully after the Helm deployment.

<img width="988" height="183" alt="image" src="https://github.com/user-attachments/assets/5f6f32e5-29f1-4fad-8495-69374eb6b2ed" />

> **3.** Grafana service port-forwarded locally on port `3000`.

<img width="889" height="136" alt="image" src="https://github.com/user-attachments/assets/b69ce480-c761-4a4b-a00c-3ecaffe4daf5" />

> **4.** Grafana metric browser configured with the Prometheus data source.

<img width="1905" height="774" alt="image" src="https://github.com/user-attachments/assets/72a7c555-3852-4f0d-ad9a-add2a178bf35" />

> **5.** Prometheus service port-forwarded locally on port `9090`.

<img width="1314" height="71" alt="image" src="https://github.com/user-attachments/assets/85eac455-26d9-4d7e-b2c5-e653fe66c027" />

> **6.** Prometheus target status page showing Grafana and Alertmanager scrape endpoints as `UP`.

<img width="1871" height="902" alt="image" src="https://github.com/user-attachments/assets/9e6e66ca-5d4c-4a30-9585-8fa58276de84" />

