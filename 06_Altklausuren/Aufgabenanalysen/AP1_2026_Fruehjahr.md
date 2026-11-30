---
typ: aufgabenanalyse
exam_id: "AP1_2026_Fruehjahr"
pruefung: "AP1"
jahr: 2026
termin: "Fruehjahr"
punkte: 100
status: visuell_geprueft
---
# Altklausur-Analyse: AP1 Frühjahr 2026 – Logistikzentrum Pulling AG (Novo-Sys-Tech OHG)

- **Klausur-PDF:** [AP1_2026_Fruehjahr_Aufgaben.pdf](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf>)
- **Erfasste Teilaufgaben:** 27 (100 Punkte)

## Aufgabe 1aa (4 Punkte) · Operator: Beschreiben

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 1](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=1>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/IT-Sicherheit Grundlagen|IT-Sicherheit Grundlagen]], [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Sicherheitsmanagement und Maßnahmen|Sicherheitsmanagement und Maßnahmen]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/IT_Sicherheit_Skript_Wittmann|IT_Sicherheit_Skript_Wittmann]] (S. [70, 83]), [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Abded_Mitschriften|FU_IT_2LJ_Abded_Mitschriften]] (S. [5])
- **Handlungssituation:** Systemhaus Novo-Sys-Tech OHG richtet IT-Infrastruktur im neuen Logistikzentrum der Pulling AG ein; Analyse beschaffter Überwachungskameras.
- **Gefordert:** Zwei mögliche Konsequenzen der Kamera-Voreinstellung 'no default passwords' (Setup-Spezifikation) beschreiben.

### Erwartungshorizont / Bewertungsmaßstab
- Höhere Sicherheit / Schutz vor unbefugtem Zugriff, da keine bekannten Standardpasswörter (wie admin/admin) ausgenutzt werden können (2 P.).
- Erhöhter bzw. zwingender Erstkonfigurationsaufwand (bei Inbetriebnahme muss individuell ein Passwort gesetzt werden, z. B. lokal über USB-C/Setup-Tool; bei Vergessen ggf. Werksreset nötig) (2 P.).

### Typische Prüfungsfallen
- Nur allgemeine Passwortregeln nennen statt konkreter Konsequenzen fehlender Standardpasswörter (Sicherheit + Inbetriebnahmeaufwand).
- Nur eine Konsequenz statt zwei beschreiben.

## Aufgabe 1ab (2 Punkte) · Operator: Nennen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 1](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=1>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Physische Sicherheit und Infrastruktur|Physische Sicherheit und Infrastruktur]], [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Computergrundbegriffe|Computergrundbegriffe]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/Grundausbildung_IT|Grundausbildung_IT]] (S. [8])
- **Handlungssituation:** Analyse der Leistungsaufnahme der Überwachungskameras (Typical 5 W, Max. without heater with IR 13 W, Max. with heater with IR 24 W).
- **Gefordert:** Zweck nennen, warum Kameravarianten mit 'IR' (InfraRed night vision) bzw. 'heater' (Heizung) angeboten werden.

### Erwartungshorizont / Bewertungsmaßstab
- IR (Infrarot): Nachtsichtfunktion zur Überwachung bei Dunkelheit / schlechten Lichtverhältnissen (850 nm IR LED) (1 P.).
- Heater (Heizung): Einsatz im Außenbereich bzw. bei niedrigen Temperaturen / Frost, um Beschlagen/Vereisen der Optik und Kälteschäden zu verhindern (1 P.).

### Typische Prüfungsfallen
- Nur den Stromverbrauch vergleichen, statt den konkreten Einsatzzweck (Nachtsicht bzw. Kälte-/Außeneinsatz) zu nennen.

## Aufgabe 1ac (4 Punkte) · Operator: Auswählen und Berechnen

- **Aufgabentyp:** `berechnung`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 2](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=2>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Elektrotechnik/Elektrische Leistung|Elektrische Leistung]], [[03_Themen/Visuell_geprueft/Elektrotechnik/Elektrotechnik-Rechenmethoden|Elektrotechnik-Rechenmethoden]], [[03_Themen/Visuell_geprueft/Elektrotechnik/SI-Vorsätze und Einheitenumrechnung|SI-Vorsätze und Einheitenumrechnung]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/It_Elektro_Wild_01_AB_Ladung_Q|It_Elektro_Wild_01_AB_Ladung_Q]] (S. [28, 45, 48]), [[02_Faecher/ITT_IT_Technik/Quellen/IT_Tech_2LJ_Liebscher_Mitschrift|IT_Tech_2LJ_Liebscher_Mitschrift]] (S. [16])
- **Handlungssituation:** Stromversorgung der Kamera in der Variante 'with heater, with IR' (24 W) über Power over Ethernet (PoE).
- **Gefordert:** Passenden IEEE 802 Standard aus Tabelle (802.3af: 6,49-12,95 W; 802.3at: 12,95-25,50 W) für 24 W wählen und maximale Stromstärke in mA bei U = 48 V mit P = U * I berechnen.

### Erwartungshorizont / Bewertungsmaßstab
- Auswahl Standard: IEEE 802.3at (PoE+, 12,95–25,50 W deckt 24 W ab) (1 P.).
- Formelumstellung I = P / U und Einsetzen von P = 24 W, U = 48 V -> I = 24 W / 48 V = 0,5 A (2 P.).
- Umrechnung in Milliampere: 0,5 A = 500 mA (1 P.).

