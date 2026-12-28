# Work Order NET-001: Multi-Site OSPF Deployment

> **Note:** Simulated lab project based on a fictional company. The scenario was written with the help of an AI assistant.

**Company:** NorthBridge Logistics (fictional)
**Assigned to:** Junior Network Technician
**Requested by:** Senior Network Administrator
**Priority:** Medium
**Environment:** Cisco Packet Tracer lab

## Background

Last month, a link failure cut off one of our sites for several hours. Before anything changes in production, we need proof that the new design can survive the loss of a link.

## 1. Objective

Deploy OSPF between Ottawa, Toronto and Montreal, and show that all sites stay connected if the Ottawa–Montreal link fails.

## 2. Topology

```
              OTT-R1 (LAN 192.168.10.0/24)
              /                    \
       10.0.12.0/30            10.0.13.0/30
            /                        \
       TOR-R2 ---- 10.0.23.0/30 ---- MTL-R3
 (LAN 192.168.20.0/24)        (LAN 192.168.30.0/24)
```

## 3. Equipment and addressing

Three Cisco 2911 routers, three 2960 switches and three PCs.

| Device | G0/0 (LAN) | G0/1 | G0/2 | Router ID |
|---|---|---|---|---|
| OTT-R1 | 192.168.10.1/24 | 10.0.12.1/30 → TOR-R2 | 10.0.13.1/30 → MTL-R3 | 1.1.1.1 |
| TOR-R2 | 192.168.20.1/24 | 10.0.12.2/30 → OTT-R1 | 10.0.23.1/30 → MTL-R3 | 2.2.2.2 |
| MTL-R3 | 192.168.30.1/24 | 10.0.23.2/30 → TOR-R2 | 10.0.13.2/30 → OTT-R1 | 3.3.3.3 |

Each PC uses `.10` in its LAN, with the local router as its default gateway.

## 4. Requirements

1. Configure hostnames and a description on every router interface in use.
2. Run OSPF in area 0 on all three routers, with the assigned router IDs.
3. Advertise all LAN and inter-site networks.
4. Prevent OSPF hello packets from being sent to user LANs.
5. Do not use static routes.
6. Save the configuration on every router.

## 5. Acceptance tests

| # | Test | Expected result |
|---|---|---|
| 1 | `show ip ospf neighbor` on each router | Two neighbors in FULL state |
| 2 | `show ip route` on each router | Both remote LANs marked "O" |
| 3 | Ping between all PCs | Successful |
| 4 | `tracert` from the Ottawa PC to the Montreal PC | Direct path to Montreal |
| 5 | Shut down G0/2 on OTT-R1, wait, then repeat test 4 | Traffic goes through Toronto |
| 6 | Restore the link and repeat test 4 | Direct path is back |

## 6. Deliverables

- Packet Tracer file (`.pkt`)
- One configuration file per router
- Screenshots of the test results
- A `README.md` containing the objective, topology, test results, one issue resolved and lessons learned
