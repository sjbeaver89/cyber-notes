# RADIUS and 802.1X

**In my words:** RADIUS verifies who a person is and what they're allowed to access.

## The club version
- **Me:** my laptop or phone
- **Bouncer:** the Wi-Fi access point or switch
- **Manager with the guest list:** the RADIUS server
- **"Everyone gets checked" rule:** 802.1X

## AAA
- **Authentication:** who are you?
- **Authorization:** what can you do?
- **Accounting:** a record of who connected and when

## Shared password vs. 802.1X
- **Shared password (Personal):** if it leaks, you change it for everyone
- **802.1X (Enterprise):** each person or device proves who it is, so you can turn off one account

## Why a SOC analyst cares
RADIUS logs can show which account was on the network at a certain time.
