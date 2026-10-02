# ReportPortal Helm Chart

The ReportPortal Helm Chart provides a convenient and efficient way to deploy ReportPortal, an open-source reporting platform for test automation. With this Helm Chart, users can easily set up and manage ReportPortal instances within Kubernetes clusters, streamlining the process of generating comprehensive test reports and analytics.

**Key Features:**

- Simplified deployment: Helm Charts automate the deployment process, reducing setup time and complexity.
- Customization: Users have the flexibility to customize configurations to suit their specific requirements.
- Seamless integration: ReportPortal integrates seamlessly with various testing frameworks and tools, allowing for comprehensive test reporting and analysis.

Whether you're a software tester, developer, or QA engineer, the ReportPortal Helm Chart offers a convenient solution for harnessing the power of ReportPortal within your Kubernetes environment.

---

# Kubernetes installation guides

This directory contains installation and configuration guides for ReportPortal on Kubernetes. The Helm chart is in [reportportal/](../reportportal); default values are in [reportportal/values.yaml](../reportportal/values.yaml).

---

## Migration (read this first)

> **Start here** — Use these guides to migrate between ReportPortal versions before installing or upgrading.

- [Migration to 25.x](https://github.com/reportportal/kubernetes/wiki/Migration-v25)
- [Migration to 26.x](https://github.com/reportportal/kubernetes/wiki/Migration-v26)

---

## Installation

- [Install ReportPortal on GKE](gke-install.md)
- [Install ReportPortal on Minikube](minikube-install.md)
- [Helm Pre-upgrade Guide](helm-pre-upgrade.md)
- [Parameters Reference](parameters-reference.md)

---

## Ingress & Networking

- [Gateway API Deployment Guide](gateway-api-deployment-guide.md)
- [AWS Application Load Balancer (ALB) Deployment Guide](alb-deployment-guide.md)
- [Cert-Manager Configuration](cert-manager-config.md)
- [Certificates Management](certificates-management.md)
- [Google Managed Certificates Configuration](gcp-managed-cert-config.md)

---

## Storage

- [Amazon S3 as Binary Storage](Amazon-S3-as-binary-storage.md)
- [Storage Examples](storage-examples.md)

---

## Operations & Observability

- [Audit logs and log collection](audit-logs.md)

---

## Google Kubernetes Engine (GKE) application

Repository wrapper for Google Cloud Platform Marketplace:

[reportportal/gcp-k8s-app](https://github.com/reportportal/gcp-k8s-app)

---

## Feedback

You can provide feedback on these installation guides by [opening an issue](https://github.com/reportportal/kubernetes/issues/new/choose).
