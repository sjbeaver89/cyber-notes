# Study Guide

## Network troubleshooting
Start close and work outward. Wherever it breaks is where to look.

| Test | If this fails first |
|---|---|
| `ping 127.0.0.1` | The computer itself |
| Ping the gateway | Wi-Fi, cable, or local network |
| `ping 8.8.8.8` | Internet connection |
| `ping google.com` | DNS |

Some networks block ping, so a failure is a clue, not proof.

**Where do I start?**
1. One person or everybody?
2. Is it on and plugged in?
3. What changed?
4. Can I swap one thing?
5. What does the error say?
6. Still stuck? Escalate with what I tried.

## Networking words
- **DNS:** turns names into IP addresses
- **DHCP:** hands out IP addresses
- **DHCP reservation:** a device always gets the same address
- **Rogue DHCP:** an unapproved device handing out addresses, like a home router
- **DHCP snooping:** the switch only trusts the real DHCP server
- **NAT:** many private addresses share one public address
- **Trunk port:** a switch port that carries several VLANs
- **Access port:** carries one VLAN to one device
- **Man-in-the-middle:** all the traffic goes through the attacker first

## IT words
- **GPO:** rules applied automatically to users or computers
- **Tenant:** an organization's own space in a shared cloud, like an apartment
- **On-prem:** equipment kept in house instead of the cloud
- **SSO:** one sign-in for many apps
- **MDM:** managing devices remotely, including wiping them
- **RDP:** remote desktop, port 3389
- **Least privilege:** only the access you need to do your job
- **EOL:** no more patches or fixes

## Security tools
- **EDR:** watches computers
- **SIEM:** collects and searches logs, like Splunk
- **PSA:** tickets and billing

## MITRE ATT&CK
A dictionary of attacker tricks.
- **Tactic:** why they did it
- **Technique:** how they did it
- "They used a **spearphishing link** to get **initial access**."

## Responding to an attack
Ask: what gets worse if I wait?
1. Stop the damage
2. Lock them out
3. Save evidence
4. Search for who else was hit
5. Clean up and write it down

Tell the team as soon as I know it's real.

## Explaining my answer
"I knew it was ___ because ___."

## Quiz me
<details><summary>I can ping 8.8.8.8 but not google.com. What's wrong?</summary>DNS</details>
<details><summary>What's the difference between a tactic and a technique?</summary>Tactic is why, technique is how</details>
<details><summary>A stolen account asked for a payment that goes out at noon. What's first?</summary>Call and stop the payment</details>
<details><summary>Some laptops have 192.168.1.x and the rest have 10.20.x.x. What do I suspect?</summary>A rogue DHCP server</details>
<details><summary>Which tool watches computers, EDR or SIEM?</summary>EDR</details>
