# Cisco OSPF & Failover Lab (GNS3)

A 3-router OSPF lab built in GNS3 using Cisco 7200 (IOS 15.2) routers, unmanaged switches, and VPCS hosts. I built this to move away from Packet Tracer and practise OSPF routing and failover on real Cisco IOS.

The setup connects two small LANs (`PC1` and `PC2`) across a triangle of routers (`R1`, `R2`, `R3`). Normally traffic goes straight between `R1` and `R3`, and if that link drops it automatically reroutes through `R2`.

![Topology](screenshots/topology.png)

## IP Addressing

| Device | Interface | IP / Mask | Connects To |
| :--- | :--- | :--- | :--- |
| PC1 | e0 | 192.168.1.10/24 (GW 192.168.1.1) | Switch1 |
| R1 | Loopback0 | 1.1.1.1/32 | Router ID |
| R1 | Fa2/0 | 192.168.1.1/24 | Switch1 (LAN) |
| R1 | Fa0/0 | 10.0.12.1/30 | R2 Fa0/0 |
| R1 | Fa1/0 | 10.0.13.1/30 | R3 Fa1/0 |
| R2 | Loopback0 | 2.2.2.2/32 | Router ID |
| R2 | Fa0/0 | 10.0.12.2/30 | R1 Fa0/0 |
| R2 | Fa2/0 | 10.0.23.1/30 | R3 Fa2/0 |
| R3 | Loopback0 | 3.3.3.3/32 | Router ID |
| R3 | Fa0/0 | 192.168.3.1/24 | Switch2 (LAN) |
| R3 | Fa1/0 | 10.0.13.2/30 | R1 Fa1/0 |
| R3 | Fa2/0 | 10.0.23.2/30 | R2 Fa2/0 |
| PC2 | e0 | 192.168.3.10/24 (GW 192.168.3.1) | Switch2 |

## What I Configured

- Enabled OSPF (Area 0) directly on each interface instead of using `network` statements.
- Set static Router IDs (`1.1.1.1`, `2.2.2.2`, `3.3.3.3`) using Loopback0 interfaces.
- Changed all `/30` WAN links to `ip ospf network point-to-point` so routers skip DR/BDR elections.
- Made the LAN ports (`R1 Fa2/0` and `R3 Fa0/0`) passive interfaces so OSPF Hellos are not sent toward the PCs.
- Set `auto-cost reference-bandwidth 1000` on all three routers so cost calculations match.

Full running configs for `R1`, `R2`, and `R3` are in the `configs/` folder.

## Verification & Failover Test

Checked `show ip ospf neighbor` and `show ip route ospf` on `R1` to confirm both neighbours reached `FULL/-` and the remote `192.168.3.0/24` subnet appeared via `10.0.13.2`.

![OSPF Verification](screenshots/ospf-verification.png)

To test failover, I ran `trace 192.168.3.10` from `PC1`, shut down `Fa1/0` on `R1`, and ran the trace again:

- Normal path: `192.168.1.1` -> `10.0.13.2` -> `192.168.3.10` (direct)
- Failover path: `192.168.1.1` -> `10.0.12.2` -> `10.0.23.2` -> `192.168.3.10` (via R2)

After bringing `Fa1/0` back up, traffic switched back to the direct link.

![Failover Trace](screenshots/failover-trace.png)

## Mistakes I Caught & Fixed

- `R2` and `R3` would not form an OSPF neighbour because I mistyped `10.0.25.1/30` on `R2 Fa2/0` instead of `10.0.23.1/30`. Fixing the IP brought the adjacency up.
- I accidentally used a `/24` mask (`255.255.255.0`) on both of `R3`'s WAN ports instead of `/30` (`255.255.255.252`). Changing both to `/30` fixed the adjacencies with `R1` and `R2`.