### Typische Prüfungsfallen
- Ergebnis in Ampere (0,5 A) belassen und Umrechnung in mA (500 mA) vergessen.
- Mit 25,50 W (Standard-Maximum) statt 24 W (Kamera-Maximalaufnahme) oder mit 13 W rechnen.

## Aufgabe 1ad (4 Punkte) · Operator: Berechnen

- **Aufgabentyp:** `berechnung`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 2](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=2>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/SI- und IEC-Dateneinheiten|SI- und IEC-Dateneinheiten]], [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Netzwerktechnik und Netzplan|Netzwerktechnik und Netzplan]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell|FU_IT_2LJ_Ott_OSI_Modell]] (S. [6, 7, 8]), [[02_Faecher/ITT_IT_Technik/Quellen/Otma_Netzwerkt|Otma_Netzwerkt]] (S. [4, 5])
- **Handlungssituation:** Konfiguration des Video-Live-Streams der Überwachungskamera über das Netzwerk.
- **Gefordert:** Erforderliche Datenübertragungsrate in Mbit/s bei 1920x1080@30fps, 24 bit Farbtiefe und Komprimierung auf 30 % berechnen, auf volle Mbit/s runden und Rechenweg angeben.

### Erwartungshorizont / Bewertungsmaßstab
- Unkomprimierte Datenrate pro Sekunde: 1920 * 1080 * 24 bit * 30 / s = 1.492.992.000 bit/s = 1.492,992 Mbit/s (2 P.).
- Komprimierung auf 30 %: 1.492,992 Mbit/s * 0,30 = 447,8976 Mbit/s (1 P.).
- Runden auf volle Mbit/s: 448 Mbit/s (1 P.).

### Typische Prüfungsfallen
- Formulierungsfalle 'Komprimierung auf 30 %' (* 0,30) mit 'Komprimierung um 30 %' (* 0,70) verwechseln.
- SI-Faktor 10^6 für Mbit/s mit IEC-Faktor 2^20 verwechseln (Übertragungsraten sind immer SI/dezimal).
- Durch 8 teilen (Byte) und am Ende Rückumrechnung in Bit vergessen.

## Aufgabe 1b (5 Punkte) · Operator: Berechnen

- **Aufgabentyp:** `berechnung`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 2](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=2>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/SI- und IEC-Dateneinheiten|SI- und IEC-Dateneinheiten]], [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Backup und Datensicherung|Backup und Datensicherung]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Abded_Mitschriften|FU_IT_2LJ_Abded_Mitschriften]] (S. [6, 7]), [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell|FU_IT_2LJ_Ott_OSI_Modell]] (S. [6, 7])
- **Handlungssituation:** Dimensionierung des Speichers für Videoaufnahmen von vier Kameras.
- **Gefordert:** Notwendige Speicherkapazität in TiB für 4 Kameras über 72 Stunden berechnen (Fallback-Rate 482 Mbit/s), aufrunden und Rechenweg angeben.

### Erwartungshorizont / Bewertungsmaßstab
- Gesamtzeit in Sekunden: 72 h * 3600 s/h = 259.200 s; Gesamtdatenmenge mit 4 Kameras: 4 * 259.200 s * Rate (bei 448 Mbit/s: 464.486.400 Mbit = 58.060.800 MB; bei Fallback 482 Mbit/s: 499.737.600 Mbit = 62.467.200 MB) (2 P.).
- Umrechnung von Bit/s in Byte (÷ 8) und von Bytes in TiB (÷ 1024^4) (2 P.).
- Ergebnis aufrunden: bei 448 Mbit/s ≈ 52,81 TiB -> 53 TiB; bei Fallback 482 Mbit/s ≈ 56,81 TiB -> 57 TiB (1 P.).

### Typische Prüfungsfallen
- Division durch 8 (Bit -> Byte) oder Multiplikation mit 4 Kameras vergessen.
- Dezimal (TB = 10^12) statt binär (TiB = 1024^4) teilen.
- Nicht aufrunden (Abrunden statt Aufrunden bei Speicherauslegung).

## Aufgabe 1ca (1 Punkte) · Operator: Nennen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 3](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=3>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Computergrundbegriffe|Computergrundbegriffe]], [[03_Themen/Visuell_geprueft/Deutsch_Englisch_Kommunikation/Reading Comprehension and Case Studies|Reading Comprehension and Case Studies]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/Grundausbildung_IT|Grundausbildung_IT]] (S. [8]), [[02_Faecher/Englisch/Quellen/Englisch|Englisch]] (S. [46, 48])
- **Handlungssituation:** Anzeige der vier Kamerabilder auf vier Monitoren am Überwachungs-PC mittels Daisy Chaining (DisplayPort/Thunderbolt MST).
- **Gefordert:** Einen Vorteil der Verbindungsart Daisy Chaining nennen (aus englischer Beschreibung ableitbar).

### Erwartungshorizont / Bewertungsmaßstab
- Nur ein einziger Videoausgang am PC erforderlich / geringerer Verkabelungsaufwand (weniger lange Kabel zum PC, aufgeräumter Arbeitsplatz) (1 P.).

### Typische Prüfungsfallen
- Vorteile nennen, die nicht zum Daisy Chaining passen (z. B. höhere Bildqualität).

