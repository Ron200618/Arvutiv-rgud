# Arvutivõrgud — CV-portfoolio

See portfoolio koondab arvutivõrkude teooriat ja praktilisi laboritöid. Materjalid käsitlevad pfSense tulemüüri ja võrguteenuste seadistamist, Checkmk monitooringut, Graylogi logihaldust, Ansible automatiseerimist ning OSI mudelit.

## Teemad

- **pfSense** — tulemüürireeglid, blokeeringud, NAT ja portide suunamine, võrkudevaheline liiklus, DHCP staatilised liisingud ning IPsec site-to-site tunnel.
- **Checkmk** — serverite ja teenuste monitooring ning pfSense jälgimine SNMP abil.
- **Graylog** — Linuxi serverite ja pfSense'i logide keskne kogumine ja haldus.
- **Ansible** — Checkmk agendi masspaigaldus ja automatiseeritud süsteemihaldus.
- **OSI mudel ja võrgunduse alused** — kihid 1–7, kordamisküsimused ning võrgukaablid ja nende otsastamine.

## Materjalid

### [pfSense tulemüür](pfsense-firewall/)

- [Tulemüüri põhiseadistus](pfsense-firewall/firewall-basics.md)
- [Blokeeringud](pfsense-firewall/firewall-blocking.md)
- [Portide suunamine ja NAT](pfsense-firewall/port-forwarding-nat.md)
- [Võrkudevaheline suhtlus](pfsense-firewall/inter-network-communication.md)
- [IPsec site-to-site tunnel](pfsense-firewall/ipsec-site-to-site.md)
- [DHCP staatilised liisingud](pfsense-firewall/dhcp-static-leases.md)

### [Monitooring ja logihaldus](monitoring-and-logging/)

- [Checkmk monitooring](monitoring-and-logging/checkmk-monitoring.md)
- [pfSense monitooring SNMP abil](monitoring-and-logging/pfsense-snmp-monitoring.md)
- [Graylogi logihaldus](monitoring-and-logging/graylog-log-management.md)

### [Automatiseerimine](automation/)

- [Ansible: Checkmk agendi paigaldamine](automation/ansible-checkmk-agent-installation.md)

### [Võrgunduse teooria](networking-theory/)

- [OSI kiht 1: füüsiline kiht](networking-theory/osi-layer-1-physical.md)
- [OSI kiht 2: andmelülikiht](networking-theory/osi-layer-2-data-link.md)
- [OSI kiht 3: võrgukiht](networking-theory/osi-layer-3-network.md)
- [OSI kiht 4: transpordikiht](networking-theory/osi-layer-4-transport.md)
- [OSI kihid 5–7](networking-theory/osi-layers-5-7.md)
- [Võrgunduse kordamisküsimused](networking-theory/networking-review-questions.md)
- [Võrgukaablite leidmine ja otsastamine](networking-theory/network-cable-identification.md)
