# Rrjeti i një kompanie HR: selia qendrore dhe dy degë

[English](README.md) | **Shqip**

Një laborator në Cisco Packet Tracer i ndërtuar rreth temave të CCNA. Lidh selinë qendrore dhe dy degët e një kompanie të burimeve njerëzore, gjithsej 45 pajisje. Kompania është e trilluar dhe të gjitha fjalëkalimet këtu janë vetëm për laborator.

![Topologjia](topology.png)

## Skenari

Kompania merret me pagat dhe rekrutimin për biznese të tjera, prandaj ruan të dhëna personale që shumica e stafit të vet nuk duhet t'i shohë kurrë. Ka tri lokacione:

- **Selia qendrore**: burimet njerëzore (HR), pagat, IT, serverët dhe faqja publike e karrierës.
- **Dega 1, rekrutimi**: rekrutuesit dhe një dhomë ku kandidatët plotësojnë formularë në një kompjuter të përbashkët.
- **Dega 2, trajnimi**: trajnerët dhe një klasë plot me njerëz që nuk punojnë për kompaninë.

Kandidatët, pjesëmarrësit në trajnime dhe mysafirët në Wi-Fi përdorin të gjithë kabllot dhe pikat e qasjes të kompanisë. Asnjëri prej tyre nuk duhet t'i afrohet sistemit të HR-it. Pjesa më e madhe e dizajnit vjen pikërisht nga kjo.

## Si është ndërtuar

**Selia qendrore** ka dy switch-a kryesorë që e mbulojnë njëri-tjetrin. HSRP i ndan VLAN-et mes tyre, kështu që punojnë të dy, dhe Rapid PVST+ ndjek të njëjtën ndarje. Switch-at e qasjes lidhen me të dy.

**Dega 1** është versioni për zyrë të vogël: një router, një switch, router-on-a-stick dhe DHCP në vetë router-in.

**Dega 2** përdor një switch të shtresës 3 për rrugëzimin mes VLAN-eve, kurse kërkesat DHCP përcillen përmes WAN-it te serveri në selinë qendrore.

**WAN-i** ka dy rrugë. Metro Ethernet është kryesorja. Nëse bie, OSPF e kalon trafikun në një tunel GRE të mbrojtur me IPsec përmes internetit. Secila degë ka edhe linjën e vet të internetit, dhe nëse ajo ndërpritet, përdor atë të selisë qendrore.

Detajet e plota janë te [plani i adresimit](docs/addressing.md) dhe [tabela e kabllove](docs/cabling.md) (në anglisht).

## Kush ku ka qasje

| Nga | Sistemi i HR-it | Faqja e karrierës | Interneti | Rrjeti i brendshëm |
|---|---|---|---|---|
| HR dhe pagat | Vetëm web | Po | Po | Po |
| IT | Gjithçka | Po | Po | Po, dhe i vetmi nënrrjet me leje për SSH |
| Rekrutuesit (Dega 1) | Vetëm HTTPS | Po | Po | Po |
| Trajnerët (Dega 2) | Jo | Po | Po | Po |
| Kompjuteri i intervistave | Jo | Po | Jo | Jo |
| Klasa dhe Wi-Fi i mysafirëve | Jo | Po | Po | Jo |
| Interneti publik | Jo | Po | | Jo |

Serveri i karrierës qëndron në një DMZ të veçantë. Mund t'u përgjigjet kërkesave, por nuk mund të nisë lidhje drejt rrjetit të kompanisë.

## Temat e CCNA që mbulohen

| Fusha e provimit | Në këtë laborator |
|---|---|
| Qasja në rrjet | VLAN, trunk 802.1Q, VLAN për zë, Rapid PVST+, PortFast, EtherChannel me LACP, Wi-Fi me WPA2 |
| Lidhshmëria IP | Rrugëzim mes VLAN-eve në dy mënyra, OSPFv2 me autentikim, rrugë statike dhe të parazgjedhura, rrugë statike dhe floating për IPv6, HSRP |
| Shërbimet IP | DHCP server dhe relay, DNS, NAT/PAT dhe NAT statik, NTP, syslog, SNMP, QoS, SSH |
| Siguria | ACL standarde, të zgjeruara dhe IPv6, port security, DHCP snooping, dynamic ARP inspection, BPDU Guard, AAA me RADIUS |
| Përtej provimit | GRE mbi IPsec, telefona IP me Cisco Unified Communications Manager Express |

