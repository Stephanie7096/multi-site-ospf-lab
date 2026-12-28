# multi-site-ospf-lab
Simulated multi-site OSPF lab with link failover testing in Cisco Packet Tracer
See the full assignment in [WORK_ORDER.md](WORK_ORDER.md).
## Objective
Connect three sites with OSPF and prove that they stay connected if the Ottawa–Montreal link fails.

## Topology
![Topology](screenshots/01-topology.png)

## OSPF verification
![OTT-R1](screenshots/02-ott-r1.png)
![TOR-R2](screenshots/03-tor-r2.png)
![MTL-R3](screenshots/04-mtl-r3.png)

## Connectivity test
![Ping from Toronto](screenshots/05-ping.png)

## Failover test
The Ottawa–Montreal link was shut down on OTT-R1.
![Link failure](screenshots/06-link-failure.png)

Traffic moved to the path through Toronto, then returned to the direct path once the link was restored.
![Traceroute before, during and after the failure](screenshots/07-tracert-failover.png)

## Issue encountered and solution
At first, I could not remember which networks to include in the OSPF configuration. I reviewed my notes and confirmed that each router should only advertise the networks directly connected to it. I then checked the result with `show ip route`.

## What I learned
OSPF is a dynamic routing protocol. When a link fails, it automatically recalculates the best path, without human intervention, as long as another path is available.
I also learned why user-facing interfaces should be passive. With `passive-interface` on G0/0, the router does not form OSPF neighbor relationships on the LAN, so a rogue router connected there cannot inject false routes. The LAN is still advertised to the other sites.
