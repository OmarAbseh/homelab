# Homelab

A self-hosted cloud-security and infrastructure lab I run on a single Linux host. I use it to learn and practice containers, Kubernetes, monitoring, and security operations.

This repos purpose is documenting the lab: every service has a manifest or script here, so the whole thing can be rebuilt from these files.

## Current state (verified 5 Nov 2026, updated 28 Nov)

| Layer | What is running | Status |
|---|---|---|
| Host | Kali Linux, Intel i7-10750H, 32 GB RAM | up |
| Container runtime | Docker | installed |
| Orchestration | k3s (single-node Kubernetes), v1.37.1 | healthy, 1 node Ready |
| Workload | `web-app` (nginx:alpine), 1 replica | running |
| Image security | Trivy image scan + remediation: nginx went from 124 High/Critical CVEs to 3 by switching to `nginx:alpine` | done |
| Local AI | Ollama (llama3.1:8b, llama3.2:3b, qwen2.5:14b) | running as a service |
| Ingress | Traefik (ships with k3s), reachable on the LAN | running |

this is an early lab. The Kubernetes workload is a single nginx pod, and monitoring and SIEM layers are planned, not yet built.

## Architecture

```mermaid
flowchart TD
    subgraph HOST["Kali Linux host (i7-10750H, 32GB RAM)"]
        OLLAMA["Ollama\nlocal LLMs\nsystemd service"]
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
    IPAD["iPad (planned dashboard)"] -.planned.-> TRAEFIK
```

## Repo layout

```
homelab/
├── README.md                     this file
├── kubernetes/
│   └── web-app/
│       ├── deployment.yaml       the nginx workload, as code
│       └── service.yaml          exposes it inside the cluster
├── docs/
│   └── 01-current-state.md       full inventory and how it was verified
└── scripts/                      health checks and helpers
```


## Roadmap

Done
- Image vulnerability scanning with Trivy, and remediation (see `docs/02-container-security-trivy.md`).

Built next
1. A dashboard (Homarr or Homepage) to see every service in one place, reachable from the iPad.
2. Monitoring: Prometheus and Grafana.
3. A SIEM layer (Wazuh or Security Onion) for log collection and detection.
4. Network segmentation and a firewall (pfSense).

Each layer gets its own folder and a short write-up before it is called done.