## Aufgabe 1cb (3 Punkte) · Operator: Erläutern

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 3](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=3>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Computergrundbegriffe|Computergrundbegriffe]], [[03_Themen/Visuell_geprueft/Deutsch_Englisch_Kommunikation/Reading Comprehension and Case Studies|Reading Comprehension and Case Studies]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/Grundausbildung_IT|Grundausbildung_IT]] (S. [8]), [[02_Faecher/Englisch/Quellen/Englisch|Englisch]] (S. [46, 48])
- **Handlungssituation:** Technische Umsetzung von Daisy Chaining mit vier Monitoren via DisplayPort / Thunderbolt MST.
- **Gefordert:** Die technischen Voraussetzungen für die Nutzung von Daisy Chaining (DisplayPort/Thunderbolt MST) erläutern.

### Erwartungshorizont / Bewertungsmaßstab
- PC/Grafikkarte muss einen DisplayPort (ab 1.2) oder Thunderbolt-Ausgang mit Multi-Stream Transport (MST) unterstützen (1 P.).
- Monitore müssen DisplayPort/Thunderbolt MST unterstützen und sowohl über einen Eingang (DP-In) als auch einen Ausgang (DP-Out) zum Durchschleifen verfügen (Ausnahme ggf. letzter Monitor) (1 P.).
- Ausreichende Bandbreite der Schnittstelle/Kabel für alle 4 Videoströme (Auflösung/Bildwiederholrate) sowie geeignete DP-/Thunderbolt-Kabel (1 P.).

### Typische Prüfungsfallen
- Nur 'passende Kabel' nennen, ohne MST-Unterstützung sowie DP-In und DP-Out an den Monitoren zu erläutern.

## Aufgabe 1cc (2 Punkte) · Operator: Verbinden / Zeichnen

- **Aufgabentyp:** `diagramm`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 3](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=3>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Computergrundbegriffe|Computergrundbegriffe]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/Grundausbildung_IT|Grundausbildung_IT]] (S. [8])
- **Handlungssituation:** Skizze mit vier Monitoren und Abbildung des I/O-Panels des Tower-PCs.
- **Gefordert:** In der Skizze die vier Monitore nach dem Daisy-Chaining-Verfahren mit einer dafür geeigneten Schnittstelle am I/O-Panel (DisplayPort oder Thunderbolt/USB-C mit Blitz-Symbol) verbinden.

### Erwartungshorizont / Bewertungsmaßstab
- Korrekte Schnittstelle am I/O-Panel gewählt (DisplayPort-Buchse oder Thunderbolt-USB-C-Buchse mit Blitz-Symbol, NICHT HDMI/USB-A/RJ45) (1 P.).
- Reihenschaltung korrekt eingezeichnet: I/O-Panel -> Monitor 1 -> Monitor 2 -> Monitor 3 -> Monitor 4 (1 P.).

### Typische Prüfungsfallen
- HDMI-Buchse am I/O-Panel verwenden (HDMI unterstützt kein MST Daisy Chaining).
- Alle Monitore sternförmig direkt am PC anschließen statt in Reihe.

## Aufgabe 2a (4 Punkte) · Operator: Errechnen

- **Aufgabentyp:** `berechnung`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 4](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=4>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/IPv4-Adressierung und Subnetting|IPv4-Adressierung und Subnetting]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Zielske_IPv4_Wiederholung|FU_IT_2LJ_Zielske_IPv4_Wiederholung]] (S. [1, 2, 6, 7, 14]), [[02_Faecher/ITT_IT_Technik/Quellen/Otma_Netzwerkt|Otma_Netzwerkt]] (S. [7, 8])
- **Handlungssituation:** IP-Adressierung weiterer Überwachungskameras in Abstimmung mit dem Netzwerkadministrator.
- **Gefordert:** Für 192.168.16.52/25 Subnetzmaske, Anzahl nutzbarer IP-Adressen, Netzadresse und Broadcast-Adresse errechnen.

### Erwartungshorizont / Bewertungsmaßstab
- Subnetzmaske: 255.255.255.128 (1 P.).
- Anzahl nutzbarer IP-Adressen: 2^7 - 2 = 126 (1 P.).
- Netzadresse: 192.168.16.0 (1 P.).
- Broadcast-Adresse: 192.168.16.127 (1 P.).

### Typische Prüfungsfallen
- Anzahl nutzbarer Adressen mit 128 statt 126 angeben (Netz- und Broadcast-Adresse nicht abgezogen).
- Subnetzmaske /25 mit .192 oder .254 verwechseln.

## Aufgabe 2b (8 Punkte) · Operator: Angeben

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 4](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=4>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Netzwerktechnik und Netzplan|Netzwerktechnik und Netzplan]], [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/IPv4-Adressierung und Subnetting|IPv4-Adressierung und Subnetting]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell|FU_IT_2LJ_Ott_OSI_Modell]] (S. [36, 37]), [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Zielske_IPv4_Wiederholung|FU_IT_2LJ_Zielske_IPv4_Wiederholung]] (S. [5])
- **Handlungssituation:** Fehleranalyse beim Aufruf einer Webseite im Logistikzentrum.
- **Gefordert:** Tabelle für 4 mögliche Fehler (Patchkabel defekt, Netzwerkadresse nicht in richtiger Range, Netzwerkdose nicht gepatcht, Namensauflösung funktioniert nicht) jeweils mit möglicher Überprüfung und Fehlerbehebung ausfüllen.

