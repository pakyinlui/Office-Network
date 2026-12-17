# Fault Log (Phase 4)

Method: bottom up. Link, VLAN/trunk, IP/mask/gateway, routing, HSRP, ACL, services.
Each fault was injected, diagnosed from symptoms only, fixed and verified.

| # | Fault | Layer | Key evidence |
|---|---|---|---|
| 1 | Wrong VLAN on access port | VLAN | `ipconfig` showed a Guest address on a Staff PC |
| 2 | Broken trunk between switches | Layer 2 trunk | `show interfaces trunk`, HSRP split brain |
| 3 | Missing default gateway on a PC | IP config | Local ping works, remote pings fail, gateway `0.0.0.0` |
| 4 | Guest ACL missing on a standby router | ACL / HSRP | Guest reached Staff only after failover |
| 5 | Wrong DNS A record | Service | IP ping works, name resolves to wrong address |

---

### Fault 1: Wrong VLAN on an access port
- **Symptom:** PC3 (Staff) got `10.10.30.54` after a renew and could not reach Staff gateway `10.10.10.1`. Ping to the Guest gateway `10.10.30.1` still worked.
- **Steps:**
  1. `ipconfig` on PC3: address and gateway in the Guest subnet.
  2. `ping 10.10.10.1`: unreachable from `10.10.30.4` (Guest ACL applied to a Staff PC).
  3. `ping 10.10.30.1`: replies, so the link and Guest gateway were fine.
  4. `show vlan brief` on SW2: PC3's port in VLAN 30.
- **Root cause:** access port assigned to VLAN 30 instead of 10.
- **Fix:** `switchport access vlan 10`, then `ipconfig /release` and `/renew`.
- **Verification:** PC3 back on `10.10.10.x`, `ping 10.10.10.1` replies. A few early packets were lost to ARP.
- **Prevention:** run `show vlan brief` after any port change.

### Fault 2: Broken trunk between switches
- **Symptom:** PC1 (SW1) could not ping PC4 or PC7 in the same VLAN (timeouts). Timeouts, not "unreachable", because no router was involved.
- **Steps:**
  1. `show standby brief` on R2, R3, R4: two Active routers per VLAN (R2 could not hear R3 and R4).
  2. `show interfaces trunk` on SW1: `Fa0/24` still trunking, which looked healthy.
  3. `show interfaces trunk` on SW2: `Fa0/24` missing.
  4. SW2's console also logged `%SPANTREE-2-BLOCK_PVID_LOCAL: Blocking FastEthernet0/24 on VLAN0001. Inconsistent port type.` The switch itself flagged the mismatch between the two ends.
- **Root cause:** SW2 `Fa0/24` set to access mode. SW1's end was still forced to trunk, so it did not notice.
- **Fix:** `switchport mode trunk` on SW2 `Fa0/24`.
- **Verification:** `Fa0/24` back in the trunk list, one Active router per VLAN.
- **Prevention:** check both ends of a link after any change.

### Fault 3: Missing default gateway on a PC
- **Symptom:** PC0 reached its own subnet (`10.10.10.1`) but not `10.10.20.10` or `203.0.113.10`.
- **Steps:**
  1. `ping 10.10.10.1`: replies (same subnet, no gateway needed).
  2. `ping 10.10.20.10` and `203.0.113.10`: timeout.
  3. `ipconfig`: Default Gateway `0.0.0.0`.
- **Root cause:** no default gateway, so traffic for other subnets had nowhere to go.
- **Fix:** set PC0 back to DHCP (gateway `10.10.10.1`).
- **Verification:** remote pings reply.
- **Prevention:** use DHCP so gateway and DNS are handed out, not typed.

### Fault 4: Guest ACL missing on a standby router
- **Symptom:** after R4 failed, a Guest PC (PC2) could ping a Staff PC (`10.10.10.51`, TTL 127). This is normally blocked.
- **Steps:**
  1. With R4 Active, PC2 to Staff: unreachable from `10.10.30.4`. Looked healthy, but only R4 was being tested.
  2. R4 `Gi0/0` shut down: R2 became Active for VLAN 30.
  3. PC2 to Staff: replies, so isolation was gone.
  4. `show ip interface Gi0/0.30 | include access list`: R2 `not set`, R3 and R4 `GUEST-IN`.
  5. `show access-lists` on R2: ACL still defined, lines 30 and 40 with no matches.
- **Root cause:** `GUEST-IN` was not attached to R2's Guest sub-interface. Hidden while R4 was Active.
- **Fix:** `ip access-group GUEST-IN in` on R2 `Gi0/0.30`, then `no shutdown` on R4.
- **Verification:** with R4 still down, Staff ping blocked (reply from `10.10.30.2`). After R4 returned, blocked from `10.10.30.4`. `show standby brief`: R2 Active VLAN 10, R3 VLAN 20, R4 VLAN 30.
- **Prevention:** apply security config on every redundant router and re-test after forcing a failover.
- **Note:** an earlier test target (`10.10.10.50`) no longer existed after DHCP changes, so a timeout was not an ACL result. Always check the target address first.

### Fault 5: Wrong DNS record
- **Symptom:** `ping 10.10.20.10` worked. `ping files.office.local` timed out.
- **Steps:**
  1. `ping 10.10.20.10`: replies (network and server fine).
  2. `ping files.office.local`: header showed `10.10.20.99`, then timeouts (name resolved, wrong address).
  3. `nslookup files.office.local`: `10.10.20.99` (first query timed out, retry worked).
  4. SRV1 DNS records: `files.office.local` = `10.10.20.99`.
- **Root cause:** the A record pointed to `10.10.20.99` instead of `10.10.20.10`.
- **Fix:** corrected the A record.
- **Verification:** `nslookup` and ping by name both give `10.10.20.10`.
- **Prevention:** test by name and by IP after DNS changes.

---

## Symptom guide

| What you see | Usually means |
|---|---|
| `169.254.x.x` address | DHCP request never reached the server |
| Address in the wrong subnet | Wrong VLAN on the access port |
| Local works, remote fails | Missing or wrong gateway, or no route |
| Same VLAN works on one switch only | Trunk or allowed-VLAN problem |
| "Destination host unreachable" from a router IP | Blocked by an ACL (or no route) on that router |
| Timeout, no reply from anyone | Frames lost, or nothing at the target address |
| IP works, name fails | DNS (service, record or DNS server setting) |
| Name resolves, but to the wrong address | Wrong DNS record |
| Behaviour changes after failover | Config differs between redundant devices |
