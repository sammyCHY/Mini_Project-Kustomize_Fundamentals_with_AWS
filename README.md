# Kustomize Fundamentals on AWS

A course-style project about managing Kubernetes manifests with Kustomize and deploying them to Amazon EKS.

## Learning objectives

- Organize a base configuration and environment-specific overlays.
- Render Kubernetes resources with Kustomize.
- Understand the steps involved in deploying the resulting manifests to EKS and verifying the workload.

The README provides the walkthrough and examples. Confirm the paths, image names, AWS region, and cluster context against the current files before running commands.

## Prerequisites

AWS CLI, `kubectl`, Kustomize, and an EKS environment configured for a test workload. EKS and supporting AWS resources can incur charges; create only what is needed and remove it after the exercise.

## Security

Use AWS profiles or short-lived credentials. Keep secrets out of Git and avoid applying unreviewed examples to shared clusters.

## Project context

A structured learning exercise; no production deployment is claimed.