### Erwartungshorizont / Bewertungsmaßstab
- Patchkabel am Laptop defekt: Überprüfung z. B. Link-LED am Port prüfen / Kabeltester / anderes Kabel testen (1 P.); Behebung: Patchkabel austauschen (1 P.).
- Netzwerkadresse passt nicht / falsche Range: Überprüfung mit ipconfig /all bzw. ip a (1 P.); Behebung: korrekte IP/Subnetzmaske manuell vergeben oder über DHCP neu beziehen (ipconfig /renew) (1 P.).
- Netzwerkdose ist nicht gepatcht: Überprüfung am Patchfeld/Switch (Link-LED, Port-Belegung, Leitungstester) (1 P.); Behebung: Dose am Patchfeld mit Switch verbinden/patchen (1 P.).
- Namensauflösung funktioniert nicht: Überprüfung mit nslookup / ping auf Domainname vs. IP-Adresse / ipconfig /all (DNS-Server prüfen) (1 P.); Behebung: korrekten DNS-Server eintragen / DNS-Dienst prüfen (1 P.).

### Typische Prüfungsfallen
- Überprüfung und Fehlerbehebung vermischen oder keinen konkreten Diagnosebefehl (ipconfig, nslookup, ping, Link-LED) nennen.

## Aufgabe 2c (4 Punkte) · Operator: Beschreiben

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 4](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=4>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/IPv6-Adressierung und Subnetting|IPv6-Adressierung und Subnetting]], [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/IPv4-Adressierung und Subnetting|IPv4-Adressierung und Subnetting]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell|FU_IT_2LJ_Ott_OSI_Modell]] (S. [38, 39]), [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Zielske_IPv4_Wiederholung|FU_IT_2LJ_Zielske_IPv4_Wiederholung]] (S. [1])
- **Handlungssituation:** Kundenumgebung nutzt sowohl IPv4- als auch IPv6-Adressierung.
- **Gefordert:** Zwei Unterschiede zwischen den Protokollen IPv4 und IPv6 beschreiben.

### Erwartungshorizont / Bewertungsmaßstab
- Unterschied 1 (2 P.): Adresslänge & Schreibweise – IPv4 hat 32 Bit (4 Oktette dezimal mit Punkt getrennt, ca. 4,3 Mrd. Adressen), IPv6 hat 128 Bit (8 Blöcke hexadezimal mit Doppelpunkt getrennt, deutlich größerer Adressraum).
- Unterschied 2 (2 P.): z. B. Broadcast vs. Multicast/Anycast (IPv6 kennt keinen Broadcast), Autokonfiguration (SLAAC bei IPv6 vs. DHCP/statisch bei IPv4), NAT-Notwendigkeit (bei IPv6 i. d. R. nicht nötig) oder vereinfachter Header fester Länge (40 Byte bei IPv6).

### Typische Prüfungsfallen
- Nur Schlagworte ('32 Bit vs. 128 Bit') nennen, ohne den Unterschied gemäß Operator 'Beschreiben' auszuführen.

## Aufgabe 2d (3 Punkte) · Operator: Erläutern

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 4](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=4>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/IPv6-Adressierung und Subnetting|IPv6-Adressierung und Subnetting]], [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Netzwerktechnik und Netzplan|Netzwerktechnik und Netzplan]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell|FU_IT_2LJ_Ott_OSI_Modell]] (S. [38, 39, 40])
- **Handlungssituation:** Mischbetrieb von IPv4- und IPv6-Netzen beim Kunden Pulling AG.
- **Gefordert:** Eine Möglichkeit erläutern, IPv4 und IPv6 kombiniert zu betreiben (z. B. Dual-Stack, Tunneling oder Translation/NAT64).

### Erwartungshorizont / Bewertungsmaßstab
- Benennung einer Übergangs-/Koexistenztechnik, z. B. Dual-Stack (alternativ Tunneling wie 6in4/Teredo oder Translation wie NAT64/DNS64) (1 P.).
- Funktionsweise erläutert: Bei Dual-Stack implementieren Geräte/Router parallel beide Protokollstacks (IPv4- und IPv6-Adresse gleichzeitig) und wählen je nach Zieladresse/Verfügbarkeit das passende Protokoll (2 P.).

### Typische Prüfungsfallen
- Nur den Begriff 'Dual-Stack' nennen, ohne zu erläutern, wie der Parallelbetrieb technisch funktioniert.

## Aufgabe 2e (6 Punkte) · Operator: Korrigieren / Eintragen

- **Aufgabentyp:** `berechnung`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 5](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=5>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Projektplanung und Netzplanmethode|Projektplanung und Netzplanmethode]]
- **Skript-Belege im Vault:** [[02_Faecher/BGWP_Betriebswirtschaft/Quellen/Bgwp_schredl|Bgwp_schredl]] (S. [37, 39, 40, 42, 45])
- **Handlungssituation:** Prüfung eines vom anderen Auszubildenden erstellten Netzplans zur Netzwerkeinrichtung (Prozessschritte A bis G).
- **Gefordert:** Drei fehlerhafte Zahlen im Vorgangsknoten-Netzplan (nach Beispiel B: FAZ=7) finden, korrigieren und mit Prozessschritt, Fehler bei (Feld) und Korrekturwert in Tabelle eintragen.

### Erwartungshorizont / Bewertungsmaßstab
- Prozessschritt D | Fehler bei: GP (Gesamtpuffer) | Korrektur: 5 (statt 6, da SAZ - FAZ = 14 - 9 = 5) (2 P.).
- Prozessschritt F | Fehler bei: SAZ | Korrektur: 17 (statt 15, da SEZ - Dauer = 20 - 3 = 17) (2 P.).
- Prozessschritt F | Fehler bei: SEZ | Korrektur: 20 (statt 18, da Nachfolger G SAZ = 20 hat) (2 P.).

