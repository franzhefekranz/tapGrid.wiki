## 10. Server in einer Linux-VM (VirtualBox)

Der Server-Teil braucht keine Pi-Hardware und läuft genauso in einer Linux-VM, z. B. auf einem vorhandenen Windows- oder Linux-Rechner mit VirtualBox. Die Terminals bleiben Raspberry Pis. In der VM entfallen DS3231, Display und Kartenleser; sie kann kein eigenes Terminal sein.

1. **VM anlegen**: Debian 12 oder 13 (64-bit) als ISO von debian.org, 1 CPU, 1–2 GB RAM, 16 GB Festplatte. Bei der Installation nur „SSH-Server“ und „Standard-Systemwerkzeuge“ auswählen, Benutzer `pi` anlegen (sonst die Pfade in den Dienstdateien anpassen).
2. **Netzwerk**: in VirtualBox unter **Ändern → Netzwerk → Angeschlossen an: Netzwerkbrücke** wählen. Mit der Standardeinstellung „NAT“ erreichen die Terminals die VM nicht. Im Router eine feste Adresse für die VM vergeben.
3. **Uhrzeit**: In VirtualBox die Gasterweiterungen installieren oder nur chrony verwenden. Die VM holt die Zeit aus dem Internet und gibt sie per chrony an die Terminals weiter (`chrony-server.conf` wie in 4.6, ohne den DS3231-Teil). Ohne Internet läuft die Uhr der VM mit der Uhr des Wirtsrechners weiter.
4. **Software**: Abschnitte 5.1 `(Pakete „Server“)`, 5.2–5.5, 5.7 und 7.1, 7.5 wie beim Pi. Hostname in der VM mit `sudo hostnamectl set-hostname tapgrid` setzen; damit `tapgrid.local` im Netz funktioniert, `sudo apt install avahi-daemon`.
5. **Firewall** (falls aktiv, z. B. `ufw`): Ports 80, 443 (HTTPS) und 123/UDP (Zeit für die Terminals) freigeben.
6. **Sicherung**: zusätzlich zu 8.1 die VM regelmäßig exportieren oder Snapshots anlegen (VirtualBox: **Maschine → Sicherungspunkt erstellen**). Die VM muss dauerhaft laufen, solange gestempelt wird; im Wirtsrechner Energiesparmodus und automatische Neustarts für Updates entsprechend einstellen.

Vorteil der VM: Datensicherung und Hardware-Ausfall sind über die vorhandene IT abgedeckt. Nachteil: Fällt der Wirtsrechner aus, puffern die Terminals, bis er wieder läuft (mit 7.6 auch über einen Stromausfall der Terminals hinweg).
