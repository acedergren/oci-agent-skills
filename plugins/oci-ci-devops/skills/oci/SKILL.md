---
name: oci
description: Oracle Cloud Infrastructure routing and operational guidance for CI/CD and DevOps infrastructure, including IAM Terraform modules, networking landing zones, Security Zones, OCI Functions deployment and troubleshooting, and OCI Kubernetes Engine (OKE) cluster generation and root-cause troubleshooting. Use when designing, operating, or troubleshooting OCI infrastructure, compartments, VCNs, NSGs, runner compute, OCIR, Functions, or OKE.
---

# Oracle Cloud Infrastructure CI & DevOps Skills

Use this domain router for practical Oracle Cloud Infrastructure CI/CD and DevOps operations.

## How to Use This Domain

1. Match the task to the smallest bundled skill below and load it before acting.
2. Prefer live read-only discovery via the bundled OCI MCP servers (`oci-resource-search`, `oci-compute`, `oci-networking`, `oci-identity`, `oci-limits`, `oci-monitoring`, `oci-logging`, `oci-api`) before proposing or applying changes.
3. Never mutate OCI resources, apply Terraform, change IAM policies/keys, or delete runner infrastructure without explicit authorization.

## Bundled OCI Skills

| Skill | Use When |
| --- | --- |
| `build-oci-iam-main-tf` | Generating OCI IAM Terraform configurations (compartments, groups, dynamic groups, policies, Identity Domains) using the OCI Landing Zone IAM module. |
| `oci-networking-landing-zones` | Generating OCI networking Terraform configurations (VCNs, subnets, route tables, gateways, NSGs, security lists) using the OCI Landing Zone networking module. |
| `build-oci-security-zones-main-tf` | Generating OCI Security Zone recipes and Security Zones Terraform configurations. |
| `oci-functions-deploy` | Deploying serverless OCI Functions (e.g., CI webhooks, automation handlers) locally or into OCI. |
| `oci-functions-troubleshoot` | Diagnosing OCI Functions build, invoke, IAM, or networking failures with a diagnosis-first workflow. |
| `oke-cluster-generator` | Scaffolding an OKE (OCI Kubernetes Engine) Terraform stack, ORM schema, or Resource Manager template. |
| `oke-troubleshooter` | Root-causing OKE cluster, node pool, pod networking, DNS, OCIR image pull, ingress, or Workload Identity issues. |

## Bundled OCI MCP Servers

- **General CLI & SDK:** `oci-api` (OCI CLI fallback for Vault/KMS, Resource Manager, Bastion, Artifacts), `oci-cloud` (OCI Python SDK)
- **Compute & Containers:** `oci-compute`, `oci-compute-instance-agent`, `oci-registry` (OCIR)
- **Networking & Ingress:** `oci-networking`, `oci-load-balancer`, `oci-network-load-balancer`
- **Identity & Security:** `oci-identity`, `oci-cloud-guard`
- **Storage & Discovery:** `oci-object-storage`, `oci-resource-search`, `oci-limits`
- **Observability & FinOps:** `oci-monitoring`, `oci-logging`, `oci-usage`, `oci-pricing`