### Typische Prüfungsfallen
- Rückwärtsrechnung bei Verzweigung D -> (E, F) falsch: SEZ(D) = min(SAZ(E), SAZ(F)) = min(15, 17) = 15, daher ist SAZ(D)=14 und SEZ(D)=15 bereits korrekt und nur GP(D)=5 falsch.
- GP oder FP bei F fälschlich als falsch markieren (mit SAZ=17, SEZ=20 bleiben GP=17-10=7 und FP=20-13=7 korrekt).

## Aufgabe 3a (2 Punkte) · Operator: Beschreiben

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 6](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=6>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Datenschutz und Rollen|Datenschutz und Rollen]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/01_Algorithmus_Programm_Software_EVA|01_Algorithmus_Programm_Software_EVA]] (S. [99, 100])
- **Handlungssituation:** Kameras mit Aufnahmen auf dem Parkplatz (Wartebereich für An- und Ablieferungen auf dem Betriebsgelände) zur Steuerung des Lieferverkehrs.
- **Gefordert:** Eine mit der Videoüberwachung/-aufzeichnung verbundene rechtliche Verpflichtung (DSGVO/Datenschutz) beschreiben.

### Erwartungshorizont / Bewertungsmaßstab
- Benennung einer konkreten rechtlichen Pflicht nach DSGVO/BDSG und kurze Beschreibung (2 P.), z. B.: Informations-/Hinweispflicht (gut sichtbare Beschilderung vor Betreten des überwachten Bereichs mit Angaben zu Verantwortlichem, Zweck und Speicherdauer), alternativ Speicherbegrenzung/Löschfrist (zeitnahe Löschung, sobald Zweck entfällt), Zweckbindung (keine zweckentfremdete Mitarbeiterüberwachung) oder Mitbestimmung des Betriebsrats.

### Typische Prüfungsfallen
- Nur 'Datenschutz beachten' schreiben, ohne eine konkrete Verpflichtung (z. B. Beschilderung/Informationspflicht, Löschfrist) zu beschreiben.

## Aufgabe 3ba (3 Punkte) · Operator: Erläutern

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 6](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=6>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Prozessmanagement und Geschäftsprozesse|Prozessmanagement und Geschäftsprozesse]]
- **Skript-Belege im Vault:** [[02_Faecher/BGWP_Betriebswirtschaft/Quellen/BGWP_2LJ_Mitschrift|BGWP_2LJ_Mitschrift]] (S. [3, 4, 5])
- **Handlungssituation:** Video-Erfassung der LKWs im Wartebereich vor dem Haupttor des Logistikzentrums.
- **Gefordert:** Eine Möglichkeit erläutern, wie bevorstehende An- und Ablieferungen durch Video-Erfassung der LKWs unterstützt werden können.

### Erwartungshorizont / Bewertungsmaßstab
- Konkrete Anwendungsidee benennen, z. B. automatische Kennzeichenerkennung (ANPR) oder Überblick über Wartebereich/Laderampen (1 P.).
- Prozessunterstützung erläutern: Abgleich mit Lieferavis/Terminplan, automatische Toröffnung, gezielte Zuweisung freier Laderampen oder frühzeitige Information ans Lagerpersonal zur Vorbereitung (2 P.).

### Typische Prüfungsfallen
- Nur Sicherheits-/Diebstahlüberwachung nennen statt Unterstützung des An- und Ablieferungsprozesses.

## Aufgabe 3bb (2 Punkte) · Operator: Nennen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 6](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=6>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Wirtschaftlichkeit und Rechnungswesen|Wirtschaftlichkeit und Rechnungswesen]], [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Prozessmanagement und Geschäftsprozesse|Prozessmanagement und Geschäftsprozesse]]
- **Skript-Belege im Vault:** [[02_Faecher/BGWP_Betriebswirtschaft/Quellen/BGWP|BGWP]] (S. [16, 17]), [[02_Faecher/BGWP_Betriebswirtschaft/Quellen/BGWP_2LJ_Mitschrift|BGWP_2LJ_Mitschrift]] (S. [3, 5])
- **Handlungssituation:** Verbesserter Ablauf der An- und Ablieferungen bei der Pulling AG.
- **Gefordert:** Zwei wirtschaftliche Vorteile nennen, die sich durch den verbesserten Ablauf der An- und Ablieferungen für die Pulling AG ergeben.

### Erwartungshorizont / Bewertungsmaßstab
- Wirtschaftlicher Vorteil 1, z. B. geringere Stand-/Wartezeiten und Vermeidung von Verzögerungs-/Standgeldern (1 P.).
- Wirtschaftlicher Vorteil 2, z. B. höhere Auslastung von Personal und Laderampen / Kosteneinsparung bzw. schnellerer Warenumschlag / höhere Liefertermintreue (1 P.).

### Typische Prüfungsfallen
- Rein technische Vorteile wiederholen statt wirtschaftlicher Vorteile (Kosten, Zeit, Auslastung, Umsatz/Vertragsstrafen).

## Aufgabe 3ca (2 Punkte) · Operator: Beschreiben

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 6](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=6>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Kaufvertrag und Geschäftsfähigkeit|Kaufvertrag und Geschäftsfähigkeit]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/Stol_Skript|Stol_Skript]] (S. [7, 9, 10])
- **Handlungssituation:** Kunden der Pulling AG aus der Pharmaindustrie benötigen pünktliche Lieferung zur Weiterverarbeitung.
- **Gefordert:** Ein Recht beschreiben, das Kunden der Pulling AG bei einer verspäteten Lieferung (Lieferverzug) in Anspruch nehmen könnten.

