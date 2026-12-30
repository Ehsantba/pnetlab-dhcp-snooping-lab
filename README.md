# Cisco DHCP Snooping & Rogue DHCP Mitigation Lab (PNETLab)

## 1. Projektübersicht
Dieses Lab demonstriert die Implementierung und Überprüfung von **DHCP Snooping** auf einem Cisco vIOS-L2-Switch in einer **PNETLab**-Umgebung. Ziel ist es, **Rogue DHCP Server**-Angriffe innerhalb eines lokalen Netzwerks (VLAN 10) abzuwehren und sicherzustellen, dass Clients ausschließlich IP-Adressen von einem autorisierten DHCP-Server erhalten.

Zudem bildet die dabei aufgebaute **DHCP Snooping Binding Table** die Grundlage für weiterführende Sicherheitsmechanismen wie **Dynamic ARP Inspection (DAI)** und **IP Source Guard (IPSG)**.

---

## 2. Topologie
![Netzwerktopologie](topology.png)

### Geräte- und Port-Übersicht
| Gerät | Schnittstelle | VLAN | IP-Adresse | Rolle / Vertrauensstatus |
| :--- | :--- | :--- | :--- | :--- |
| **Switch** | `Gi0/0` | `10` | - | Access-Port (`Untrusted`, `Port Security`) |
| **Switch** | `Gi0/1` | `20` | - | Access-Port (`VPC4`) |
| **Switch** | `Gi0/2` | `10` | - | Uplink zu `R-DHCP` (**`Trusted`**) |
| **Switch** | `Gi0/3` | `10` | - | Verbindung zu `R-ROGUE` (**`Untrusted`**) |
| **R-DHCP** | `Gi0/0` | `10` | `192.168.10.1/24` | Autorisierter DHCP-Server (`EMPLOYEES`) |
| **R-ROGUE** | `Gi0/0` | `10` | `192.168.99.1/24` | Angreifer / Rogue DHCP (`ROGUE_POOL`) |
| **VPC3** | `eth0` | `10` | `DHCP` | Legitimer Client |

---

## 3. Wichtige Konfigurationen

### Switch (`Switch` – DHCP Snooping)
Aktivierung von DHCP Snooping für VLAN 10. Nur der Port `Gi0/2` (autorisierter Router) wird als **Trusted** markiert; alle anderen Ports bleiben standardmäßig **Untrusted**.

```ios
ip dhcp snooping
ip dhcp snooping vlan 10
no ip dhcp snooping information option
!
interface GigabitEthernet0/0
 switchport mode access
 switchport access vlan 10
!
interface GigabitEthernet0/2
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping trust
!
interface GigabitEthernet0/3
 switchport mode access
 switchport access vlan 10
```

### Autorisierter DHCP-Server (`R-DHCP`)
```ios
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
ip dhcp pool EMPLOYEES
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
```

### Rogue DHCP-Server (`R-ROGUE`)
```ios
interface GigabitEthernet0/0
 ip address 192.168.99.1 255.255.255.0
 no shutdown
!
ip dhcp pool ROGUE_POOL
 network 192.168.99.0 255.255.255.0
 default-router 192.168.99.1
```

---

## 4. Testszenarien & Verifizierung

### Szenario 1: Normalbetrieb
* Auf `VPC3` wird `ip dhcp` ausgeführt.
* Der Client erhält erfolgreich die IP-Adresse **`192.168.10.2/24`** mit dem Gateway **`192.168.10.1`** von `R-DHCP`.
* Die Zuweisung wird auf dem Switch in der Binding Table gespeichert (`show ip dhcp snooping binding`).

### Szenario 2: Angriffssimulation (Rogue DHCP aktiv)
* `R-ROGUE` ist auf `Gi0/3` (VLAN 10, `Untrusted`) aktiv und bietet IP-Adressen aus dem Subnetz `192.168.99.0/24` an.
* Bei erneuter DHCP-Anfrage durch `VPC3` (`ip dhcp`) bezieht der Client weiterhin ausschließlich seine Konfiguration von `R-DHCP` (`192.168.10.1`).

### Szenario 3: Isolationstest (Nachweis der Schutzwirkung)
* Der autorisierte Uplink-Port `Gi0/2` auf dem Switch wurde vorübergehend deaktiviert (`shutdown`).
* Bei einer neuen DHCP-Anfrage von `VPC3` meldete der Client **`Can't find dhcp server`**.
* **Ergebnis:** Selbst ohne verfügbaren autorisierten Server verhindert der Switch zuverlässig, dass `VPC3` eine gefälschte IP-Adresse von `R-ROGUE` akzeptiert.

---

## 5. Troubleshooting & Erkenntnisse (Lessons Learned)
* **Port Security (`err-disabled`):** Beim Wechsel von Geräten an `Gi0/0` wurde der Port durch eine vorherige `sticky`-MAC-Adresse gesperrt. Nach dem Entfernen des alten Eintrags und `no shutdown` war der Port wieder einsatzbereit.
* **Verhalten von `vIOS-L2` bei Statistiken:** Der Zähler `Packets Dropped From untrusted ports` in `show ip dhcp snooping statistics` blieb in diesem Image bei `0`, da der Switch die `DHCP Discover`-Broadcasts im VLAN 10 gar nicht erst an den untrusted Port `Gi0/3` weiterleitete (nachgewiesen durch `debug ip dhcp server packet` auf `R-ROGUE` sowie den Isolationstest).

---

## 6. Nächste Schritte / Erweiterungsmöglichkeiten
* Implementierung von **Dynamic ARP Inspection (DAI)** unter Nutzung der DHCP Snooping Binding Table.
* Aktivierung von **IP Source Guard (IPSG)** zum Schutz vor IP-Spoofing.
* Speicherung der vollständigen `running-config`-Dateien im Unterordner `/configs`.
* 
## 🛡️ Teil 2: Dynamic ARP Inspection (DAI)
Die vollständige Dokumentation zur Konfiguration und Validierung von DAI findest du hier: [DAI Lab Dokumentation (Deutsch)](./dai_lab_documentation_german.md).
