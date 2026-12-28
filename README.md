# Multi-Site OSPF Lab with Link Failover

Simulated lab project based on a fictional company, built in Cisco Packet Tracer.
See the full assignment in [WORK_ORDER.md](WORK_ORDER.md).

## Objective
Connect three sites with OSPF and prove that they stay connected if the Ottawa–Montreal link fails.

## Topology
![Topology](screenshots_ospf/01-topology.png)

## OSPF verification
![OTT-R1](screenshots_ospf/02-ott-r1.png)
![TOR-R2](screenshots_ospf/03-tor-r2.png)
![MTL-R3](screenshots_ospf/04-mtl-r3.png)

## Connectivity test
![Ping from Toronto](screenshots_ospf/05-ping.png)

## Failover test
The Ottawa–Montreal link was shut down on OTT-R1.
![Link failure](screenshots_ospf/06-link-failure.png)

Traffic moved to the path through Toronto, then returned to the direct path once the link was restored.
![Traceroute before, during and after the failure](screenshots_ospf/07-tracert-failover.png)

## Project files
- [Packet Tracer lab](Ospf_configuration.pkt)
- [Router configurations](configs)

## Issue encountered and solution
At first, I could not remember which networks to include in the OSPF configuration. I reviewed my notes and confirmed that each router should only advertise the networks directly connected to it. I then checked the result with `show ip route`.

## What I learned
OSPF is a dynamic routing protocol. When a link fails, it automatically recalculates the best path, without human intervention, as long as another path is available.

I also learned why user-facing interfaces should be passive. With `passive-interface` on G0/0, the router does not form OSPF neighbor relationships on the LAN, so a rogue router connected there cannot inject false routes. The LAN is still advertised to the other sites.