### Erwartungshorizont / Bewertungsmaßstab
- Benennung eines Rechts bei Lieferverzug (nach Mahnung/Fristsetzung bzw. Fixgeschäft) und kurze Beschreibung (2 P.): z. B. Anspruch auf Lieferung/Erfüllung plus Ersatz des Verzugsschadens, oder nach angemessener Nachfristsetzung Rücktritt vom Vertrag und/oder Schadensersatz statt der Leistung.

### Typische Prüfungsfallen
- Rechte bei Mängeln/Gewährleistung (Nacherfüllung/Minderung) mit Rechten bei Lieferverzug verwechseln.

## Aufgabe 3cb (2 Punkte) · Operator: Beschreiben

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 6](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=6>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Wirtschaftlichkeit und Rechnungswesen|Wirtschaftlichkeit und Rechnungswesen]], [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Unternehmensziele|Unternehmensziele]]
- **Skript-Belege im Vault:** [[02_Faecher/BGWP_Betriebswirtschaft/Quellen/BGWP|BGWP]] (S. [16])
- **Handlungssituation:** Folgen von Lieferverzug und damit verbundenem Imageverlust für die Pulling AG.
- **Gefordert:** Eine negative Konsequenz beschreiben, die sich aus dem Imageverlust durch Lieferverzug für die Pulling AG ergeben könnte.

### Erwartungshorizont / Bewertungsmaßstab
- Nachvollziehbare negative Konsequenz beschrieben (2 P.), z. B. Abwanderung von Stammkunden zu Wettbewerbern und Ausbleiben von Folgeaufträgen, was langfristig zu Umsatz- und Gewinnrückgang bzw. Verlust von Marktanteilen führt.

### Typische Prüfungsfallen
- Rechtliche Folgen aus 3ca wiederholen statt geschäftlicher Folgen des Imageverlusts.

## Aufgabe 3da (2 Punkte) · Operator: Beschreiben

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 7](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=7>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/IPv4-Adressierung und Subnetting|IPv4-Adressierung und Subnetting]], [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Netzwerktechnik und Netzplan|Netzwerktechnik und Netzplan]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Zielske_IPv4_Wiederholung|FU_IT_2LJ_Zielske_IPv4_Wiederholung]] (S. [4, 5]), [[02_Faecher/ITT_IT_Technik/Quellen/Otma_Netzwerkt|Otma_Netzwerkt]] (S. [7, 9])
- **Handlungssituation:** Austausch von drei Kameras mit statischen IP-Adressen: 192.168.178.100/24, 192.168.178.104/24, 192.168.178.107/24.
- **Gefordert:** Beschreiben, wie sich die genannten IP-Adressen (192.168.178.x/24) in Bezug auf deren öffentliche Erreichbarkeit im Internet verhalten.

### Erwartungshorizont / Bewertungsmaßstab
- Es handelt sich um private IPv4-Adressen (Bereich 192.168.0.0/16 nach RFC 1918), die im öffentlichen Internet nicht geroutet werden (1 P.).
- Sie sind daher nicht direkt aus dem Internet erreichbar (Zugriff von außen nur über NAT/Port-Forwarding oder VPN möglich) (1 P.).

### Typische Prüfungsfallen
- Behaupten, statische IPs seien automatisch öffentlich erreichbar.

## Aufgabe 3db (3 Punkte) · Operator: Nennen und Beschreiben

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 7](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=7>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Netzwerktechnik und Netzplan|Netzwerktechnik und Netzplan]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell|FU_IT_2LJ_Ott_OSI_Modell]] (S. [34, 37]), [[02_Faecher/ITT_IT_Technik/Quellen/IT_Tech_2LJ_Liebscher_Mitschrift|IT_Tech_2LJ_Liebscher_Mitschrift]] (S. [18])
- **Handlungssituation:** Ping-Ausgabe zu den drei Kameras (.100: avg 6ms, .104: avg 22ms, .107: Min 39ms, Max 863ms, Mittelwert 466ms).
- **Gefordert:** Einen kritischen Wert aus dem Ping-Screenshot nennen und ein mögliches Problem beschreiben, das aufgrund dieses kritischen Werts auftreten könnte.

### Erwartungshorizont / Bewertungsmaßstab
- Kritischer Wert genannt: Sehr hohe Antwortzeit/Latenz und starker Jitter bei Kamera 3 (192.168.178.107) mit Maximum 863 ms bzw. Mittelwert 466 ms (Schwankung 39 ms bis 863 ms) (1 P.).
- Mögliches Problem beschrieben: Verzögerungen, Ruckeln, Bildaussetzer oder Verbindungsabbrüche beim Video-Live-Stream bzw. Paketverlust/Timeouts bei Echtzeitübertragung (2 P.).

### Typische Prüfungsfallen
- Paketverlust angeben (im Screenshot steht bei allen drei Kameras '0% Verlust').
- Keinen konkreten Zahlenwert bzw. keine betroffene IP aus dem Screenshot nennen.

## Aufgabe 3ea (3 Punkte) · Operator: Benennen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 8](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=8>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Deutsch_Englisch_Kommunikation/Reading Comprehension and Case Studies|Reading Comprehension and Case Studies]], [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Prozessmanagement und Geschäftsprozesse|Prozessmanagement und Geschäftsprozesse]]
- **Skript-Belege im Vault:** [[02_Faecher/Englisch/Quellen/Englisch|Englisch]] (S. [46, 48]), [[02_Faecher/Englisch/Quellen/Englisch_2LJ_Conditionals|Englisch_2LJ_Conditionals]] (S. [7, 9])
- **Handlungssituation:** Umorganisation und Digitalisierung von Arbeitsplätzen mittels Change Management; englischer Wikipedia-Auszug.
- **Gefordert:** Drei Beispiele aus dem englischen Text benennen, in denen für Unternehmen ein Änderungsmanagement nützlich sein könnte.

