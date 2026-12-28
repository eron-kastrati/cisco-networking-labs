# Training center network lab

*[Lexo ne shqip](README.sq.md)*

A Cisco Packet Tracer lab for a small training center where staff, students and guests all share the same switches and router. The goal is simple: everyone gets online, but not everyone gets to see everything.

It's a practice design, not a real company's network.

![Network diagram](topology.png)

## What it has to do

- Staff can reach their file server and the network equipment.
- Students get internet, but can't get into staff devices.
- Guests get internet and nothing else.
- If one of the two cables between the switches dies, nobody should notice.

## Addresses

| VLAN | Used for | Network | Gateway | DHCP |
|---|---|---|---|---|
| 10 | Staff | 10.10.10.0/24 | 10.10.10.1 | From .21 |
| 20 | Classroom | 10.10.20.0/24 | 10.10.20.1 | From .21 |
| 30 | Guest | 10.10.30.0/24 | 10.10.30.1 | From .21 |
| 99 | Management | 10.10.99.0/24 | 10.10.99.1 | No, static only |
| 998 | Native VLAN | None | None | No |
| 999 | Unused ports | None | None | No |

## Why it's built this way

| Choice | Reason |
|---|---|
| Router-on-a-stick | One router port handles all the VLANs, which is plenty for a small site |
| EtherChannel (LACP) | The two cables between the switches work as one link and cover for each other |
| DHCP on R1 | Plug in a computer and it gets the right address for its VLAN |
| NAT overload | Everyone goes out through one public address |
| Access lists | Students and guests are stopped at their own gateway, before they get anywhere |
| Port security | One device per user port |
| PortFast and BPDU Guard | PCs connect quickly, and the port shuts down if someone plugs in a switch |
| SSH with an access list | Only staff and management can log in to the equipment |

## Does it work?

Tested in Packet Tracer 9.0.1 on 28 December 2026.

| # | Test | Should be | Result |
|---|---|---|---|
| 1 | Check the address on each PC | From its own VLAN | Yes, on all five PCs |
| 2 | STAFF-PC1 pings STAFF-PC2 | Works | 4 of 4 replies |
| 3 | STAFF-PC1 pings CLASS-PC2 | Works | 3 of 4, the first one timed out |
| 4 | CLASS-PC1 pings FILE-SRV | Blocked | Blocked by R1 |
| 5 | GUEST-PC pings FILE-SRV | Blocked | Blocked by R1 |
| 6 | GUEST-PC opens `http://www.lab.test` | Loads | Loads, but slowly the first time |
| 7 | STAFF-PC1 runs `ssh -l admin 10.10.99.1` | Password prompt | Password prompt |
| 8 | CLASS-PC1 runs `ssh -l admin 10.10.20.1` | Refused | Connection refused |
| 9 | Turn off SW1 Fa0/23, then STAFF-PC1 pings STAFF-PC2 | Still works | 4 of 4 replies |
| 10 | `show ip nat translations` on R1 | Shows 203.0.113.2 | Shows 203.0.113.2 |

The lost ping in test 3 is most likely ARP: the devices are still finding each other when the first packet goes out.

### Screenshots

Everything up and running:

![All links green](screenshots/topology-running.png)

A classroom PC trying to reach the staff file server:

![Classroom ping blocked](screenshots/classroom-blocked.png)

A guest opening the website:

![Guest web page](screenshots/guest-web.png)

Guest traffic leaving through the public address:

![NAT table](screenshots/nat-table.png)

## Breaking it on purpose

To practice troubleshooting, VLAN 20 was removed from the link between the switches.

**What went wrong:** CLASS-PC2 couldn't get an address (`DHCP request failed`). STAFF-PC2, on the same switch, was fine.

**Finding it:**

1. Staff still worked on SW2, so the switch and the cables between the switches were OK. That pointed to something with VLAN 20 only.
2. `show vlan brief` showed Fa0/2 in VLAN 20, so the PC's port was set up correctly.
3. `show interfaces trunk` showed only 10, 30, 99 and 998 allowed on Po1. VLAN 20 was missing.

**The fix**, on SW2:

```
interface Port-channel1
 switchport trunk allowed vlan add 20
```

After that, `ipconfig /renew` gave CLASS-PC2 its address back: 10.10.20.22.

## What could be better

- If R1 goes down, everything goes down. A second router with HSRP would help.
- All traffic between VLANs goes through one cable. A bigger site would need a layer 3 switch.
- Access lists don't keep track of connections the way a proper firewall does.

## Try it yourself

Open `training-center-lab.pkt` in Packet Tracer 9.0.1 and give it about a minute until all the links are green. The login is `admin` with the password `CHANGE_THIS`. It's only a lab placeholder, so don't use it on anything real.

The full setup for each device is in the `configs` folder.
