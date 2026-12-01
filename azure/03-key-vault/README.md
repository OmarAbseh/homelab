# Azure key Vault - secrets, the two permission planes

## What key vault is
> key vaults store secret information like keys, secrets, certificates instead of storing it in the app config or in git and it gets published and commited into the repo we store it safely here where no one without authorization can access it

## Setup

> Vault name: Secrets1, it holds secret [Bigsecret], i have to move region off west europe to sweedencentral because west europe was full and no longer giving resources to free users.
> Used RBAC permission mode, to manage permissions through RBAC rules and assignments
> soft-delete turned on and purge protection off, in this lab it was fine because we dont need to protect purge and retain data anyways its a test lab, keeping soft-delete so data is recoverable, and purge protection off so admins can entirely delete data.  produiction mode it would be soft-delete on + purge protection on.

## The Core idea: management plane vs data plane
> Management plane controls who can manage the vaults, see them, give permissions, and the data plane controle who can see the data stored inside the vault, modify it, delete it.
> The roles Owner/Reader/Contributor act on the managemnt plane where they can see, and give permissions on the vaults, relevant and data-plane roles:
	- Key Vault reader: can read vaults but not the secrets (Management)
	- Key vault contributor: can read vaults and secret names,  but not read secrets (Management)
	- key vault secrets user: can get, list  secrets
	- Key vault secrets officer: can get, list, set secrets

## Discovery: even as Owner of the subscription i could NOT add a secret
> adding a secret as a subscription owner occured in not permissable error "Microsoft.KeyVault/vaults/secrets/setSecret/action
> being a subscription owner is management plane not a data plane so i was not able to add data to the secrets.

## Fix: Key vault secrets officer
> I assigned myself (omar abseh) a key vault secrets officer role inside the Secrets1 vault (scoped down to only this vault)

## Test-reader + key vault secrets user
> I also gave test-reader user a key vaults secrets user, scoped down to vault secrets1 only, which gave him get, list permissions to read the secret value, not just the name.
> Since the RBAC is additive, reader-no-keyvault role made earlier in [02-identity-rbac] never mattered cause rbac gives the permissions additively so test-reader was able to see key-vaults and read secrets since he was assigned Key vault secrets user, reader-no-keyvault was a management plane, key vault secrets user is data plane.


## Network firewall: a second, separate gate
> so to make this even more secure the good practice is to limit key-vaults to a specific Vnet, trusted ips, or azure services. RBAC rule gives me the permission to read it, and the firewall checks if i can even reach it.
> both must pass. Network settings have 3 postures: All networks, selected networks+IPs, private endpoint.
> i locked it to my own public IP, could still read the secret, because i passed both gates, if my ip were removed id be blocked at the network gate layer even as a Secret officer.