### Erwartungshorizont / Bewertungsmaßstab
- Drei der vier im Text genannten Beispiele (je 1 P., insg. 3 P.): (1) Umstrukturierung (restructure), (2) Neuausrichtung oder Neudefinition von Ressourcen (redirecting or redefining resources), (3) Aktualisierung oder Verfeinerung von Geschäftsprozessen und Systemen (updating or refining business process and systems), (4) Einführung oder Aktualisierung digitaler Technologie (introducing or updating digital technology).

### Typische Prüfungsfallen
- Frei erfundene Beispiele nennen, die nicht im Text stehen.

## Aufgabe 3eb (2 Punkte) · Operator: Beschreiben

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 8](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=8>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/Softwarelebenszyklus und Vorgehensmodelle|Softwarelebenszyklus und Vorgehensmodelle]], [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Prozessmanagement und Geschäftsprozesse|Prozessmanagement und Geschäftsprozesse]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/01_Algorithmus_Programm_Software_EVA|01_Algorithmus_Programm_Software_EVA]] (S. [26, 72, 76])
- **Handlungssituation:** Umstieg der Pulling AG auf ein leistungsfähigeres Warenerfassungssystem (Sofortumstellung vs. befristeter Parallelbetrieb).
- **Gefordert:** Einen generellen Nachteil der Sofortumstellung (Big Bang) gegenüber dem Parallelbetrieb beschreiben.

### Erwartungshorizont / Bewertungsmaßstab
- Bei Fehlern, Störungen oder Akzeptanzproblemen im neuen System steht kein laufendes Altsystem als Rückfallebene (Fallback) zur Verfügung, sodass es zu Betriebsausfällen, Lieferverzögerungen oder Datenverlust kommen kann (2 P.).

### Typische Prüfungsfallen
- Nachteile des Parallelbetriebs (doppelte Datenerfassung/hoher Aufwand) statt der Sofortumstellung beschreiben.

## Aufgabe 3ec (4 Punkte) · Operator: Nennen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 8](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=8>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/Barrierefreies Arbeiten und digitale Barrierefreiheit|Barrierefreies Arbeiten und digitale Barrierefreiheit]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/01_Algorithmus_Programm_Software_EVA|01_Algorithmus_Programm_Software_EVA]] (S. [94, 95, 97])
- **Handlungssituation:** Foto eines einfachen Bildschirmarbeitsplatzes (Laptop direkt auf kleinem Tisch, einfacher Stuhl ohne Armlehnen/Höhenverstellung, Kabel auf dem Boden).
- **Gefordert:** Vier Maßnahmen nennen, um den abgebildeten Bildschirmarbeitsplatz ergonomischer zu gestalten.

### Erwartungshorizont / Bewertungsmaßstab
- Vier konkrete Maßnahmen (je 1 P., insg. 4 P.), z. B.: (1) Ergonomischer, höhenverstellbarer Bürostuhl mit Rücken- und Armlehnen, (2) größerer/höhenverstellbarer Schreibtisch, (3) externer großer Monitor auf Augenhöhe sowie externe Tastatur und Maus (statt direkt am Laptop zu arbeiten), (4) ordentliche Kabelführung (Stolpergefahr beseitigen) / ausreichende Beleuchtung & Blendfreiheit.

### Typische Prüfungsfallen
- Weniger als vier Maßnahmen nennen oder rein softwareseitige Maßnahmen ohne Bezug zum Foto angeben.

## Aufgabe 4a (2 Punkte) · Operator: Nennen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 9](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=9>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/Objektorientierung|Objektorientierung]], [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/Programmiersprachen und Übersetzer|Programmiersprachen und Übersetzer]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/Stol_02_Unternehmenswiki_7_Block|Stol_02_Unternehmenswiki_7_Block]] (S. [34, 35, 36]), [[02_Faecher/AE_Anwendungsentwicklung/Quellen/AE_2LJ_Jac_Mitschrift|AE_2LJ_Jac_Mitschrift]] (S. [1])
- **Handlungssituation:** Entwicklung einer Versandsoftware zur Paketkostenberechnung bei der Novo-Sys-Tech OHG.
- **Gefordert:** Zwei Vorteile objektorientierter Programmiersprachen gegenüber prozeduraler Programmiersprachen nennen.

### Erwartungshorizont / Bewertungsmaßstab
- Zwei Vorteile genannt (je 1 P., insg. 2 P.), z. B.: (1) Höhere Wiederverwendbarkeit von Code (durch Klassen, Vererbung), (2) Bessere Wartbarkeit/Erweiterbarkeit und Kapselung von Daten und Methoden (Modularität, geringere Fehleranfälligkeit bei großen Projekten).

### Typische Prüfungsfallen
- Nur allgemeine Programmierbegriffe nennen, ohne den Vorteil gegenüber prozeduraler Programmierung zu benennen.

## Aufgabe 4ba (5 Punkte) · Operator: Ergänzen

