# Homelab Roadmap — where this is going

This is the **target** shape of the project, not its current state. It's here so
the direction is written down. It is **not** a to-do list of folders to create now.

**The one rule for this repo:** a folder is created the moment its first real file
exists, never before. Empty folders lie to anyone who opens the repo (an
interviewer clicks `soc/detections/`, finds nothing, and the repo reads as plans
without work). The tree below grows *out of* the work, one rung at a time.

## Current state (what actually exists)

- `azure/01-secure-network-nsg-asg/` — Rung A, Secure Network (VNet/subnets/NSG). ✅
- `azure/02-identity-rbac/` — Rung B, Identity & RBAC. ◀ in progress
- `kubernetes/web-app/`, `scripts/`, `docs/` — real, with content.

## The ladder (each rung adds its folder when it has real work)

```
A Secure Network ✅ → B Identity & RBAC ◀ → C Secrets → D Logging → E Posture → F IaC → G SIEM/Wazuh
```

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
