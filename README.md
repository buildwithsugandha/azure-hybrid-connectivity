# Azure Hybrid Connectivity

> Site-to-site VPN between on-premises network and Azure Virtual Network with BGP dynamic routing and documented failover procedures.

## Architecture Overview

```
  On-Premises Network                        Azure Virtual Network
  ┌──────────────────────┐                  ┌──────────────────────────┐
  │                      │                  │                          │
  │  ┌────────────────┐  │                  │  ┌────────────────────┐  │
  │  │  Internal VMs  │  │                  │  │   Azure VMs        │  │
  │  │  10.0.0.0/16   │  │                  │  │   172.16.0.0/16    │  │
  │  └───────┬────────┘  │                  │  └────────┬───────────┘  │
  │          │           │                  │           │              │
  │  ┌───────▼────────┐  │                  │  ┌────────▼───────────┐  │
  │  │  Local Network │  │  IPSec Tunnel    │  │   Azure VPN        │  │
  │  │  Gateway       ├──┼──────────────────┼──┤   Gateway          │  │
  │  │  (BGP: AS 65001│  │   IKEv2 / BGP   │  │   (BGP: AS 65515)  │  │
  │  └───────┬────────┘  │                  │  └────────┬───────────┘  │
  │          │           │                  │           │              │
  │  ┌───────▼────────┐  │                  │  ┌────────▼───────────┐  │
  │  │  On-Prem       │  │                  │  │   NSG Rules        │  │
  │  │  Firewall      │  │                  │  │   (Inbound/Out)    │  │
  │  └────────────────┘  │                  │  └────────────────────┘  │
  │                      │                  │                          │
  └──────────────────────┘                  └──────────────────────────┘

  Primary Tunnel: Active   ──────────────── Failover: Auto BGP reroute
```

## Problem Statement

On-premises workloads need secure, reliable connectivity to Azure virtual networks without exposing public endpoints, while maintaining automatic failover if the primary connection degrades.

## Solution

Site-to-site VPN with BGP dynamic routing:

- **Azure VPN Gateway**: Route-based VPN with active-active configuration
- **BGP Routing**: Dynamic route advertisement — no manual static routes to maintain
- **NSG Rules**: Fine-grained inbound/outbound filtering per subnet
- **Failover Testing**: Documented runbooks with tested procedures for connection recovery
- **Monitoring**: Azure Monitor alerts on tunnel status and BGP peer health

## Runbook Index

| Runbook | Description |
|---|---|
| `RB-001-tunnel-down.md` | Steps when VPN tunnel shows disconnected |
| `RB-002-bgp-peer-lost.md` | BGP peer loss recovery procedure |
| `RB-003-latency-spike.md` | Investigating and resolving high latency |
| `RB-004-failover-test.md` | Monthly planned failover test procedure |

## Key Outcomes

- Secure hybrid connectivity with no public endpoint exposure
- BGP dynamic routing eliminates manual route table maintenance
- Automatic failover — tested and documented with RTO under 5 minutes
- Runbooks reduced mean time to resolve (MTTR) for connectivity incidents

## Technologies

| Category | Tools |
|---|---|
| Cloud | Microsoft Azure |
| Networking | Azure VPN Gateway, BGP, NSG |
| Protocol | IPSec IKEv2, BGP (AS path routing) |
| Monitoring | Azure Monitor, Connection Monitor |

## Author

**Sugandha Vashishtha** — Cloud & Site Reliability Engineer  
[LinkedIn](https://linkedin.com/in/sugandha-vashishtha) · [Portfolio](https://sugandha.dev)
