# Crossplane Compositions

![Crossplane](https://img.shields.io/badge/Crossplane-%3E%3D1.14-blue?logo=crossplane)
![License](https://img.shields.io/badge/License-MIT-green)
![AWS](https://img.shields.io/badge/AWS-Supported-orange)
![GCP](https://img.shields.io/badge/GCP-Supported-blue)

Crossplane Compositions for infrastructure self-service. Enables platform teams to offer cloud resources as Kubernetes-native APIs while maintaining governance, security, and cost controls.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Compositions](#compositions)
- [Claims](#claims)
- [Environment Configs](#environment-configs)
- [RBAC](#rbac)
- [ArgoCD Integration](#argocd-integration)
- [Contributing](#contributing)
- [License](#license)

## Overview

- **Composite Resource Definitions (XRDs)** for cloud-agnostic resource APIs
- **Compositions** with provider-specific implementations (AWS, GCP)
- **Composition Functions** for advanced patching
- **EnvironmentConfigs** for per-environment values
- **Claims** for namespace-scoped self-service
- **ArgoCD Applications** for GitOps deployment

## Prerequisites

- Kubernetes cluster >= 1.28
- Crossplane >= 1.14
- AWS Provider >= 0.43 / GCP Provider >= 0.35
- kubectl with Crossplane CLI plugin

## Project Structure

```
crossplane-compositions/
├── xrds/
│   ├── database.yaml
│   ├── bucket.yaml
│   ├── kubernetes-cluster.yaml
│   └── namespace.yaml
├── compositions/
│   ├── aws-database/
│   ├── aws-s3-bucket/
│   ├── aws-eks-cluster/
│   ├── gcp-database/
│   ├── gcp-gke-cluster/
│   └── generic-namespace/
├── claims/
│   └── examples/
├── environment-configs/
│   ├── dev.yaml
│   ├── staging.yaml
│   └── prod.yaml
├── provider-configs/
├── rbac/
├── argocd/
└── README.md
```

## Quick Start

```bash
helm install crossplane crossplane-stable/crossplane -n crossplane-system --create-namespace
kubectl apply -f provider-configs/
kubectl apply -f xrds/
kubectl apply -f compositions/aws-database/
kubectl apply -f claims/examples/database-claim.yaml
kubectl get claim
```

## Compositions

| Composition | Provider | Resources Created |
|-------------|----------|-------------------|
| **aws-database** | AWS | RDS Instance, Subnet Group, Security Group, Secret |
| **aws-s3-bucket** | AWS | S3 Bucket, Policy, Lifecycle, Encryption |
| **aws-eks-cluster** | AWS | EKS Cluster, Node Group, VPC, IAM |
| **gcp-database** | GCP | Cloud SQL Instance, Database, User, Private IP |
| **gcp-gke-cluster** | GCP | GKE Cluster, Node Pool, Network, IAM |
| **generic-namespace** | K8s | Namespace, Quota, NetworkPolicy, RBAC |

## Claims

```yaml
apiVersion: platform.example.com/v1alpha1
kind: DatabaseClaim
metadata:
  name: my-app-db
  namespace: team-alpha
spec:
  parameters:
    engine: postgresql
    engineVersion: "15"
    size: small
    storage: 20
    highAvailability: false
  compositionSelector:
    matchLabels:
      provider: aws
```

## Environment Configs

```yaml
apiVersion: apiextensions.crossplane.io/v1alpha1
kind: EnvironmentConfig
metadata:
  name: production
data:
  environment: production
  highAvailability: true
  backupRetention: 30
  encryptionEnabled: true
```

## RBAC

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: crossplane-developer
rules:
  - apiGroups: ["platform.example.com"]
    resources: ["databaseclaims", "bucketclaims"]
    verbs: ["get", "list", "create", "update", "delete"]
```

## ArgoCD Integration

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: crossplane-compositions
spec:
  source:
    repoURL: https://github.com/user/crossplane-compositions
    path: compositions/
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

## Contributing

1. Fork the repository
2. Add compositions with XRDs and examples
3. Test with `crossplane beta render`
4. Submit a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
