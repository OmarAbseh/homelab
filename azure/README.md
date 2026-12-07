# Azure labs

Hands-on Azure, built on the CLI, Portal.  Each folder is one lab with its own write-up:
what I built, the commands, the errors I hit, and what I proved.

Working toward AZ-104, then AZ-500 / SC-200.

## Labs
- [01 - Secure network (NSG + ASG + segmentation)](01-secure-network-nsg-asg/README.md) - done. Two-tier VNet, NSG least-privilege (SSH locked to my IP), private backend tier reachable only from the web tier, ASG role-based rules, verified with Network Watcher.
- [02 - Identity and RBAC (IAM)](02-identity-rbac/README.md) - done. Custom Entra role cloned from Reader with a NotActions rule, found RBAC is additive (a broader role granted elsewhere still applies), least privilege.
- [03 - Key Vault](03-key-vault/README.md) - done. Management plane vs data plane (Owner cannot read a secret), Secrets Officer vs Secrets User least-privilege split, and the vault network firewall as a second independent gate on top of RBAC.
- [04 - Logging and monitoring](04-logging-monitoring/README.md) - done. Log Analytics workspace, diagnostic settings piping Key Vault audit logs in, and KQL to query who read which secret, when and from where.

Next: rung E (posture / Defender for Cloud), then IaC with Terraform. Working toward AZ-104, then AZ-500 / SC-200.
