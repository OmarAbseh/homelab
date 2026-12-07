# Homelab Roadmap — where this is going

This is the **target** shape of the project, not its current state. It's here so
the direction is written down. It is **not** a to-do list of folders to create now.

**The one rule for this repo:** a folder is created the moment its first real file
exists, never before. Empty folders lie to anyone who opens the repo (an
interviewer clicks `soc/detections/`, finds nothing, and the repo reads as plans
without work). The tree below grows *out of* the work, one rung at a time.

## Current state (what actually exists)

Azure (cloud half):
- `azure/01-secure-network-nsg-asg/` — Rung A, Secure Network (VNet/subnets/NSG/ASG). ✅
- `azure/02-identity-rbac/` — Rung B, Identity & RBAC (Entra, custom roles). ✅
- `azure/03-key-vault/` — Rung C, Key Vault (management vs data plane, network firewall). ✅
- `azure/04-logging-monitoring/` — Rung D, Logging & Monitoring (Log Analytics, KQL). ✅

On-prem half:
- `kubernetes/web-app/`, `scripts/` — real, with content.
- `docs/01-current-state.md`, `docs/02-container-security-trivy.md` — k3s + Trivy work.
- `docs/03-siem-wazuh.md` — **Wazuh SIEM running** (manager + indexer + dashboard in Docker, agent on the host, live detections). The SIEM/Wazuh rung landed early on the on-prem side.

(The Wazuh stack itself is deployed from the upstream `wazuh-docker` clone, which is gitignored; the write-up and config live here.)

## The ladder (each rung adds its folder when it has real work)

```
A Secure Network ✅ → B Identity & RBAC ✅ → C Secrets ✅ → D Logging ✅ → E Posture ◀ → F IaC → G SIEM/Wazuh ✅ (on-prem)
```

Next up: rung E (Posture / Defender for Cloud) on the Azure side, and on-prem Prometheus/Grafana metrics
plus detection engineering (write rules, catch attacks) on the Wazuh side.

## Target architecture (aspiration — do NOT mkdir this yet)

```
homelab/
├── README.md
├── ROADMAP.md
├── CHANGELOG.md
│
├── architecture/
│   ├── diagrams/
│   ├── network-design.md
│   ├── threat-model.md
│   └── security-controls.md
│
├── infrastructure/
│   ├── terraform/
│   │   ├── azure/
│   │   └── modules/
│   ├── networking/
│   ├── docker/
│   └── kubernetes/
│
├── security/
│   ├── wazuh/
│   │   ├── rules/
│   │   └── configurations/
│   ├── hardening/
│   ├── vulnerability-management/
│   └── cloud-security/
│
├── soc/
│   ├── detections/
│   ├── investigations/
│   ├── playbooks/
│   └── dashboards/
│
├── appsec/
│   ├── lab-assessments/
│   ├── sanitized-writeups/
│   └── report-templates/
│
├── automation/
│   ├── scripts/
│   ├── soc-agent/
│   └── tests/
│
├── .github/workflows/
│
└── docs/
    ├── learning-journal/
    ├── troubleshooting/
    ├── assessments/
    └── case-studies/
```
