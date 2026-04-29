<div align="center">

# GNS3: Router as DHCP Server for a VLAN

![Lab](https://img.shields.io/badge/Lab-GNS3-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-GNS3-2ea44f)

</div>

---

## Overview

A small GNS3 lab: the router R2 gives addresses to the PCs in VLAN 10 through an IOU switch.

| Item | Detail |
|---|---|
| **Lab date** | 29 April 2026 |
| **DHCP server** | R2, Fa0/0 = 192.168.1.1/24 |
| **Switch** | IOU1, VLAN 10 |
| **PCs** | 4 virtual PCs (VPCS) |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Key Configuration

```cisco
ip dhcp pool 10
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
!
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
```

## Verification

### PC1 DHCP DORA

PC1 gets 192.168.1.2. VPCS prints DORA, one letter per DHCP message.

![PC1 DHCP DORA](01-pc1-dhcp-dora.png)

> 📝 **Note:** SSH is written on the diagram as a goal. The saved configuration contains only the DHCP part.

## Key Takeaways

- DORA = Discover, Offer, Request, Acknowledge.
- The router interface is untagged here, because only one VLAN is used.
- The pool is chosen by the network of the interface that receives the Discover.

## Files

| File | Description |
|---|---|
| `gns3-project.gns3` | GNS3 project file |
| `configs/R2.cfg` | Saved router configuration, passwords removed |
| `topology.png` | Network diagram |
| `01-pc1-dhcp-dora.png` | Verification screenshots |

*Lab completed on 29 April 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
