# Rrjeti i nje qendre trajnimi

*[Read in English](README.md)*

Ky eshte nje lab ne Cisco Packet Tracer per nje qender te vogel trajnimi, ku stafi, studentet dhe mysafiret perdorin te njejtat switcha dhe te njejtin router. Ideja eshte e thjeshte: te gjithe kane internet, por jo te gjithe kane qasje kudo.

Eshte projekt per ushtrime, jo rrjeti i ndonje kompanie te vertete.

![Skema e rrjetit](topology.png)

## Cka duhet te beje

- Stafi hyn ne serverin e vet dhe ne pajisjet e rrjetit.
- Studentet kane internet, por nuk hyjne dot ne pajisjet e stafit.
- Mysafiret kane vetem internet, asgje tjeter.
- Nese prishet njeri nga dy kabllot mes switchave, askush nuk duhet ta verej.

## Adresat

| VLAN | Per ke | Rrjeti | Gateway | DHCP |
|---|---|---|---|---|
| 10 | Stafi | 10.10.10.0/24 | 10.10.10.1 | Nga .21 |
| 20 | Klasa | 10.10.20.0/24 | 10.10.20.1 | Nga .21 |
| 30 | Mysafiret | 10.10.30.0/24 | 10.10.30.1 | Nga .21 |
| 99 | Menaxhimi | 10.10.99.0/24 | 10.10.99.1 | Jo, vetem statike |
| 998 | Native VLAN | Nuk ka | Nuk ka | Jo |
| 999 | Portat e lira | Nuk ka | Nuk ka | Jo |

## Pse keshtu

| Zgjedhja | Arsyeja |
|---|---|
| Router-on-a-stick | Nje port i routerit mjafton per te gjitha VLAN-et ne nje vend te vogel |
| EtherChannel (LACP) | Dy kabllot mes switchave punojne si nje, dhe nese bie njeri, vazhdon tjetri |
| DHCP ne R1 | E lidh kompjuterin dhe e merr vete adresen e duhur |
| NAT overload | Te gjithe dalin ne internet me nje adrese publike |
| Access lists | Studentet dhe mysafiret ndalen qe te gateway i tyre |
| Port security | Nje pajisje per port |
| PortFast dhe BPDU Guard | Kompjuteri lidhet shpejt, e nese dikush fut nje switch, porti mbyllet |
| SSH me access list | Vetem stafi dhe menaxhimi mund te hyjne ne pajisje |

## A punon?

E testuar ne Packet Tracer 9.0.1, me 28 dhjetor 2026.

| # | Testi | Duhet | Rezultati |
|---|---|---|---|
| 1 | Shiko adresen ne secilin PC | Nga VLAN-i i vet | Po, ne te pese |
| 2 | STAFF-PC1 ping STAFF-PC2 | Punon | 4 nga 4 pergjigje |
| 3 | STAFF-PC1 ping CLASS-PC2 | Punon | 3 nga 4, i pari humbi |
| 4 | CLASS-PC1 ping FILE-SRV | Bllokohet | E bllokon R1 |
| 5 | GUEST-PC ping FILE-SRV | Bllokohet | E bllokon R1 |
| 6 | GUEST-PC hap `http://www.lab.test` | Hapet | Hapet, por heren e pare pak ngadale |
| 7 | STAFF-PC1 provon `ssh -l admin 10.10.99.1` | Kerkon fjalekalimin | E kerkon |
| 8 | CLASS-PC1 provon `ssh -l admin 10.10.20.1` | Refuzohet | Refuzohet |
| 9 | Fiket Fa0/23 ne SW1, pastaj STAFF-PC1 ping STAFF-PC2 | Prape punon | 4 nga 4 pergjigje |
| 10 | `show ip nat translations` ne R1 | Del 203.0.113.2 | Del 203.0.113.2 |

Ping-u i humbur te testi 3 ka shume gjasa te jete nga ARP: kur niset paketa e pare, pajisjet ende po e gjejne njera-tjetren.

### Fotot

Gjithcka e ndezur dhe ne pune:

![Te gjitha lidhjet jeshile](screenshots/topology-running.png)

Nje PC i klases provon te hyje te serveri i stafit:

![Ping i bllokuar nga klasa](screenshots/classroom-blocked.png)

Nje mysafir hap faqen:

![Faqja e hapur nga mysafiri](screenshots/guest-web.png)

Trafiku i mysafirit del me adresen publike:

![Tabela NAT](screenshots/nat-table.png)

## E prishur me qellim

Per ushtrim, VLAN 20 u hoq nga lidhja mes dy switchave.

**Cka ndodhi:** CLASS-PC2 nuk merrte me adrese (`DHCP request failed`), kurse STAFF-PC2 ne te njejtin switch punonte pa problem.

**Si u gjet:**

1. Stafi ne SW2 punonte, pra switchi dhe kabllot ishin ne rregull. Problemi ishte vetem te VLAN 20.
2. `show vlan brief` tregoi se Fa0/2 ishte ne VLAN 20, pra edhe porti ishte mire.
3. `show interfaces trunk` tregoi se ne Po1 kalonin vetem 10, 30, 99 dhe 998. Mungonte 20.

**Rregullimi**, ne SW2:

```
interface Port-channel1
 switchport trunk allowed vlan add 20
```

Pas kesaj, me `ipconfig /renew` CLASS-PC2 e mori prape adresen: 10.10.20.22.

## Cka mund te jete me mire

- Nese bie R1, bie krejt rrjeti. Do te ndihmonte nje router i dyte me HSRP.
- I gjithe trafiku mes VLAN-eve kalon ne nje kabllo. Per nje vend me te madh duhet switch layer 3.
- Access lists nuk i percjellin lidhjet ashtu si nje firewall i vertete.

## Provoje vete

Hape `training-center-lab.pkt` ne Packet Tracer 9.0.1 dhe prit rreth nje minute derisa te behen jeshile te gjitha lidhjet. Hyrja eshte `admin` me fjalekalimin `CHANGE_THIS`. Eshte vetem per lab, mos e perdor ne pajisje te verteta.

Konfigurimet e seciles pajisje jane ne folderin `configs`.
