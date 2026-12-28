# Inter-VLAN Routing Using SVIs on a Cisco Layer 3 Switch

A hands-on lab on real hardware. Two hosts sit in different VLANs and subnets, and a single Layer 3 switch routes between them using Switch Virtual Interfaces (SVIs), with no external router.

## Topology

```mermaid
flowchart LR
    PC1["PC1<br/>192.168.3.2/24<br/>VLAN 10"] ---|Gi1/0/9| SW["Cisco Layer 3 Switch<br/>SVI Vlan10: 192.168.3.1<br/>SVI Vlan20: 192.168.4.1"]
    SW ---|Gi1/0/5| PC2["PC2<br/>192.168.4.2/24<br/>VLAN 20"]
```

## Addressing

| Device | Interface | VLAN | IP address | Default gateway |
|---|---|---|---|---|
| Switch | SVI Vlan10 | 10 | 192.168.3.1/24 | - |
| Switch | SVI Vlan20 | 20 | 192.168.4.1/24 | - |
| PC1 | Connected to Gi1/0/9 | 10 | 192.168.3.2/24 | 192.168.3.1 |
| PC2 | Connected to Gi1/0/5 | 20 | 192.168.4.2/24 | 192.168.4.1 |

## Configuration

```
enable
configure terminal
!
vlan 10
 name 100mya
vlan 20
 name 73
!
interface GigabitEthernet1/0/9
 switchport mode access
 switchport access vlan 10
!
interface GigabitEthernet1/0/5
 switchport mode access
 switchport access vlan 20
!
interface Vlan10
 ip address 192.168.3.1 255.255.255.0
 no shutdown
!
interface Vlan20
 ip address 192.168.4.1 255.255.255.0
 no shutdown
!
ip routing
end
write memory
```

## Verification

Commands used on the switch:

```
show vlan brief
show ip route
```

Connected routes for both VLANs:

```
C    192.168.3.0/24 is directly connected, Vlan10
L    192.168.3.1/32 is directly connected, Vlan10
C    192.168.4.0/24 is directly connected, Vlan20
L    192.168.4.1/32 is directly connected, Vlan20
```

Ping worked in both directions (PC1 to PC2 and PC2 to PC1) with 0% packet loss. The replies show `TTL=127`, one less than the Windows default of 128, which confirms the packets crossed one Layer 3 hop.

![Switch output and ping results](images/verification.jpg)

## Lab setup

The other routers and firewalls in the photo are not part of this project.

![Physical lab setup](images/lab-setup.jpg)

## Key points

- A VLAN is a separate broadcast domain, so hosts in different VLANs need Layer 3 routing to communicate.
- An SVI acts as the default gateway for its VLAN.
- `ip routing` must be enabled for the switch to route between SVIs.
- An SVI comes up only when its VLAN exists and has at least one active port in that VLAN.
