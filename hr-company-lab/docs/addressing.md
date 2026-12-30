# Addressing plan

Each site gets its own /16, and the third octet matches the VLAN number. If you see 10.10.20.x you know it is headquarters, VLAN 20, payroll.

## Headquarters: 10.10.0.0/16

| VLAN | Name | Subnet | Gateway (HSRP) | Active core | How clients get an address |
|---|---|---|---|---|---|
| 10 | HR | 10.10.10.0/24 | 10.10.10.1 | HQ-CORE1 | DHCP from HQ-DC, starts at .21 |
| 20 | PAYROLL | 10.10.20.0/26 | 10.10.20.1 | HQ-CORE1 | DHCP from HQ-DC, starts at .10 |
| 30 | IT | 10.10.30.0/26 | 10.10.30.1 | HQ-CORE1 | DHCP from HQ-DC, starts at .10 |
| 50 | STAFF-WIFI | 10.10.50.0/24 | 10.10.50.1 | HQ-CORE2 | DHCP from HQ-DC, starts at .10 |
| 60 | GUEST-WIFI | 10.10.60.0/24 | 10.10.60.1 | HQ-CORE2 | DHCP from HQ-DC, starts at .10 |
| 70 | VOICE | 10.10.70.0/24 | 10.10.70.1 | HQ-CORE2 | DHCP from HQ-DC, option 150 = 10.10.70.10 |
| 99 | MGMT | 10.10.99.0/27 | 10.10.99.1 | HQ-CORE1 | Static |
| 100 | SERVERS | 10.10.100.0/27 | 10.10.100.1 | HQ-CORE1 | Static |
| 110 | HR-APPS | 10.10.110.0/28 | 10.10.110.1 | HQ-CORE2 | Static |
| 120 | DMZ | 10.10.120.0/28 | 10.10.120.1 | HQ-CORE2 | Static |
| 998 | PARKED | none | | | Unused ports, shut down |
| 999 | NATIVE | none | | | Native VLAN on trunks |

On every HSRP VLAN, .1 is the virtual address, .2 is HQ-CORE1 and .3 is HQ-CORE2.

## Branch 1, recruitment: 10.20.0.0/16

BR1-RTR routes between the VLANs on subinterfaces and runs DHCP itself.

| VLAN | Name | Subnet | Gateway |
|---|---|---|---|
| 10 | RECRUITERS | 10.20.10.0/25 | 10.20.10.1 |
| 20 | INTERVIEW | 10.20.20.0/27 | 10.20.20.1 |
| 50 | STAFF-WIFI | 10.20.50.0/25 | 10.20.50.1 |
| 70 | VOICE | 10.20.70.0/27 | 10.20.70.1 |
| 99 | MGMT | 10.20.99.0/28 | 10.20.99.1 |

## Branch 2, training: 10.30.0.0/16

BR2-MLS routes between the VLANs on SVIs and relays DHCP to HQ-DC across the WAN.

| VLAN | Name | Subnet | Gateway |
|---|---|---|---|
| 10 | TRAINERS | 10.30.10.0/26 | 10.30.10.1 |
| 20 | CLASSROOM | 10.30.20.0/24 | 10.30.20.1 |
| 70 | VOICE | 10.30.70.0/27 | 10.30.70.1 |
| 99 | MGMT | 10.30.99.0/28 | 10.30.99.1 |

## Servers and other static hosts

| Device | Address | Job |
|---|---|---|
| HQ-DC | 10.10.100.10 | DHCP and internal DNS |
| HQ-NMS | 10.10.100.12 | Syslog, NTP, RADIUS, TFTP |
| HQ-HRIS | 10.10.110.10 | HR system (web) |
| DMZ-CAREERS | 10.10.120.10, public 203.0.113.3 | Careers website |
| HQ-VGW | 10.10.70.10 | Call control for the IP phones |
| HR-PRINTER | 10.10.10.10 | Printer in the HR office |
| INET-WEB | 192.0.2.10 | Public DNS and www.example.com |
| HOME-PC | 192.0.2.50 | Someone on the Internet |

## WAN and Internet

| Link | Subnet | Addresses |
|---|---|---|
| Metro Ethernet | 10.0.1.0/29 | HQ-RTR2 .1, BR1-RTR .2, BR2-RTR .3 |
| Tunnel HQ-RTR1 to BR1-RTR | 10.0.2.0/30 | HQ .1, BR1 .2 |
| Tunnel HQ-RTR1 to BR2-RTR | 10.0.2.4/30 | HQ .5, BR2 .6 |
| HQ Internet | 203.0.113.0/29 | ISP .1, HQ-RTR1 .2, careers site .3 |
| BR1 Internet | 198.51.100.0/30 | ISP .1, BR1-RTR .2 |
| BR2 Internet | 198.51.100.4/30 | ISP .5, BR2-RTR .6 |

The "public" addresses are from the documentation ranges in RFC 5737, so nothing here belongs to a real company.

## IPv6

Same pattern as IPv4: `2001:DB8:A10:<vlan>::/64` at headquarters, `A20` at Branch 1 and `A30` at Branch 2. Links between routers use `2001:DB8:0:<n>::/64`. Routing between the sites is static, and there is no IPv6 to the Internet in this lab.
