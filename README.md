# LAN Intra-Communication and Packet Analysis

## Project overview

This lab demonstrates communication between multiple PCs connected to a single Layer 2 switch in the same IPv4 network. It also uses Wireshark to observe the packets generated when one PC pings another.

The topology represents three teams/departments:

- **IT:** PC1, PC2 and PC3
- **HR:** PC4, PC5 and PC6
- **Management:** PC7, PC8 and PC9

All nine PCs use the `192.168.10.0/24` network and connect to Switch1. The department labels are used to organize the diagram; this lab does **not** configure separate VLANs or separate subnets.

## Objectives

1. Build a small LAN using one switch and nine PCs.
2. Assign unique static IPv4 addresses to the PCs.
3. Verify IP configuration on each PC.
4. Test connectivity between PCs using ICMP ping.
5. Capture and inspect ARP and ICMP traffic in Wireshark.
6. Understand how a host discovers a destination's MAC address before sending traffic on a local network.

## Topology

![LAN topology](images/lab-page-1.png)

The topology contains one switch and nine VPCS hosts. Each PC is connected to Switch1. The PCs are grouped visually into IT, HR and Management.

## IP addressing plan

| Department | PC | IPv4 address | Prefix | Subnet mask |
|---|---|---:|---:|---|
| IT | PC1 | `192.168.10.1` | `/24` | `255.255.255.0` |
| IT | PC2 | `192.168.10.2` | `/24` | `255.255.255.0` |
| IT | PC3 | `192.168.10.3` | `/24` | `255.255.255.0` |
| HR | PC4 | `192.168.10.4` | `/24` | `255.255.255.0` |
| HR | PC5 | `192.168.10.5` | `/24` | `255.255.255.0` |
| HR | PC6 | `192.168.10.6` | `/24` | `255.255.255.0` |
| Management | PC7 | `192.168.10.7` | `/24` | `255.255.255.0` |
| Management | PC8 | `192.168.10.8` | `/24` | `255.255.255.0` |
| Management | PC9 | `192.168.10.9` | `/24` | `255.255.255.0` |

**Default gateway:** `0.0.0.0` / not configured in the lab screenshots. A default gateway is not needed for communication between these PCs because they are in the same IPv4 subnet. A router would be required to reach other networks.

## Configuration

On each VPCS host, assign its address using the VPCS `ip` command. For example:

```text
PC1> ip 192.168.10.1/24
PC2> ip 192.168.10.2/24
PC3> ip 192.168.10.3/24
PC4> ip 192.168.10.4/24
PC5> ip 192.168.10.5/24
PC6> ip 192.168.10.6/24
PC7> ip 192.168.10.7/24
PC8> ip 192.168.10.8/24
PC9> ip 192.168.10.9/24
```

Check a host's settings with:

```text
PC4> show ip
```

Repeat the check on the other PCs and confirm that each address is unique and has the `/24` prefix.

## Connectivity test

The lab tests communication from PC2 (`192.168.10.2`) to PC9 (`192.168.10.9`):

```text
PC2> ping 192.168.10.9
```

Successful replies show that the two hosts can communicate across the switched LAN.

![PC addressing and ping evidence](images/lab-page-2.png)

![Additional host addressing evidence](images/lab-page-3.png)

## Wireshark packet analysis

Capture traffic on the link/interface used by the lab and run the ping from PC2 to PC9.

The capture in this lab shows:

1. **ARP request:** PC2 asks which device owns `192.168.10.9` and requests its MAC address. This is needed because Ethernet delivery on the local LAN uses a destination MAC address.
2. **ARP reply:** The host with `192.168.10.9` responds with its MAC address.
3. **ICMP Echo request:** PC2 sends ping requests to PC9.
4. **ICMP Echo reply:** PC9 responds, confirming reachability.

Useful Wireshark display filters:

```text
arp
icmp
```

- Use `arp` to isolate address-resolution traffic.
- Use `icmp` to isolate ping request and reply packets.

![Ping and Wireshark capture](images/lab-page-4.png)

## Key networking concepts learned

- **IPv4 addressing:** Each host needs a unique IP address in the subnet.
- **Subnet mask `/24`:** Identifies the network portion and host portion of the address.
- **Layer 2 switching:** The switch forwards Ethernet frames within the LAN using MAC address information.
- **ARP:** Resolves an IPv4 address to a MAC address on the local network.
- **ICMP:** Supports reachability testing through Echo Request and Echo Reply messages.
- **Wireshark:** Helps inspect packet-level behavior instead of relying only on successful ping output.

## Verification checklist

- [ ] All nine PCs have unique IPv4 addresses.
- [ ] All PCs use subnet mask `255.255.255.0`.
- [ ] PC2 can ping PC9.
- [ ] Wireshark capture contains ARP traffic.
- [ ] Wireshark capture contains ICMP Echo Request and Echo Reply packets.

## Lab scope and possible improvements

This is a basic single-subnet LAN communication lab. Although the diagram groups hosts into IT, HR and Management, the current configuration does not provide departmental isolation.

Possible next steps:

- Create separate VLANs for IT, HR and Management.
- Assign a different IP subnet to each VLAN.
- Configure trunking and inter-VLAN routing.
- Apply ACLs to control communication between departments.
- Add DHCP to automate host addressing.

## Tools

- EVE-NG / GNS3 (use the platform in which the topology was built)
- VPCS
- Wireshark

---

**Learning note:** This repository documents a lab exercise and its packet observations. The screenshots are included as evidence of the topology, host addressing, ping test and Wireshark capture.
