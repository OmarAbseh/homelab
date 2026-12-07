# 03 - SIEM and Wazuh

## What is a SIEM?

A SIEM (Security Information and Event Management) is a central place that collects logs and events from
the machines you monitor, stores them so you can search them, and raises alerts on security-relevant
activity.

A standard SIEM has three components:
- **Manager:** where the data is analysed and checked against detection rules, benchmarks and vulnerabilities.
- **Indexer:** where the data is stored and categorised by attributes like timestamp, event time and source IP, so it can be searched fast. Wazuh uses OpenSearch for this.
- **Dashboard:** the web UI where it all comes together and you view the logs, alerts and monitors.

## The agent

The Wazuh agent sits on the endpoint you want to watch. It collects logs, checks files for changes, runs
security scans, and reports back to the manager.

It connects to `127.0.0.1` because the manager runs in Docker on the same host, and the manager's ports
are published from the container out to the host. So from the agent's side, `127.0.0.1:1514` is forwarded
into the manager container. The container's own internal IP (like `172.18.0.x`) is on Docker's private
network, so the host cannot reach it directly.

## Approach

1. Bumped `vm.max_map_count` to 262144 so the indexer (OpenSearch) has enough memory-map slots to start. The Linux default is too low and the indexer would crash on boot.
2. Cloned the wazuh-docker repo, generated the TLS certificates, and brought up the single-node stack (manager + indexer + dashboard) with docker-compose.
3. Installed the Wazuh agent on my Kali host and pointed it at the manager.

**The version lesson:** I first deployed the 4.9 stack, but the agent apt package installed 4.14. I thought
that would be fine, but Wazuh needs the agent to be the same version as the manager or older, never newer.
It broke, and the dashboard threw filter parse errors. I fixed it by upgrading the whole stack (manager,
indexer, dashboard) to 4.14.11 to match the agent. After that the agent connected and reported cleanly.

## What it detected

Once the agent was reporting, I tested detection by running failed sudo logins with a wrong password.
Wazuh caught them, and better, it correlated them:
- the individual `unix_chkpwd` / PAM password failures came in at rule level 5,
- then Wazuh raised rule 5404, "Three failed attempts to run sudo", at level 10. That is one
  higher-severity alert built out of the individual failures. That correlation is the point of a SIEM:
  it turns separate low-level events into one "something is wrong here" alert a SOC analyst would triage.

It also did two things automatically the moment the agent first connected:
- ran a CIS Benchmark scan (SCA) on the host, which scored 45% and listed every failing control (shadow group, duplicate UIDs/GIDs, root PATH integrity, and so on),
- and ran vulnerability detection against my installed packages, flagging CVEs.

## Screenshots

The Wazuh agent running on the Kali host (`systemctl status wazuh-agent`, active with all daemons up):

![Wazuh agent active on the Kali host](../Pics/Kali-wazuh-agent.png)

The Threat Hunting view in the dashboard, filtered to this agent. The individual `unix_chkpwd` / PAM
failures come in at level 5, and Wazuh correlates them into rule 5404, "Three failed attempts to run
sudo", at level 10:

![Wazuh Threat Hunting showing the failed-sudo correlation](../Pics/Threats.png)


## Custom detection rule

The built-in rules catch a lot, but detection engineering means writing your own for the things they do
not cover. Custom rules go in `local_rules.xml` on the manager, and they use rule IDs from 100000 up (the
user range, so they do not collide with Wazuh's built-in rules).

I wrote a simple one to prove the workflow end to end:

```xml
<group name="local,custom,">
  <rule id="100100" level="12">
    <match>OMAR_SOC_TEST</match>
    <description>Custom rule fired: OMAR_SOC_TEST marker detected in logs.</description>
  </rule>
</group>
```

It fires at level 12 whenever a log line contains `OMAR_SOC_TEST`. I added it to the manager, restarted
the manager so it loaded, then triggered it from the host with `logger "OMAR_SOC_TEST simulated
unauthorized access"`. My agent reads the systemd journal, so the message went journal -> agent -> manager,
matched my rule, and the alert showed up in the dashboard at level 12:

![My custom rule firing at level 12](../Pics/custom_rule.png)

One thing I hit: appending the rule with `docker exec` needed the `-i` flag, otherwise the text I piped in
never reached the container and nothing got added.

The rule is saved in this repo at `security/wazuh/local_rules.xml`, so it is version-controlled and not
just living inside the container.



## Conclusion

The SIEM was the most interesting part of this project. I like the side of security where you find
vulnerabilities and fix them, and this ties earlier work together: Trivy showing container vulnerabilities,
CloudNova automating cloud configuration checks and CIS vulnerability management, and now Wazuh doing log
detection, CIS benchmarking and host vulnerability detection on a real machine.
