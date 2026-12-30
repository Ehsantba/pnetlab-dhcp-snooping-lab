## 🛡️ Teil 2: Dynamic ARP Inspection (DAI)

Nachdem durch **DHCP Snooping** verhindert wurde, dass ein nicht autorisierter DHCP-Server (`R-ROGUE`) falsche IP-Adressen verteilt, schützt **Dynamic ARP Inspection (DAI)** das Netzwerk vor **ARP-Spoofing / ARP-Poisoning**-Angriffen und daraus resultierenden **Man-in-the-Middle-Attacken** auf Layer 2.

DAI nutzt die zuvor aufgebaute **DHCP Snooping Binding Table**, um jedes ARP-Paket auf **Untrusted Ports** zu validieren. Stimmt die Zuordnung von IP-Adresse, MAC-Adresse, VLAN und Port nicht mit der Tabelle überein, wird das Paket verworfen (**Dropped**).

### ⚙️ Konfiguration auf dem Switch

DAI wird auf `VLAN 10` aktiviert. Ausschließlich der Uplink zum autorisierten Router/Gateway (`R-DHCP` an `Gi0/2`) wird als **Trusted** definiert.

```ios
Switch> enable
Switch# configure terminal
Switch(config)# ip arp inspection vlan 10
Switch(config)# interface GigabitEthernet0/2
Switch(config-if)# ip arp inspection trust
Switch(config-if)# end
Switch# write memory
```

### 🔍 Überprüfung der Konfiguration

```ios
Switch# show ip arp inspection vlan 10
Switch# show ip arp inspection interfaces
```

* `VLAN 10` muss sich im Zustand **Enabled / Active** befinden.
* Nur `GigabitEthernet0/2` ist als **Trusted** markiert; alle anderen Ports (inkl. `Gi0/0` für `VPC3` und `Gi0/3` für `R-ROGUE`) bleiben **Untrusted**.

### 🧪 Angriffssimulation & Validierung (ARP Spoofing)

1. **Legitimer Client (`VPC3`):**
   Über `ip dhcp` bezieht `VPC3` seine IP-Adresse (`192.168.10.x`) vom autorisierten Server `R-DHCP` und wird in der DHCP Snooping Binding Table registriert. Der Ping zum Gateway `192.168.10.1` ist weiterhin erfolgreich.

2. **Angriff durch `R-ROGUE` (an `Gi0/3`):**
   Der Angreifer konfiguriert fälschlicherweise die Gateway-IP `192.168.10.1` auf seinem Interface und versucht, den Client `VPC3` (`192.168.10.2`) zu erreichen:

   ```ios
   Router> enable
   Router# configure terminal
   Router(config)# interface GigabitEthernet0/0
   Router(config-if)# ip address 192.168.10.1 255.255.255.0
   Router(config-if)# no shutdown
   Router(config-if)# end
   Router# ping 192.168.10.2
   ```

   **Ergebnis:** `Success rate is 0 percent (0/5)` – der Angriff wird blockiert.

3. **Nachweis auf dem Switch:**

   ```ios
   Switch# show ip arp inspection statistics vlan 10
   ```

   **Auszug aus der Ausgabe:**
   * **Forwarded:** `6` (legitimer Datenverkehr über `VPC3` / `R-DHCP`)
   * **DHCP Permits:** `4`
   * **Dropped:** `7` (**DHCP Drops:** `7`) – alle gefälschten ARP-Pakete von `R-ROGUE` wurden erfolgreich verworfen.

### ✅ Fazit

Durch die Kombination aus **DHCP Snooping** und **Dynamic ARP Inspection (DAI)** ist `VLAN 10` sowohl gegen Rogue DHCP Server als auch gegen ARP-Spoofing auf Layer 2 wirksam abgesichert.