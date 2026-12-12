# Inter-Department Network: Accounts and Delivery

A two-department LAN designed in Cisco Packet Tracer. One /24 network is split into two /25 subnets, with a router providing communication between them.

![Network topology](screenshots/topology.png)

## Requirements
- At least 2 PCs per department
- Address everything from 192.168.40.0
- Configure IP addresses, subnet masks and gateways
- Use appropriate cables
- Delivery PCs must be able to ping Accounts PCs

## Devices
| Device | Qty |
|---|---|
| Cisco 2911 router | 1 |
| Cisco 2960-24TT switch | 2 |
| PC | 6 |
| Laptop | 2 |
| Printer | 2 |

Cabling: copper straight-through.

## Subnetting
| Department | Network | Mask | Usable hosts | Broadcast |
|---|---|---|---|---|
| Accounts | 192.168.40.0/25 | 255.255.255.128 | .1 to .126 | .127 |
| Delivery | 192.168.40.128/25 | 255.255.255.128 | .129 to .254 | .255 |

Each /25 gives 126 usable addresses, leaving room for each department to grow.

## Testing
ICMP tests succeeded, including Delivery to Accounts (PC4 to PC0, PC2 to Laptop0).

![Ping results](screenshots/ping-results.png)

## How to run
Open the `.pkt` file in Cisco Packet Tracer.

## Skills shown
IPv4 subnetting, router interface configuration, default gateways, LAN design, connectivity testing.
