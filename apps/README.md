# Argo CD Configuration

This repository contains the Argo CD GitOps configuration, managed through Kubernetes manifests.

## AppProjects

AppProjects are defined as independent Kubernetes manifests under `ApplicationProjects/`.

Deploy or update:

```bash
kubectl apply -f ApplicationProjects/
```

## Applications

Each Argo CD Application is defined in an independent Kubernetes manifest under `Application/`.

Applications reference their deployment sources directly, without using the `argocd-apps` Helm chart to generate Application resources.

Deploy or update:

```bash
kubectl apply -f Application/
```

## Workflow

1. Add or modify the corresponding YAML manifests.
2. Commit and merge changes.
3. Apply the manifests to the cluster:

```bash
kubectl apply -f ApplicationProjects/
kubectl apply -f Application/
```