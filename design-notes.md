# Design notes

These notes explain why I built the network the way I did. The README has the topology, tables and test evidence.

## Why I built this

I want to work in network and IT support. Most support work starts with "something stopped working", so I wanted a network I could break on purpose and then diagnose and fix, with a record of how I did it.

The starting point was a lab from my university networking unit: a small office with three VLANs, three gateway routers and an edge router. I rebuilt it to make sure I understood each part, then extended it in this project. The lab files and answers are not published here. I built, configured and tested everything in this repository myself. I planned and wrote it up with help from an AI assistant (see the README).

## What I added and why

| Gap in the baseline | What I did |
|---|---|
| Every PC address typed by hand | A DHCP server hands out addresses for Staff and Guest |
| Services reachable only by IP | A DNS server with A records for internal names |
| Any VLAN could reach any other | An ACL that keeps Guest away from Staff and Servers |
| The network only ever worked first time | Five faults, injected one at a time, diagnosed and fixed |

## Design decisions

**Addressing.** I used my own 10.10.x.x plan. Each VLAN is a /24 and each router-to-router link is a /30, since those links only ever have two devices. DHCP ranges start at .50 so they never overlap the static addresses (the server at .10 and the Servers VLAN PCs).

**One server for DHCP and DNS.** SRV1 sits in the Servers VLAN. That keeps the design small, at the cost of one more single point of failure, which I list under limitations.

**DHCP relay.** Routers do not forward broadcasts, so a server in another VLAN never hears a PC's DHCP request. Each gateway sub-interface for Staff and Guest has `ip helper-address 10.10.20.10`. The pools hand out the virtual gateway (.1), not a real router address, so clients keep working when the Active router changes.

**HSRP split across VLANs.** R2 leads Staff, R3 leads Servers and R4 leads Guest, with preempt on the leader. Each router carries one VLAN in normal operation and takes over another if its neighbour fails.

**ACL placement.** All inter-VLAN traffic passes through a gateway sub-interface, so I put the Guest ACL inbound on the Guest sub-interface. Rules are checked top to bottom, so the DNS and DHCP permits come before the deny for the Servers subnet. Otherwise Guest would lose its addresses and names. The ACL is on all three gateways because any of them can become Active. The final `permit ip any any` also keeps HSRP hellos flowing, which a plain deny-everything ending would break.

## How I built it

1. **Core network:** VLANs, trunks, router-on-a-stick, RIPv2 and HSRP.
2. **Services:** DHCP pools, relay and DNS records.
3. **Security:** the Guest ACL, tested with R4 shut down to confirm it still holds when R2 takes over.
4. **Break and fix:** five faults, each with symptom, commands, root cause, fix and prevention.

I saved a copy of the project file after each phase, so I could go back if an experiment went wrong.

## The five faults

| # | Fault | Symptom | How I found it |
|---|---|---|---|
| 1 | Access port in the wrong VLAN | A Staff PC leased a Guest address | `ipconfig`, then `show vlan brief` |
| 2 | Inter-switch link set to access mode | Same-VLAN PCs on different switches could not talk, and two routers claimed Active | `show interfaces trunk` on both ends |
| 3 | PC with no default gateway | Local pings worked, everything else timed out | `ipconfig` |
| 4 | Guest ACL missing on R2 | Guest could reach Staff, but only after R4 failed | `show ip interface` compared across routers |
| 5 | Wrong DNS record | Ping by IP worked, ping by name timed out | The ping header showed the wrong address |

Full entries are in `phase4/fault-log.md`.

## What I learned

- A passing test only proves the device that carried the traffic. The missing ACL on R2 was invisible until I forced a failover.
- Check both ends of a link. One side of the broken trunk still said "trunking".
- An "unreachable" reply from a router address means that router blocked the packet. A plain timeout means nothing answered.
- I once blamed the ACL for a timeout when the target address no longer existed, because DHCP had moved on. Confirm the target is real before blaming the network.
- Packet Tracer often drops the first packet while ARP resolves, so a single lost packet is not a fault. A repeat usually confirms it.

## Limitations and what I have not done

- Everything runs in Packet Tracer. PC9 stands in for the internet, and there is no real hardware.
- R1 and SRV1 are single points of failure.
- The ACL is not stateful, so a Staff PC pinging a Guest PC also fails because the reply is blocked.
- RIPv2 is simple. OSPF would converge faster.
- Not done yet: HSRP interface tracking, a redundant switch link with STP, and NAT on R1.
