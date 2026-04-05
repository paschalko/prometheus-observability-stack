# Prometheus Observability Stack on EKS

Production-grade Kubernetes monitoring stack deployed on AWS EKS using Terraform and Helm.

## Stack

- **EKS** — Managed Kubernetes cluster on AWS
- **Prometheus** — Metrics collection and storage
- **Grafana** — Metrics visualisation and dashboards
- **Alertmanager** — Alert routing and notifications
- **Helm** — Package management for Kubernetes

## Architecture

- EKS cluster with 2 x t3.medium worker nodes across 2 availability zones
- Prometheus scrapes metrics from all nodes and pods automatically
- Grafana pre-loaded with Kubernetes dashboards out of the box
- Remote state stored in S3 with DynamoDB locking

## Project Structure

prometheus-observability-stack/
├── main.tf
└── modules/
└── eks/

## Usage
terraform init
terraform apply
aws eks update-kubeconfig --name dev-cluster --region eu-west-1
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install prometheus prometheus-community/kube-prometheus-stack --namespace monitoring --create-namespace
kubectl --namespace monitoring port-forward deployment/prometheus-grafana 3000

## Cost

| Resource | Cost |
|----------|------|
| EKS Control Plane | $0.10/hour |
| 2 x t3.medium nodes | ~$0.17/hour |
| **Total** | **~$0.27/hour** |

> Always run `terraform destroy` when not in use.