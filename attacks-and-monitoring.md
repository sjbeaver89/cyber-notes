# Attacks and Monitoring

**Big idea:** Hacking is finding something a system shouldn't allow. Monitoring is spotting the trail it leaves.

## Logs vs. Wireshark
- **Log:** written record of events, like a sign-in sheet
- **Wireshark:** the actual traffic, like camera footage

## Password attacks
- **Password guessing:** many passwords on the same account, fast
- **Password spraying:** the same password on many accounts, slow, to avoid lockouts
- **Defenses:** MFA, lockouts, blocking common passwords, alerts by IP

## Port scans
One computer tries many ports to see what's open. Nmap does this.
- **SYN, ACK:** open
- **RST:** closed
- **No reply:** filtered, probably a firewall

## Ports to know
| Port | Service | Notes |
|---|---|---|
| 21 | FTP | Plain text |
| 22 | SSH | Encrypted |
| 23 | Telnet | Plain text, use SSH instead |
| 25 | SMTP | Email |
| 80 | HTTP | Plain text |
| 443 | HTTPS | Encrypted |

## After they get in
- **Persistence:** how they keep access (new admin account, scheduled task, cron job)
- **C2 (command and control):** how they send orders
- **Beaconing:** an infected computer checking in on a steady schedule

## Alerts
- **False positive:** alert, but no attack
- **False negative:** attack, but no alert
- **Alert fatigue:** so many alerts that people start ignoring them

## If I find an attack
1. Contain it
2. Save evidence
3. Investigate what was touched
4. Remove it and fix the way in
