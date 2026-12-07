# Hybrid Cloud-Security Lab

A self-hosted security lab I build and document as I learn cloud and SOC engineering. It is two halves
that make one story: an **on-prem Kubernetes homelab** on a single Linux host, and an **Azure cloud
environment** built hands-on. Everything is written up here so the lab can be rebuilt from these files,
and so the errors and fixes are part of the record, not hidden.

The goal is a hybrid setup where both halves are monitored by a SIEM and managed as code, which is what
real cloud-security and SOC work looks like.

## Current state (updated 6 Dec 2026)

**On-prem homelab**

| Layer | What is running | Status |
|---|---|---|
| Host | Kali Linux, Intel i7-10750H, 32 GB RAM | up |
| Orchestration | k3s single-node Kubernetes | healthy, 1 node Ready |
| Workload | web-app (nginx:alpine), as code | running |
| Image security | Trivy scan + remediation (124 High/Critical CVEs down to 3) | done |
| Local AI | Ollama (llama3.1:8b, llama3.2:3b, qwen2.5:14b) | running |
| **SIEM** | **Wazuh (manager + indexer + dashboard) in Docker, agent on the host** | **running, detecting** |

**Azure (cloud half)** — hands-on labs on the CLI and Portal, torn down after each one to control cost,
working toward AZ-104 then SC-200 / AZ-500:

| Rung | Lab | Status |
|---|---|---|
| A | Secure network (VNet, NSG, ASG, segmentation, Network Watcher) | done |
| B | Identity and RBAC (Entra ID, custom roles, least privilege) | done |
| C | Key Vault (management vs data plane, firewall as a second gate) | done |
| D | Logging and monitoring (Log Analytics, KQL, Key Vault audit query) | done |

The Wazuh SIEM already correlates failed-login attacks into higher-severity alerts, benchmarks the host
against the CIS Linux Benchmark, and tracks CVEs on installed packages. The on-prem and Azure halves are
documented separately for now. Linking them (forwarding Azure logs into the SIEM) is the next big step.

## Repo layout

```
homelab/
├── README.md                 this file
├── ROADMAP.md                the target shape of the project
├── azure/                    Azure labs, one folder per rung, each with its own write-up
│   ├── 01-secure-network-nsg-asg/
│   ├── 02-identity-rbac/
│   ├── 03-key-vault/
│   └── 04-logging-monitoring/
├── kubernetes/
│   └── web-app/              the nginx workload, as code
├── docs/                     on-prem homelab write-ups
│   ├── 01-current-state.md
│   ├── 02-container-security-trivy.md
│   └── 03-siem-wazuh.md
└── scripts/                  health checks and helpers
```

## Where to start
- Cloud security: the `azure/` folder, rungs A to D (each has what I built, the commands, the errors, and what I proved).
- The SIEM: `docs/03-siem-wazuh.md`.
- Container security: `docs/02-container-security-trivy.md`.

## Architecture (on-prem half)

```mermaid
flowchart TD
    subgraph HOST["Kali Linux host (i7-10750H, 32GB RAM)"]
        OLLAMA["Ollama\nlocal LLMs\nsystemd service"]
        subgraph WAZUH["Wazuh SIEM (Docker)"]
            MGR["manager"]
            IDX["indexer (OpenSearch)"]
            DASH["dashboard"]
        end
        AGENT["Wazuh agent\n(on the host)"] --> MGR
        subgraph K3S["k3s single-node cluster"]
            TRAEFIK["Traefik ingress\nLoadBalancer on LAN"]
            COREDNS["CoreDNS"]
            METRICS["metrics-server"]
            STORAGE["local-path-provisioner"]
            WEBAPP["web-app\nnginx deployment"]
            TRAEFIK --> WEBAPP
        end
    end
    LAN["Home network\n192.168.1.0/24"] --> TRAEFIK
```

*(The Azure half is built per-lab and torn down, so it is documented in `azure/` rather than shown as live infrastructure here.)*

## Roadmap

Short version: on-prem metrics (Prometheus + Grafana), then detection engineering on the SIEM (generate
an attack, write a rule, catch it), then the hybrid link (Azure logs into the SIEM). Full target shape in
`ROADMAP.md`.
