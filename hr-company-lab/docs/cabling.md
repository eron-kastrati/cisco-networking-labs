# Cabling

Every cable in the topology. A phone's PC port is where the desk PC plugs in.

| From | Port | To | Port |
|---|---|---|---|
| HQ-RTR1 | GigabitEthernet0/0/2 | ISP | GigabitEthernet0/0/0 |
| BR1-RTR | GigabitEthernet0/0/2 | ISP | GigabitEthernet0/0/1 |
| BR2-RTR | GigabitEthernet0/0/2 | ISP | GigabitEthernet0/0/2 |
| ISP | GigabitEthernet0/0/3 | INET-SW | GigabitEthernet0/1 |
| INET-WEB | FastEthernet0 | INET-SW | FastEthernet0/1 |
| HOME-PC | FastEthernet0 | INET-SW | FastEthernet0/2 |
| HQ-RTR2 | GigabitEthernet0/0/2 | METRO-E | FastEthernet0/3 |
| BR1-RTR | GigabitEthernet0/0/1 | METRO-E | FastEthernet0/1 |
| BR2-RTR | GigabitEthernet0/0/1 | METRO-E | FastEthernet0/2 |
| HQ-RTR1 | GigabitEthernet0/0/0 | HQ-CORE1 | GigabitEthernet1/0/1 |
| HQ-RTR1 | GigabitEthernet0/0/1 | HQ-CORE2 | GigabitEthernet1/0/1 |
| HQ-RTR2 | GigabitEthernet0/0/0 | HQ-CORE1 | GigabitEthernet1/0/2 |
| HQ-RTR2 | GigabitEthernet0/0/1 | HQ-CORE2 | GigabitEthernet1/0/2 |
| HQ-CORE1 | GigabitEthernet1/0/23 | HQ-CORE2 | GigabitEthernet1/0/23 |
| HQ-CORE1 | GigabitEthernet1/0/24 | HQ-CORE2 | GigabitEthernet1/0/24 |
| HQ-CORE1 | GigabitEthernet1/0/11 | HQ-ACC1 | GigabitEthernet0/1 |
| HQ-CORE2 | GigabitEthernet1/0/11 | HQ-ACC1 | GigabitEthernet0/2 |
| HQ-CORE1 | GigabitEthernet1/0/12 | HQ-ACC2 | GigabitEthernet0/1 |
| HQ-CORE2 | GigabitEthernet1/0/12 | HQ-ACC2 | GigabitEthernet0/2 |
| HQ-CORE1 | GigabitEthernet1/0/13 | HQ-SRV-SW | GigabitEthernet0/1 |
| HQ-CORE2 | GigabitEthernet1/0/13 | HQ-SRV-SW | GigabitEthernet0/2 |
| HR-PHONE | Switch | HQ-ACC1 | FastEthernet0/1 |
| HR-PC1 | FastEthernet0 | HR-PHONE | PC |
| HR-PC2 | FastEthernet0 | HQ-ACC1 | FastEthernet0/2 |
| PAY-PC1 | FastEthernet0 | HQ-ACC1 | FastEthernet0/3 |
| PAY-PC2 | FastEthernet0 | HQ-ACC1 | FastEthernet0/4 |
| HR-PRINTER | FastEthernet0 | HQ-ACC1 | FastEthernet0/5 |
| IT-PHONE | Switch | HQ-ACC2 | FastEthernet0/1 |
| IT-PC1 | FastEthernet0 | IT-PHONE | PC |
| AP-STAFF | Port 0 | HQ-ACC2 | FastEthernet0/23 |
| AP-GUEST | Port 0 | HQ-ACC2 | FastEthernet0/24 |
| HQ-DC | FastEthernet0 | HQ-SRV-SW | FastEthernet0/1 |
| HQ-NMS | FastEthernet0 | HQ-SRV-SW | FastEthernet0/2 |
| HQ-HRIS | FastEthernet0 | HQ-SRV-SW | FastEthernet0/11 |
| DMZ-CAREERS | FastEthernet0 | HQ-SRV-SW | FastEthernet0/21 |
| HQ-VGW | FastEthernet0/0 | HQ-SRV-SW | FastEthernet0/24 |
| BR1-RTR | GigabitEthernet0/0/0 | BR1-SW1 | GigabitEthernet0/1 |
| REC-PHONE | Switch | BR1-SW1 | FastEthernet0/1 |
| REC-PC1 | FastEthernet0 | REC-PHONE | PC |
| REC-PC2 | FastEthernet0 | BR1-SW1 | FastEthernet0/2 |
| INT-PC1 | FastEthernet0 | BR1-SW1 | FastEthernet0/3 |
| BR1-AP | Port 0 | BR1-SW1 | FastEthernet0/10 |
| BR2-RTR | GigabitEthernet0/0/0 | BR2-MLS | GigabitEthernet1/0/1 |
| BR2-MLS | GigabitEthernet1/0/11 | BR2-SW1 | GigabitEthernet0/1 |
| TRN-PHONE | Switch | BR2-SW1 | FastEthernet0/1 |
| TRN-PC1 | FastEthernet0 | TRN-PHONE | PC |
| CLASS-PC1 | FastEthernet0 | BR2-SW1 | FastEthernet0/2 |
| CLASS-PC2 | FastEthernet0 | BR2-SW1 | FastEthernet0/3 |
| CLASS-PC3 | FastEthernet0 | BR2-SW1 | FastEthernet0/4 |

The two links between HQ-CORE1 and HQ-CORE2 (G1/0/23 and G1/0/24) are one LACP bundle, Port-channel1.
