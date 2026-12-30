# HR company network: a headquarters and two branches

**English** | [Shqip](README.sq.md)

A Cisco Packet Tracer lab built around the CCNA topics. It connects a headquarters and two branch offices of an HR company, with 45 devices in total. The company is made up and every password in here is a lab password.

![Topology](topology.png)

## The scenario

The company runs payroll and recruitment for other businesses, so it holds personal data that most of its own staff should never see. It has three sites:

- **Headquarters**: HR, payroll, IT, the servers and the public careers website.
- **Branch 1, recruitment**: recruiters, plus a room where candidates fill in forms on a shared PC.
- **Branch 2, training**: trainers and a classroom full of people who don't work for the company.

The candidates, the trainees and the Wi-Fi guests all use the company's cables and access points. None of them should get near the HR system. Most of the design follows from that.

## How it is built

**Headquarters** has two core switches that back each other up. HSRP splits the VLANs between them so both do real work, and Rapid PVST+ follows the same split. The access switches connect to both cores.

**Branch 1** is the small-office version: one router, one switch, router-on-a-stick, DHCP on the router.

**Branch 2** uses a Layer 3 switch for routing between VLANs, and its DHCP requests are relayed across the WAN to the server at headquarters.

**The WAN** has two paths. Metro Ethernet is the main one. If it fails, OSPF moves the traffic to an IPsec-protected GRE tunnel over the Internet. Each branch also has its own Internet line, and falls back to the one at headquarters if that line goes down.

Full details are in the [addressing plan](docs/addressing.md) and the [cabling table](docs/cabling.md).

## Who can reach what

| From | HR system | Careers site | Internet | Internal network |
|---|---|---|---|---|
| HR and payroll | Web only | Yes | Yes | Yes |
| IT | Everything | Yes | Yes | Yes, and the only subnet allowed to SSH |
| Recruiters (Branch 1) | HTTPS only | Yes | Yes | Yes |
| Trainers (Branch 2) | No | Yes | Yes | Yes |
| Interview room PC | No | Yes | No | No |
| Classroom and guest Wi-Fi | No | Yes | Yes | No |
| The public Internet | No | Yes | | No |

The careers server sits in its own DMZ. It can answer requests but can't start a connection into the company network.

## CCNA topics covered

| Exam area | In this lab |
|---|---|
| Network access | VLANs, 802.1Q trunks, voice VLAN, Rapid PVST+, PortFast, LACP EtherChannel, WPA2 Wi-Fi |
| IP connectivity | Inter-VLAN routing two ways, OSPFv2 with authentication, static and default routes, IPv6 static and floating static routes, HSRP |
| IP services | DHCP server and relay, DNS, NAT/PAT and static NAT, NTP, syslog, SNMP, QoS, SSH |
| Security | Standard, extended and IPv6 ACLs, port security, DHCP snooping, dynamic ARP inspection, BPDU Guard, AAA with RADIUS |
| Beyond the exam | GRE over IPsec, IP phones with Cisco Unified Communications Manager Express |

Automation and programmability is the one exam area this lab doesn't touch.

## Try it

You need Packet Tracer 9.0.1. An older version will probably refuse to open the file.

1. Open `hr-company-lab.pkt` and give it a couple of minutes. OSPF, HSRP and DHCP all have to settle.
2. On BR1-RTR, run `show ip route 10.10.10.0`. The path goes through GigabitEthernet0/0/1, the Metro Ethernet link.
3. On METRO-E, shut down `FastEthernet0/3`. Wait about a minute and run the same command. The path is now Tunnel1.
4. From HR-PC1, open `https://hr.hrcompany.lab` in the web browser. Then try the same from CLASS-PC1.
5. Bring the port back up with `no shutdown`.

The two laptops and the guest phone aren't joined to Wi-Fi in the saved file. To connect one, open it, go to Config > Wireless0 and fill in the network name and WPA2 passphrase.

The logins and passphrases are in [docs/lab-logins.md](docs/lab-logins.md), and [docs/test-results.md](docs/test-results.md) shows what was tested and what wasn't.

## What went wrong along the way

- **Private traffic leaked to the ISP.** For a short while after boot, before OSPF had learned the other sites, Branch 1 used its default route for headquarters addresses and translated them with NAT. The NAT list now skips anything going to 10.0.0.0/8, and a route to Null0 drops it.
- **LACP stayed suspended.** The core ports were already trunks when they joined the bundle. They had to join first, with the trunk settings applied to the port-channel afterwards.
- **DHCP broke over EtherChannel.** Packet Tracer won't let you trust a port-channel for DHCP snooping, so only the two cores use one.
- **`login block-for` locked everybody out.** When it triggers, Packet Tracer swaps the SSH access list for one that blocks everyone, and never swaps it back. It had to go.
- **OSPFv3 gave different routes on every load.** IPv6 now uses static routes, which behave the same each time.
- **The QoS policy vanished after a reload** on the one WAN port running at 1 Gbps. At 100 Mbps, like the branches, it stays.

## Known limits

- The VPN uses a pre-shared key and Diffie-Hellman group 5. A real one should use a stronger group, and OSPF should use something better than MD5.
- HQ-RTR1 is the only Internet router at headquarters, so losing it takes down both VPN tunnels.
- IPv6 works between the sites but has no Internet access, and it doesn't move to the VPN when Metro Ethernet fails.

## Files

```
hr-company-lab.pkt         the lab
configs/                   running configuration of every router and switch
docs/addressing.md         VLANs, subnets, WAN links
docs/cabling.md            every cable, port by port
docs/lab-logins.md         logins for the lab devices
docs/test-results.md       what was tested and the result
topology.png               the picture above
```
