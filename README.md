# Office Network: VLANs, Redundant Gateways, DHCP/DNS, Guest ACL and Troubleshooting

A simulated small-office network built in **Cisco Packet Tracer**. It started from a university lab topology (see [Background](#background)) and was extended with DHCP, DNS, a Guest access list and a set of break-and-fix faults.

**What it shows:** VLANs and trunking, inter-VLAN routing, gateway redundancy, DHCP relay, DNS, access control, failover testing, and structured troubleshooting.

---

## Contents
1. [Topology](#topology)
2. [Design](#design)
3. [Addressing](#addressing)
4. [What was built (by phase)](#what-was-built-by-phase)
5. [Test evidence](#test-evidence)
6. [Troubleshooting log](#troubleshooting-log)
7. [Skills practised](#skills-practised)
8. [Limitations and next steps](#limitations-and-next-steps)
9. [Run it yourself](#run-it-yourself)

---

## Topology

![Network topology](images/topology.png)

```mermaid
graph TD
    PC9[PC9 external 203.0.113.10] --- SW4[SW4 external]
    SW4 --- R1[R1 edge router]
    R1 ---|10.10.40.0/30| R2[R2 gateway]
    R1 ---|10.10.50.0/30| R3[R3 gateway]
    R1 ---|10.10.60.0/30| R4[R4 gateway]
    R2 --- SW1[SW1]
    R3 --- SW2[SW2]
    R4 --- SW3[SW3]
    SW1 --- SW2
    SW2 --- SW3
    SRV1[SRV1 DHCP + DNS 10.10.20.10] --- SW1
    SW1 --- PCs1[PC0 PC1 PC2]
    SW2 --- PCs2[PC3 PC4 PC5]
    SW3 --- PCs3[PC6 PC7 PC8]
```

- Three switches in a chain, each with one router as its gateway.
- R1 is the edge router. It connects to the three gateway routers, and to the external network through a separate switch (SW4) holding PC9.
- Inter-switch links: SW1 `Fa0/24` to SW2 `Fa0/24`, SW2 `Fa0/23` to SW3 `Fa0/24`.
- SRV1 sits in the Servers VLAN and provides DHCP and DNS.

## Design

| Need | Solution |
|---|---|
| Separate departments | VLAN 10 Staff, VLAN 20 Servers, VLAN 30 Guest |
| Same VLAN across switches | 802.1Q trunks between switches, same VLANs on every switch |
| Departments can talk | Router-on-a-stick: one sub-interface per VLAN on each gateway router |
| One router must not be a single point of failure | Three gateway routers with HSRP |
| Reach the outside | Edge router R1 and RIPv2 |
| Automatic addressing | DHCP server with `ip helper-address` relay |
| Names instead of numbers | DNS server with A records |
| Keep guests away from internal systems | Extended ACL on the Guest sub-interface |

### HSRP (load shared across VLANs)

| VLAN | Virtual gateway | Active | Standby | Listen |
|---|---|---|---|---|
| 10 Staff | 10.10.10.1 | R2 (priority 150) | R3 | R4 |
| 20 Servers | 10.10.20.1 | R3 (priority 150) | R4 | R2 |
| 30 Guest | 10.10.30.1 | R4 (priority 150) | R2 | R3 |

PCs use the **virtual** IP as gateway. If the Active router fails, the Standby takes over and PCs need no change. Preempt returns the role to the primary router.

### Guest ACL (`GUEST-IN`, inbound on the Guest sub-interface of R2, R3 and R4)

```
permit udp any host 10.10.20.10 eq 53      ! DNS to the server
permit udp any any eq bootps               ! DHCP
deny   ip 10.10.30.0 0.0.0.255 10.10.10.0 0.0.0.255   ! Guest to Staff
deny   ip 10.10.30.0 0.0.0.255 10.10.20.0 0.0.0.255   ! Guest to Servers
permit ip any any                          ! internet and HSRP traffic
```

Rule order matters: the DNS and DHCP permits must come before the Servers deny. The ACL is on all three routers because any of them can become Active.

## Addressing

| Network | Subnet | Notes |
|---|---|---|
| Staff | 10.10.10.0/24 | DHCP `.50` to `.200`, routers `.2` `.3` `.4`, virtual `.1` |
| Servers | 10.10.20.0/24 | static, SRV1 `10.10.20.10`, PCs `.11` to `.13` |
| Guest | 10.10.30.0/24 | DHCP `.50` to `.200`, routers `.2` `.3` `.4`, virtual `.1` |
| R1 to R2 | 10.10.40.0/30 | point-to-point |
| R1 to R3 | 10.10.50.0/30 | point-to-point |
| R1 to R4 | 10.10.60.0/30 | point-to-point |
| External | 203.0.113.0/24 | PC9 `203.0.113.10` stands in for the internet |

`/24` for VLANs that hold many hosts, `/30` for two-device links. DHCP ranges start at `.50` so they never overlap static addresses.

## What was built (by phase)

| Phase | Work | Evidence |
|---|---|---|
| 1 | VLANs, trunks, sub-interfaces, RIPv2, HSRP | [screenshots](phase1/phase1_screenshot/) |
| 2 | DHCP pools, relay, DNS records | [screenshots](phase2/phase2_screenshot/) |
| 3 | Guest ACL on all gateways, failover tested | [screenshots](phase3/phase3_screenshot/) |
| 4 | Five break-and-fix faults | [fault log](phase4/fault-log.md), [screenshots](phase4/phase4_screenshot/) |

The reasoning behind the design is in [`design-notes.md`](design-notes.md).

## Test evidence

| Test | Result | Screenshot |
|---|---|---|
| Staff PC pings external PC9 | Replies, one router hop to the edge | `phase1/phase1_screenshot/Final_test_pc0-pc9.png` |
| HSRP roles on R2, R3, R4 | One Active router per VLAN | `phase1/phase1_screenshot/Final_test_r2_HSRP.png` (and r3, r4) |
| Routing tables on R1, R2 | Learned via RIPv2 | `phase1/phase1_screenshot/Final_test_r1_iproute.png` |
| Staff PC gets DHCP lease | IP, gateway `.1`, DNS `10.10.20.10` | `phase2/phase2_screenshot/Final_test_pc0_ipconfig.png` |
| Guest PC gets DHCP lease | Guest subnet, gateway `.1` | `phase2/phase2_screenshot/Final_test_pc2_ipconfig.png` |
| Name resolution | `files.office.local` resolves and replies | `phase2/phase2_screenshot/Final_test_pc0_ping_by_name.png` |
| Guest blocked from Staff and Servers | Unreachable reply from the gateway | `phase3/phase3_screenshot/Final_test_pc2_guest_ping.png` |
| ACL holds during failover | R4 down, R2 Active, Guest still blocked | `phase3/phase3_screenshot/Final_test_acl_working_r4down.png` |

## Troubleshooting log

Method: bottom up. Link, VLAN/trunk, IP/mask/gateway, routing, HSRP, ACL, services.

| # | Fault | Symptom | Root cause |
|---|---|---|---|
| 1 | Wrong VLAN on access port | Staff PC leased a Guest address | Port in VLAN 30 |
| 2 | Broken trunk | Same-VLAN PCs on different switches unreachable, two Active routers per VLAN | One end of the inter-switch link set to access mode |
| 3 | Missing gateway on a PC | Local pings work, remote pings fail | Default gateway `0.0.0.0` |
| 4 | ACL missing on a standby router | Guest could reach Staff only after a failover | `GUEST-IN` not attached on R2 |
| 5 | Wrong DNS record | IP ping works, name ping times out | A record pointed at the wrong address |

Full entries with steps and fixes: [`phase4/fault-log.md`](phase4/fault-log.md).

### Fault evidence

All screenshots are in [`phase4/phase4_screenshot/`](phase4/phase4_screenshot/). Key ones are shown here.

**Fault 2: the switch flagged the broken trunk, and the routers split into two Actives**

![SW2 trunk missing Fa0/24, SW1 still trunking, STP warning](phase4/phase4_screenshot/fault2/fault2_sw12_broken.png)

![Two Active routers for the same VLAN](phase4/phase4_screenshot/fault2/fault2_r234_broken.png)

**Fault 4: the ACL was missing on R2 and only mattered after a failover**

![R2 has no inbound ACL, rules show no deny matches](phase4/phase4_screenshot/fault4/fault4_r2_broken.png)

![R4 shut down: its Guest sub-interface is administratively down](phase4/phase4_screenshot/fault4/fault4_r4_down.png)

![After the fix with R4 down: Guest is blocked by R2 (reply from 10.10.30.2)](phase4/phase4_screenshot/fault4/fault4_pc2_r2_fixed.png)

**Fault 5: the name resolved, to the wrong address**

![DNS record pointing at 10.10.20.99](phase4/phase4_screenshot/fault5/fault5_srv1_broken.png)

![Ping by name times out against the wrong address](phase4/phase4_screenshot/fault5/fault5_pc6_broken.png)

| Fault | Before | Broken | Fixed |
|---|---|---|---|
| 1 Wrong VLAN | [PC3](phase4/phase4_screenshot/fault1/fault1pc3_before.png), [SW2](phase4/phase4_screenshot/fault1/fault1sw2_before.png) | [PC3](phase4/phase4_screenshot/fault1/fault1pc3_broken.png), [SW2](phase4/phase4_screenshot/fault1/fault1sw2_broken.png) | [PC3](phase4/phase4_screenshot/fault1/fault1pc3_fixed.png), [SW2](phase4/phase4_screenshot/fault1/fault1sw2_fixed.png) |
| 2 Broken trunk | [PC1](phase4/phase4_screenshot/fault2/fault2_pc1_before.png), [SW2](phase4/phase4_screenshot/fault2/fault2_sw2_before.png) | [PC1](phase4/phase4_screenshot/fault2/fault2_pc1_broken.png), [routers](phase4/phase4_screenshot/fault2/fault2_r234_broken.png), [switches](phase4/phase4_screenshot/fault2/fault2_sw12_broken.png) | [PC1](phase4/phase4_screenshot/fault2/fault2_pc1_fixed.png), [routers](phase4/phase4_screenshot/fault2/fault2_r234_fixed.png), [SW2](phase4/phase4_screenshot/fault2/fault2_sw2_fixed.png) |
| 3 Missing gateway | n/a | [PC0](phase4/phase4_screenshot/fault3/fault3_pc0_broken.png) | [PC0](phase4/phase4_screenshot/fault3/fault3_pc0_fixed.png) |
| 4 ACL on one router | [routers](phase4/phase4_screenshot/fault4/fault4_r234_before.png) | [R2](phase4/phase4_screenshot/fault4/fault4_r2_broken.png), [R4](phase4/phase4_screenshot/fault4/fault4_r4_down.png), [PC2](phase4/phase4_screenshot/fault4/fault4_pc2_broken.png) | [PC2 and R2](phase4/phase4_screenshot/fault4/fault4_pc2_r2_fixed.png), [restored, all routers](phase4/phase4_screenshot/fault4/fault4_fixed.png) |
| 5 Wrong DNS record | n/a | [SRV1](phase4/phase4_screenshot/fault5/fault5_srv1_broken.png), [PC6](phase4/phase4_screenshot/fault5/fault5_pc6_broken.png) | [SRV1](phase4/phase4_screenshot/fault5/fault5_srv1_fixed.png), [PC6](phase4/phase4_screenshot/fault5/fault5_pc6_fixed.png) |

**Lessons:**
- A test that passes only proves the Active device is correct. Force a failover to test the others.
- Check both ends of a link. One end can look healthy while the other is broken.
- "Unreachable" from a router IP points to a block there. A plain timeout means nothing answered.
- Check the test target exists before blaming the network.

## Skills practised
VLANs and 802.1Q trunking, router-on-a-stick, HSRP, RIPv2, DHCP and relay, DNS, extended ACLs, Cisco IOS CLI, failover testing, bottom-up troubleshooting, technical documentation.

## Limitations and next steps
- Packet Tracer only: no real hardware, no real internet. PC9 stands in for the external network.
- R1 and SRV1 are single points of failure. The ACL is not stateful.
- RIPv2 is simple. OSPF would converge faster and scale better.
- Not done: NAT, STP redundant switch link, HSRP interface tracking.

## Run it yourself
1. Open `office-network-v2.pkt` in Cisco Packet Tracer.
2. Check the roles with `show standby brief` on R2, R3 and R4.
3. Repeat the checks in the Test evidence section and compare with the screenshots.

## Background
This project started from a Monash University networking lab (FIT3165) that built a VLAN office with redundant gateways. The lab files and answers are not included here. The configuration, testing, fault scenarios and screenshots in this repository come from my own build of the network on top of that starting topology.

## How I used AI
I used Claude, an AI assistant, during this project. It helped me plan the phases, suggested the addressing plan and ACL rule order, explained concepts when I was stuck, and reviewed command output I pasted. It also helped draft the README, design notes and fault log, which I edited to match what I built and saw.

I built and tested the network myself in Packet Tracer: all configuration, the five injected faults, the diagnosis, and every screenshot here come from my own network.
