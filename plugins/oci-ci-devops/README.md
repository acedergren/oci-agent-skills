# OCI CI & DevOps (`oci-ci-devops`)

A curated Cursor plugin for DevOps and CI/CD infrastructure on Oracle Cloud Infrastructure (OCI) — tailored for managing self-hosted CI runners, OCI compute, networking, container registry, IAM, observability, Terraform landing zones, and FinOps.

Upstream components are sourced from:
- [oracle/mcp](https://github.com/oracle/mcp/tree/main/src) (UPL-1.0)
- [oracle/skills](https://github.com/oracle/skills/tree/main/oci) (UPL-1.0)

## Prerequisites

- `uvx` (from [uv](https://docs.astral.sh/uv/)) installed on `PATH`
- OCI configuration at `~/.oci/config` (default profile `DEFAULT`) or environment variables:
  - `OCI_CONFIG_PROFILE` — optional profile override (defaults to `DEFAULT`)
  - `OCI_CONFIG_FILE` — optional config path override (defaults to `~/.oci/config`)
  - `OCI_REGION` — optional region override (e.g., `eu-frankfurt-1`)
  - `OCI_PRICING_DEFAULT_CCY` — optional currency for `oci-pricing` (e.g., `USD`, `EUR`, `SEK`)
- `oci` CLI installed on `PATH` for `oci-api` (OCI CLI MCP server) and OKE helper scripts

All MCP servers inherit `OCI_CONFIG_PROFILE` and `OCI_CONFIG_FILE` from the host environment and fall back cleanly to `DEFAULT` and `~/.oci/config`. No secrets or OCIDs are hardcoded in this plugin.

## Included MCP Servers (17)

Every server below is published on PyPI and launched over stdio via `uvx`:

| MCP Server Key | PyPI Package | Purpose for CI / DevOps |
| --- | --- | --- |
| `oci-api` | `oracle.oci-api-mcp-server` | OCI CLI MCP server (general OCI operations & fallback for Vault/KMS, Resource Manager, Bastion, Artifacts) |
| `oci-cloud` | `oracle.oci-cloud-mcp-server` | OCI Python SDK MCP server |
| `oci-compute` | `oracle.oci-compute-mcp-server` | Compute instances, shapes, VNICs, and lifecycle (self-hosted CI runners) |
| `oci-compute-instance-agent` | `oracle.oci-compute-instance-agent-mcp-server` | Run commands & inspect instance agent plugins on runner VMs without SSH |
| `oci-networking` | `oracle.oci-networking-mcp-server` | VCNs, subnets, NSGs, security lists, route tables, and gateways |
| `oci-load-balancer` | `oracle.oci-load-balancer-mcp-server` | L7 Load Balancers for webhook ingress and services |
| `oci-network-load-balancer` | `oracle.oci-network-load-balancer-mcp-server` | L4 Network Load Balancers |
| `oci-identity` | `oracle.oci-identity-mcp-server` | Compartments, IAM policies, dynamic groups, and identity inspection |
| `oci-object-storage` | `oracle.oci-object-storage-mcp-server` | Build caches, runner images, CI artifacts, and Terraform state buckets |
| `oci-registry` | `oracle.oci-registry-mcp-server` | OCI Container Registry (OCIR) repositories and container images |
| `oci-monitoring` | `oracle.oci-monitoring-mcp-server` | OCI Monitoring metrics and alarms for runner health |
| `oci-logging` | `oracle.oci-logging-mcp-server` | OCI Logging search and log groups for troubleshooting |
| `oci-resource-search` | `oracle.oci-resource-search-mcp-server` | Fast cross-resource queries across compartments (find orphaned runners/volumes) |
| `oci-limits` | `oracle.oci-limits-mcp-server` | Service limits and quota checks when scaling ephemeral runners |
| `oci-cloud-guard` | `oracle.oci-cloud-guard-mcp-server` | Cloud Guard security posture, detectors, and problems |
| `oci-usage` | `oracle.oci-usage-mcp-server` | OCI Usage & cost analysis for CI FinOps |
| `oci-pricing` | `oracle.oci-pricing-mcp-server` | Public OCI SKU pricing lookups for runner shape sizing |

## Included Skills (8)

| Skill | Upstream Source | Purpose |
| --- | --- | --- |
| `oci` | `oracle/skills/oci/SKILL.md` (adapted router) | Domain router and safety/discovery workflow for the bundled OCI CI/DevOps skills |
| `build-oci-iam-main-tf` | `oci-landing-zone-terraform-module/terraform-oci-modules-iam-skill` | OCI IAM Terraform configuration generator (compartments, policies, dynamic groups) |
| `oci-networking-landing-zones` | `oci-landing-zone-terraform-module/terraform-oci-modules-networking-skill` | OCI Networking Terraform configuration generator (VCNs, subnets, NSGs, gateways) |
| `build-oci-security-zones-main-tf` | `oci-landing-zone-terraform-module/terraform-oci-module-security-zone-skill` | OCI Security Zones Terraform configuration generator |
| `oci-functions-deploy` | `functions/oci-functions-deploy` | Deploying OCI Functions (serverless CI webhooks and automation) |
| `oci-functions-troubleshoot` | `functions/oci-functions-troubleshoot` | Diagnosis-first troubleshooting for OCI Functions |
| `oke-cluster-generator` | `oke/skills/oke-cluster-generator` | Generating OKE Terraform stacks and Resource Manager templates |
| `oke-troubleshooter` | `oke/skills/oke-troubleshooter` | Root-causing OKE cluster, pod networking, DNS, OCIR, and ingress issues |

## Included Rules (1)

- `rules/oci-ci-devops.mdc` — Compartment/region discipline, read-before-write discovery, quota/cost checks, hard-limit approval gates, and secret hygiene.

## Excluded Upstream Components

Excluded to keep the plugin focused on CI/CD and DevOps infrastructure:

- **From `oracle/mcp/src` (20 excluded):**
  - `common` (shared Python library, not an MCP server)
  - `oci-support-mcp-server` (not yet published to PyPI — HTTP 404 at build time)
  - `oci-javascript-mcp-server` (non-PyPI JS server)
  - Database & data-platform servers: `dbtools-mcp-server`, `mysql-mcp-server`, `oci-database-mcp-server`, `oci-db-observability-mcp-server`, `oci-postgresql-runtime-mcp-server`, `oci-recovery-mcp-server`, `oracle-data-studio-mcp-server`, `oracle-db-doc-mcp-server`, `oracle-db-mcp-java-toolkit`, `oracle-goldengate-mcp-server`, `oci-opensearch-mcp-server`
  - Enterprise DR / migration / SaaS / AI / IoT servers: `oci-full-stack-disaster-recovery-mcp-server`, `oci-migration-mcp-server`, `oci-faaas-mcp-server`, `oci-document-understanding-mcp-server`, `oci-iot-mcp-server`, `oci-speech-mcp-server`
- **From `oracle/skills/oci` (9 excluded):**
  - Database & Exadata: `basedb`, `exacc`, `exadb-d`, `exadb-xs`, `build-oci-exadata-database-main-tf`
  - GenAI & IoT: `enterprise-ai`, `oci-iot-platform`
  - Niche OKE telco/HPC secondary-VNIC networking: `oke-gva-deployer`, `oke-multihome-deployer`

## Installation

### Local Cursor use
Copy or symlink this directory to `~/.cursor/plugins/local/oci-ci-devops/`.

### Publishing to GitHub / Grok Bot
Push this directory as a standalone plugin repo (or add it under a multi-plugin marketplace repository with a `.cursor-plugin/marketplace.json` entry pointing to `oci-ci-devops`).

## License

Universal Permissive License (UPL), Version 1.0 — see `LICENSE`.
