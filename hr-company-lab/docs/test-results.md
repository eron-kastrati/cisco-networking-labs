# Test results

These checks were run in Packet Tracer 9.0.1 after saving the lab, closing it and opening it again. 49 of 50 access checks gave the expected result.

The other one was a repeat. IT-PC1 had already reached the SSH login on HQ-RTR1, that login was cut off halfway, and a second attempt soon after got no answer. The cause wasn't confirmed.

## Ping

| From | To | Expected | Result |
|---|---|---|---|
| HR-PC1 | ping 10.10.110.10 | blocked | blocked |
| HR-PC2 | ping 10.20.10.22 | works | worked |
| PAY-PC1 | ping 10.30.10.21 | works | worked |
| IT-PC1 | ping 10.10.110.10 | works | worked |
| REC-PC1 | ping 10.10.100.10 | works | worked |
| REC-PC2 | ping 192.0.2.10 | works | worked |
| INT-PC1 | ping 10.10.10.10 | blocked | blocked |
| TRN-PC1 | ping 10.20.10.1 | works | worked |
| CLASS-PC1 | ping 10.10.100.10 | blocked | blocked |
| CLASS-PC2 | ping 192.0.2.10 | works | worked |
| CLASS-PC3 | ping 10.30.10.21 | blocked | blocked |
| HOME-PC | ping 203.0.113.2 | blocked | blocked |
| PAY-PC2 | ping 192.0.2.10 | works | worked |
| HR-PC2 | ping 10.10.10.10 | works | worked |
| HQ-NMS | ping 10.30.99.1 | works | worked |
| DMZ-CAREERS | ping 10.10.100.10 | blocked | blocked |
| HQ-HRIS | ping 192.0.2.10 | blocked | blocked |
| IT-PC1 | ping 10.10.110.10 | works | worked |

## Web

| From | To | Expected | Result |
|---|---|---|---|
| HR-PC1 | https://hr.hrcompany.lab | works | worked |
| PAY-PC1 | https://hr.hrcompany.lab | works | worked |
| IT-PC1 | http://hr.hrcompany.lab | works | worked |
| REC-PC1 | https://hr.hrcompany.lab | works | worked |
| REC-PC2 | http://hr.hrcompany.lab | blocked | blocked |
| TRN-PC1 | https://hr.hrcompany.lab | blocked | blocked |
| CLASS-PC1 | http://careers.hrcompany.lab | works | worked |
| CLASS-PC2 | http://www.example.com | works | worked |
| CLASS-PC3 | http://10.10.110.10 | blocked | blocked |
| INT-PC1 | http://careers.hrcompany.lab | works | worked |
| HOME-PC | http://careers.hrcompany.lab | works | worked |
| HR-PC2 | http://www.example.com | works | worked |
| INT-PC1 | http://www.example.com | blocked | blocked |
| HOME-PC | http://203.0.113.2 | blocked | blocked |
| TRN-PC1 | http://careers.hrcompany.lab | works | worked |
| REC-PC2 | https://hr.hrcompany.lab | works | worked |
| CLASS-PC3 | http://careers.hrcompany.lab | works | worked |

## SSH

"Worked" means the login prompt appeared.

| From | To | Expected | Result |
|---|---|---|---|
| IT-PC1 | SSH to 10.255.0.1 | works | worked |
| HR-PC1 | SSH to 10.10.10.2 | blocked | blocked |
| REC-PC1 | SSH to 10.255.0.5 | blocked | blocked |
| HOME-PC | SSH to 203.0.113.2 | blocked | blocked |
| TRN-PC1 | SSH to 10.30.10.1 | blocked | blocked |
| IT-PC1 | SSH to 10.255.0.5 | works | worked |
| IT-PC1 | SSH to 10.255.0.7 | works | worked |
| IT-PC1 | SSH to 10.255.0.2 | works | worked |
| IT-PC1 | SSH to 10.255.0.3 | works | worked |
| IT-PC1 | SSH to 10.255.0.6 | works | worked |

## IPv6

| From | To | Expected | Result |
|---|---|---|---|
| HR-PC1 | ping 2001:DB8:A10:100::10 | works | worked |
| TRN-PC1 | ping 2001:DB8:A10:100::12 | works | worked |
| REC-PC1 | ping 2001:DB8:A10:100::10 | works | worked |
| IT-PC1 | ping 2001:DB8:A30:10::1 | works | worked |

## Failover

| What was broken | What was checked while it was down | Result |
|---|---|---|
| Metro Ethernet link at headquarters | HQ to both branches, Branch 1 to the HR system, Branch 2 to Branch 1 | 4 of 4 worked. HQ traffic used the VPN tunnels, and the two branches kept talking over Metro Ethernet |
| Branch 1 Internet line | Branch 1 to the Internet by ping and web, HQ to Branch 1 | 3 of 3 worked, with Internet going through HQ |
| HQ-CORE1 switched off | HR to the server and the Internet, payroll to the HR system, IT to Branch 1, Branch 2 to the server | HQ-CORE2 took over every VLAN. 5 of 5 worked |

## State checks

NTP, syslog, QoS, VPN, phone and port security checks were done earlier in the build, before the last IPv6 and SSH changes and before the company was renamed.

| Check | Result |
|---|---|
| OSPF neighbours | Full on Metro Ethernet and on both tunnels |
| HSRP | Active and standby split between the two cores as planned |
| EtherChannel between the cores | Up, both links bundled |
| VPN | Both tunnels up |
| IP phones | All 4 registered |
| NTP | HQ-RTR1 and BR2-MLS synchronised to HQ-NMS |
| Syslog | Messages from the network arriving at HQ-NMS |
| QoS | HR application traffic marked on the Branch 1 WAN port |
| Port security | A third MAC address on HR-PC2's port was blocked and counted as a violation |

## Not tested

- The three Wi-Fi clients, which aren't joined to a network in the saved file
- Logging in with the RADIUS account
- Calls between the IP phones
- QoS under real load
- DHCP snooping and ARP inspection against an actual attack