- **Aufgabentyp:** `diagramm`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 9](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=9>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/UML-Diagramme|UML-Diagramme]], [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/Objektorientierung|Objektorientierung]], [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/Variablen und Datentypen|Variablen und Datentypen]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/AE_2LJ_Jac_Mitschrift|AE_2LJ_Jac_Mitschrift]] (S. [3, 5]), [[02_Faecher/AE_Anwendungsentwicklung/Quellen/Stol_02_Unternehmenswiki_7_Block|Stol_02_Unternehmenswiki_7_Block]] (S. [35, 38])
- **Handlungssituation:** Entwurf der Klasse ShippingCalculator für die Versandsoftware.
- **Gefordert:** UML-Klassendiagramm ergänzen mit Klassenname 'ShippingCalculator', vier privaten Attributen (maxWeight, expressSurcharge, upTo10kg, above10kg, jeweils Datentyp double) bei vorhandener Methode '+ calculateShippingCost(packages: List<Package>): double'.

### Erwartungshorizont / Bewertungsmaßstab
- Klassenname im obersten Fach: ShippingCalculator (1 P.).
- Vier Attribute im mittleren Fach mit korrekter Sichtbarkeit '-' (private) und Datentyp ': double' (je 1 P., insg. 4 P.): - maxWeight: double, - expressSurcharge: double, - upTo10kg: double, - above10kg: double.

### Typische Prüfungsfallen
- Sichtbarkeitssymbol '-' (private) weglassen oder '+' schreiben.
- Datentyp ': double' weglassen oder Namen falsch schreiben.

## Aufgabe 4bb (10 Punkte) · Operator: Berechnen

- **Aufgabentyp:** `code_trace`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 10](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=10>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/Algorithmus|Algorithmus]], [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/Operatoren und Bedingungen|Operatoren und Bedingungen]], [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/Schleifen|Schleifen]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/01_Algorithmus_Programm_Software_EVA|01_Algorithmus_Programm_Software_EVA]] (S. [19, 22, 23])
- **Handlungssituation:** Schreibtischtest / Auswertung der Pseudocode-Funktion calculateShippingCost(packages).
- **Gefordert:** Einzelpreise der 3 Pakete und Gesamtpreis für maxWeight=31.5, expressSurcharge=12.95, upTo10kg=6.98, above10kg=13.98, packages=[{3.2, TRUE}, {8.0, FALSE}, {12.0, TRUE}] und Rabatt *0.875 ab 40 EUR berechnen.

### Erwartungshorizont / Bewertungsmaßstab
- Preis Paket 1 (weight=3.2 <= 10, isExpress=TRUE): 6,98 + 12,95 = 19,93 EUR (2 P.).
- Preis Paket 2 (weight=8.0 <= 10, isExpress=FALSE): 6,98 EUR (2 P.).
- Preis Paket 3 (weight=12.0 > 10, isExpress=TRUE): 13,98 + 12,95 = 26,93 EUR (2 P.).
- Zwischensumme totalCost = 19,93 + 6,98 + 26,93 = 53,84 EUR (>= 40, Rabattbedingung erfüllt) (2 P.).
- Gesamtpreis nach Rabatt: 53,84 * 0,875 = 47,11 EUR (2 P.).

### Typische Prüfungsfallen
- Rabattbedingung 'IF totalCost >= 40 THEN totalCost = totalCost * 0.875' übersehen.
- Express-Zuschlag bei Paket 2 (isExpress: FALSE) fälschlich addieren oder bei Paket 1/3 vergessen.

## Aufgabe 4c (8 Punkte) · Operator: Ergänzen

- **Aufgabentyp:** `diagramm`
- **Klausur-Referenz:** [AP1_2026_Fruehjahr_Aufgaben.pdf S. 11](<06_Altklausuren/AP1/AP1_2026_Fruehjahr_Aufgaben.pdf#page=11>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/Datenbankmodellierung und ER-Modell|Datenbankmodellierung und ER-Modell]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/AE_2LJ_Kislik_Skript|AE_2LJ_Kislik_Skript]] (S. [58, 59, 60, 62]), [[02_Faecher/AE_Anwendungsentwicklung/Quellen/AE_2LJ_Kislik_Mitschrift|AE_2LJ_Kislik_Mitschrift]] (S. [7, 8])
- **Handlungssituation:** Speicherung von Versandinformationen (Artikel und LKW) in einer Datenbank.
- **Gefordert:** ER-Diagramm ergänzen (Artikel vorgegeben, zweite Entität LKW, m:n-Beziehung) für AID, Artikelname, Einzelgewicht, LID, LKW-Kennzeichen, LKW-Typ, Verladezeit, Menge pro Artikel; Primärschlüssel kennzeichnen.

### Erwartungshorizont / Bewertungsmaßstab
- Zweite Entität korrekt benannt (z. B. LKW / Fahrzeug) (1 P.).
- Beziehung (Raute, z. B. 'wird verladen auf' / 'Verladung') zwischen Artikel und LKW mit korrekten Kardinalitäten m:n bzw. 1..* / 0..* (2 P.).
- Attribute der Entität Artikel (AID unterstrichen als PK, Artikelname, Einzelgewicht) und der Entität LKW (LID unterstrichen als PK, LKW-Kennzeichen, LKW-Typ) korrekt zugeordnet und Primärschlüssel gekennzeichnet (3 P.).
- Beziehungsattribute (Verladezeit, Menge) korrekt an der m:n-Beziehung (oder Zwischentabelle) dargestellt (2 P.).

### Typische Prüfungsfallen
- Beziehungsattribute (Verladezeit, Menge) fälschlich direkt an Artikel oder LKW hängen statt an die m:n-Beziehung.
- Primärschlüssel (AID, LID) nicht unterstreichen/kennzeichnen.
- Falsche Kardinalität (z. B. 1:n statt m:n, obwohl Artikel auf mehreren LKW verladen werden und ein LKW mehrere Artikel lädt).