Automatizimi dhe programueshmëria është e vetmja fushë e provimit që ky laborator nuk e prek.

## Provoje vetë

Të duhet Packet Tracer 9.0.1. Një version më i vjetër me gjasë nuk do ta hapë skedarin.

1. Hape `hr-company-lab.pkt` dhe jepi nja dy minuta. OSPF, HSRP dhe DHCP duhet të stabilizohen.
2. Në BR1-RTR shkruaj `show ip route 10.10.10.0`. Rruga kalon nga GigabitEthernet0/0/1, pra nga lidhja Metro Ethernet.
3. Në METRO-E fike portën `FastEthernet0/3`. Prit rreth një minutë dhe përsërite të njëjtën komandë. Tani rruga kalon nga Tunnel1.
4. Nga HR-PC1 hape `https://hr.hrcompany.lab` në shfletues. Pastaj provo të njëjtën gjë nga CLASS-PC1.
5. Riktheje portën me `no shutdown`.

Dy laptopët dhe telefoni i mysafirit nuk janë të lidhur në Wi-Fi në skedarin e ruajtur. Për ta lidhur njërin, hape, shko te Config > Wireless0 dhe shkruaj emrin e rrjetit dhe fjalëkalimin WPA2.

Llogaritë dhe fjalëkalimet janë te [docs/lab-logins.md](docs/lab-logins.md), kurse [docs/test-results.md](docs/test-results.md) tregon çfarë u testua dhe çfarë jo.

## Çfarë shkoi keq gjatë punës

- **Trafiku privat po dilte te ISP-ja.** Për pak kohë pas ndezjes, para se OSPF t'i mësonte lokacionet e tjera, Dega 1 e përdorte rrugën e parazgjedhur për adresat e selisë qendrore dhe i përkthente me NAT. Tani lista e NAT-it e anashkalon çdo gjë që shkon drejt 10.0.0.0/8, dhe një rrugë drejt Null0 e hedh poshtë.
- **LACP mbetej i pezulluar.** Portat e switch-ave kryesorë ishin tashmë trunk kur hynë në grup. Duhej të hynin së pari në grup, e pastaj trunk-u të vendosej te port-channel.
- **DHCP nuk punonte mbi EtherChannel.** Packet Tracer nuk lejon që një port-channel të shënohet si i besuar për DHCP snooping, prandaj e përdorin vetëm dy switch-at kryesorë.
- **`login block-for` i bllokoi të gjithë.** Kur aktivizohet, Packet Tracer e zëvendëson listën e SSH-së me një që i bllokon të gjithë dhe nuk e kthen më. U desh të hiqej.
- **OSPFv3 jepte rrugë të ndryshme sa herë që hapej skedari.** IPv6 tani përdor rrugë statike, që sillen njësoj çdo herë.
- **Politika e QoS-it zhdukej pas rihapjes** në të vetmen portë WAN që punonte me 1 Gbps. Me 100 Mbps, si te degët, qëndron.

## Kufizimet

- VPN-ja përdor çelës të përbashkët dhe grupin 5 të Diffie-Hellman. Në një rrjet të vërtetë duhet grup më i fortë, dhe për OSPF diçka më e mirë se MD5.
- HQ-RTR1 është i vetmi router me internet në selinë qendrore, prandaj nëse bie ai, bien të dy tunelet VPN.
- IPv6 punon mes lokacioneve, por nuk ka dalje në internet dhe nuk kalon në VPN kur bie Metro Ethernet.

## Skedarët

```
hr-company-lab.pkt         laboratori
configs/                   konfigurimi i çdo router-i dhe switch-i
docs/addressing.md         VLAN-et, nënrrjetet, lidhjet WAN
docs/cabling.md            çdo kabllo, portë për portë
docs/lab-logins.md         llogaritë e pajisjeve të laboratorit
docs/test-results.md       çfarë u testua dhe rezultati
topology.png               fotografia më sipër
```
