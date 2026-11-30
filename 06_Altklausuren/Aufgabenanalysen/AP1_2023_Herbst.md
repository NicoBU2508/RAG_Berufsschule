---
typ: aufgabenanalyse
exam_id: "AP1_2023_Herbst"
pruefung: "AP1"
jahr: 2023
termin: "Herbst"
punkte: 100
status: visuell_geprueft
---
# Altklausur-Analyse: AP1 Herbst 2023 – Einrichten eines IT-gestützten Arbeitsplatzes

- **Klausur-PDF:** [AP1_2023_Herbst_Aufgaben.pdf](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf>)
- **Offizielle Lösung:** [AP1_2023_Herbst_Loesung.pdf](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf>)
- **Erfasste Teilaufgaben:** 31 (100 Punkte)

## Aufgabe 1a (6 Punkte) · Operator: Ergänzen

- **Aufgabentyp:** `diagramm`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 2](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=2>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 2](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=2>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/UML-Diagramme|UML-Diagramme]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/AE_2LJ_Jac_Mitschrift|AE_2LJ_Jac_Mitschrift]] (S. [1, 2, 3, 5, 6])
- **Handlungssituation:** Die OptiSoft-XXL GmbH (Systemhaus für Handwerksbetriebe) plant einen 24/7-Service und führt zunächst eine Ist-Analyse des Störungsmeldungsprozesses durch.
- **Gefordert:** UML-Anwendungsfalldiagramm (Use Case Diagram) um 2 fehlende Akteure und 4 fehlende Anwendungsfälle anhand der Prozessbeschreibung (Kunde sendet Störungsmeldung, IT-Abteilung erfasst und plant freitags inkl. Priorisierung, Serviceteam bearbeitet Arbeitsauftrag inkl. Rückmeldung) ergänzen.

### Erwartungshorizont / Bewertungsmaßstab
- Akteur links: Kunde (1 P.)
- Akteur rechts oben: IT-Abteilung (1 P.)
- Anwendungsfall links: Störungsmeldung senden (1 P.)
- Anwendungsfall rechts oben: Arbeitsplanung (1 P.)
- Anwendungsfall links oben (<<include>> von Arbeitsplanung): Priorisierung (1 P.)
- Anwendungsfall links unten (<<include>> von Arbeitsauftrag bearbeiten): Rückmeldung (1 P.)

### Typische Prüfungsfallen
- Pfeilrichtung bei <<include>> verwechseln: Der Basis-Anwendungsfall (Arbeitsplanung bzw. Arbeitsauftrag bearbeiten) zeigt auf den inkludierten Anwendungsfall (Priorisierung bzw. Rückmeldung).
- Akteure IT-Abteilung und Serviceteam vertauschen.

## Aufgabe 1ba (4 Punkte) · Operator: Beschreiben

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 2](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=2>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 2](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=2>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/IT-Servicearten und Service-Management|IT-Servicearten und Service-Management]], [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Prozessmanagement und Geschäftsprozesse|Prozessmanagement und Geschäftsprozesse]]
- **Skript-Belege im Vault:** [[02_Faecher/BGWP_Betriebswirtschaft/Quellen/BGWP_2LJ_Mitschrift|BGWP_2LJ_Mitschrift]] (S. [3, 5, 31, 32])
- **Handlungssituation:** Ist-Analyse des Störungsmeldungsprozesses bei OptiSoft-XXL GmbH: Störungsmeldungen per E-Mail, Verwaltung in Tabellenkalkulation, Arbeitsplanung nur freitags, Serviceteam Mo–Fr 8:00–17:00 Uhr.
- **Gefordert:** Zwei Kritikpunkte am bestehenden Ablauf (E-Mail, Tabellenkalkulation, wöchentliche Freitagsplanung, Arbeitszeit Mo–Fr 8:00–17:00 Uhr) beschreiben.

### Erwartungshorizont / Bewertungsmaßstab
- Je beschriebener Kritikpunkt 2 P. (max. 4 P.), z. B. langsamer Reaktionszeitraum bei dringenden Störungen durch wöchentliche Planung am Freitag / eingeschränkte Servicezeiten
- Kontaktaufnahme nur per E-Mail möglich (keine telefonische Erreichbarkeit bei Notfällen)
- Daten in Tabellenkalkulation sind nicht transparent, nicht mehrbenutzerfähig und nicht revisionssicher

### Typische Prüfungsfallen
- Kritikpunkte nur als Schlagwort nennen statt sie wie gefordert zu beschreiben (Operator: Beschreiben).

## Aufgabe 1bb (2 Punkte) · Operator: Nennen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 3](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=3>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 2](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=2>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/IT-Servicearten und Service-Management|IT-Servicearten und Service-Management]]
- **Skript-Belege im Vault:** [[02_Faecher/BGWP_Betriebswirtschaft/Quellen/BGWP_2LJ_Mitschrift|BGWP_2LJ_Mitschrift]] (S. [31, 32, 33])
- **Handlungssituation:** Verbesserung der Servicequalität im Störungsmanagement der OptiSoft-XXL GmbH.
- **Gefordert:** Zwei geeignete Maßnahmen nennen, um die Servicequalität des Störungsprozesses zu verbessern.

### Erwartungshorizont / Bewertungsmaßstab
- Je geeignete Maßnahme 1 P. (max. 2 P.): z. B. Einführung eines Ticketsystems, Einführung eines CRM-Systems, schnellere Bearbeitung dringender Notfälle, Premiumservice mit schneller Reaktionszeit oder Schichtsystem für 24/7-Betreuung

### Typische Prüfungsfallen
- Maßnahmen nennen, die keinen Bezug zu den zuvor genannten Prozessschwachstellen haben.

## Aufgabe 1c (3 Punkte) · Operator: Nennen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 3](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=3>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 2](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=2>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/IT-Servicearten und Service-Management|IT-Servicearten und Service-Management]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/01_Algorithmus_Programm_Software_EVA|01_Algorithmus_Programm_Software_EVA]] (S. [99, 100])
- **Handlungssituation:** Überprüfung, ob die vorgeschlagenen Servicemaßnahmen den Kundenbedürfnissen entsprechen.
- **Gefordert:** Drei Methoden für eine Bedarfsanalyse nennen, um Kundenbedürfnisse zu identifizieren.

### Erwartungshorizont / Bewertungsmaßstab
- Je genannte Methode 1 P. (max. 3 P.): z. B. Interviews durchführen, schriftliche Befragungen (online oder postalisch), Fokusgruppe interviewen, Beschwerden auswerten, Medien analysieren

### Typische Prüfungsfallen
- Weniger als drei Methoden nennen oder zwei Varianten derselben Methode (z. B. Online-Umfrage und Fragebogen) doppelt zählen.

## Aufgabe 1da (1 Punkte) · Operator: Benennen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 3](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=3>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 2](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=2>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Deutsch_Englisch_Kommunikation/Reading Comprehension and Case Studies|Reading Comprehension and Case Studies]]
- **Skript-Belege im Vault:** [[02_Faecher/Englisch/Quellen/Englisch|Englisch]] (S. [46, 48])
- **Handlungssituation:** Auswertung eines englischsprachigen Fachtextes zur Preisgestaltung von Services (Service Pricing).
- **Gefordert:** Auf Deutsch anhand des englischen Textes („If you price your services too high, you may be rejected by customers and fail to find sales...“) eine Gefahr benennen, die bei zu hohen Service-Preisen besteht.

### Erwartungshorizont / Bewertungsmaßstab
- Kunden gehen verloren / Service wird von Kunden abgelehnt bzw. kein Umsatz/Absatz erzielt (1 P.)

### Typische Prüfungsfallen
- Antwort auf Englisch statt wie gefordert auf Deutsch formulieren.

## Aufgabe 1db (1 Punkte) · Operator: Benennen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 3](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=3>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 2](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=2>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Deutsch_Englisch_Kommunikation/Reading Comprehension and Case Studies|Reading Comprehension and Case Studies]], [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Wirtschaftlichkeit und Rechnungswesen|Wirtschaftlichkeit und Rechnungswesen]]
- **Skript-Belege im Vault:** [[02_Faecher/Englisch/Quellen/Englisch|Englisch]] (S. [46, 48])
- **Handlungssituation:** Auswertung eines englischsprachigen Fachtextes zur Preisgestaltung von Services.
- **Gefordert:** Auf Deutsch anhand des englischen Textes („if you set your prices too low, you will not cover your costs“) eine Gefahr benennen, die bei zu niedrigen Service-Preisen besteht.

### Erwartungshorizont / Bewertungsmaßstab
- Das Unternehmen arbeitet nicht kostendeckend / Kosten werden nicht gedeckt (1 P.)

### Typische Prüfungsfallen
- Auf Englisch antworten statt auf Deutsch.

## Aufgabe 1dc (4 Punkte) · Operator: Nennen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 3](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=3>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 2](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=2>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Deutsch_Englisch_Kommunikation/Reading Comprehension and Case Studies|Reading Comprehension and Case Studies]]
- **Skript-Belege im Vault:** [[02_Faecher/Englisch/Quellen/Englisch_2LJ_Conditionals|Englisch_2LJ_Conditionals]] (S. [7, 9, 10])
- **Handlungssituation:** Auswertung der vier Stichpunkte des englischen Artikels zu Service Pricing.
- **Gefordert:** Die vier im englischen Text genannten Aspekte zur Service-Preis-Bestimmung („Calculate your costs“, „Know your customers“, „Look at the market“, „Choose a pricing model“) auf Deutsch nennen.

### Erwartungshorizont / Bewertungsmaßstab
- Kosten berechnen/kalkulieren (1 P.)
- Kunden kennen (1 P.)
- Den Markt beobachten/betrachten (1 P.)
- Ein Preismodell wählen (1 P.)

### Typische Prüfungsfallen
- Englische Begriffe unübersetzt abschreiben statt auf Deutsch zu antworten.

## Aufgabe 1e (4 Punkte) · Operator: Beurteilen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 4](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=4>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 3](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=3>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Deutsch_Englisch_Kommunikation/Kommunikation Modelle|Kommunikation Modelle]]
- **Skript-Belege im Vault:** [[02_Faecher/Deutsch/Quellen/Deutsch|Deutsch]] (S. [41, 42, 43, 44])
- **Handlungssituation:** Kundenreaktion nach einer Preiserhöhung am Telefon: „Die Service-Preise sind ihr Geld nicht wert!“
- **Gefordert:** Kundenaussage „Die Service-Preise sind ihr Geld nicht wert!“ nach dem 4-Ohren-Modell (1. Sachaspekt, 2. Selbstaussage, 3. Beziehungsaspekt, 4. Appell) beurteilen.

### Erwartungshorizont / Bewertungsmaßstab
- 1. Sachaspekt: Die Service-Preise sind ihr Geld nicht wert / Leistung entspricht nicht dem Preis (1 P.)
- 2. Selbstaussage: Ich bin unzufrieden mit den neuen Service-Preisen (1 P.)
- 3. Beziehungsaspekt: So geht man nicht mit seinen Kunden um / Ich fühle mich übervorteilt (1 P.)
- 4. Appell: Senken Sie die Preise oder bieten Sie eine bessere Leistung für den gleichen Preis (1 P.)

### Typische Prüfungsfallen
- Selbstaussage (Ich-Botschaft des Senders) und Appell (Handlungsaufforderung an den Empfänger) vermischen.

## Aufgabe 2a (4 Punkte) · Operator: Nennen und begründen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 4](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=4>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 3](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=3>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/Barrierefreies Arbeiten und digitale Barrierefreiheit|Barrierefreies Arbeiten und digitale Barrierefreiheit]], [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/BSI-Modellierung|BSI-Modellierung]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/IT_Sicherheit_Skript_Wittmann|IT_Sicherheit_Skript_Wittmann]] (S. [36, 38])
- **Handlungssituation:** Planung von Telearbeitsplätzen (Homeoffice) für den neuen 24/7-Service; PCs sind bereits eingeplant.
- **Gefordert:** Zwei weitere Anschaffungen oder Maßnahmen neben dem PC nennen und begründen, um am Telearbeitsplatz betriebliche Aufgaben erledigen zu können.

### Erwartungshorizont / Bewertungsmaßstab
- Je Anschaffung/Maßnahme mit Begründung 2 P. (max. 4 P.): z. B. Headset für Videokonferenzen/Telefonate, Webcam zur Bildübertragung, Telefon für betriebliche Gespräche, Drucker für Ausdrucke
- Ergonomischer Bürostuhl zur Vermeidung gesundheitlicher Schäden, blendfreie Lichtquelle für ermüdungsfreies Arbeiten oder gesicherter Internetanschluss für datenschutzkonforme Kommunikation

### Typische Prüfungsfallen
- Nur die Anschaffung nennen, aber die Begründung weglassen (halbe Punktzahl).

## Aufgabe 2b (4 Punkte) · Operator: Erläutern

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 4](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=4>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 3](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=3>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/Barrierefreies Arbeiten und digitale Barrierefreiheit|Barrierefreies Arbeiten und digitale Barrierefreiheit]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/01_Algorithmus_Programm_Software_EVA|01_Algorithmus_Programm_Software_EVA]] (S. [95])
- **Handlungssituation:** Vorschlag eines Kollegen, Tablets statt PCs für den Einsatz im Homeoffice anzuschaffen.
- **Gefordert:** Anhand von zwei Aspekten erläutern, warum die Anforderungen an einen Bildschirmarbeitsplatz durch ein Tablet nicht erfüllt werden.

### Erwartungshorizont / Bewertungsmaßstab
- Je erläuterter Aspekt 2 P. (max. 4 P.) aus Bereichen wie Ergonomie (kleiner Bildschirm, fehlende Trennung von Bildschirm und Tastatur, schlechte Körperhaltung)
- Anschlussmöglichkeiten (zu wenige Ports für Peripherie/Monitore), Softwarenutzung (eingeschränktes OS, benötigte Fachsoftware nicht verfügbar) oder Leistung (geringere Rechenleistung/RAM)

### Typische Prüfungsfallen
- Nur Stichworte wie „Ergonomie“ schreiben ohne zu erläutern, warum ein Tablet gegen Anforderungen der ArbStättV/Bildschirmarbeitsplatz verstößt.

## Aufgabe 2c (4 Punkte) · Operator: Beschreiben

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 5](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=5>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 3](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=3>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/Barrierefreies Arbeiten und digitale Barrierefreiheit|Barrierefreies Arbeiten und digitale Barrierefreiheit]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/01_Algorithmus_Programm_Software_EVA|01_Algorithmus_Programm_Software_EVA]] (S. [95])
- **Handlungssituation:** Kompromisslösung: Einsatz von Notebooks am Telearbeitsplatz.
- **Gefordert:** Zwei Möglichkeiten bzw. Ergänzungen beschreiben, um die Arbeit mit Notebooks am Arbeitsplatz ergonomischer zu gestalten.

### Erwartungshorizont / Bewertungsmaßstab
- Je beschriebener Maßnahme 2 P. (max. 4 P.): z. B. Einsatz einer externen ergonomischen Tastatur, Einsatz einer externen ergonomischen Maus
- Zusätzlicher externer Bildschirm (oder Notebook-Ständer zur Augenhöhe) bzw. Dockingstation zum einfachen Anschluss der Peripherie

### Typische Prüfungsfallen
- Allgemeine Büromöbel (z. B. Schreibtischlampe) nennen, die keinen spezifischen Bezug zur Notebook-Ergonomie haben.

## Aufgabe 2d (4 Punkte) · Operator: Eintragen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 5](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=5>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 3](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=3>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Prozessmanagement und Geschäftsprozesse|Prozessmanagement und Geschäftsprozesse]]
- **Handlungssituation:** Vorbereitung eines Gesprächs mit dem Betriebsrat zur Einführung von Homeoffice.
- **Gefordert:** In eine Tabelle jeweils zwei mögliche Vorteile und zwei mögliche Nachteile von Homeoffice für die Beschäftigten eintragen.

### Erwartungshorizont / Bewertungsmaßstab
- Zwei Vorteile für Beschäftigte (je 1 P.): z. B. keine Fahrtkosten, kein Zeitverlust durch Pendeln, flexiblere Arbeitszeitgestaltung, häusliche Umgebung, bessere Work-Life-Balance
- Zwei Nachteile für Beschäftigte (je 1 P.): z. B. Vermischung von Beruf und Privatleben, reduzierte soziale Kontakte, Vernachlässigung von Pausenzeiten, kein geregeltes Arbeitsende, Selbstdisziplin erforderlich, erschwerte berufliche Weiterentwicklung

### Typische Prüfungsfallen
- Vor- und Nachteile aus Sicht des Arbeitgebers statt aus Sicht der Beschäftigten nennen.

## Aufgabe 2e (5 Punkte) · Operator: Berechnen

- **Aufgabentyp:** `berechnung`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 5](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=5>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 3](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=3>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Wirtschaftlichkeit und Rechnungswesen|Wirtschaftlichkeit und Rechnungswesen]], [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/IT-Servicearten und Service-Management|IT-Servicearten und Service-Management]]
- **Skript-Belege im Vault:** [[02_Faecher/BGWP_Betriebswirtschaft/Quellen/BGWP|BGWP]] (S. [16, 17])
- **Handlungssituation:** Erweiterung der Hotline auf die Nachtschicht (20:00–06:00 Uhr = 10 h) mit Bereitschaftsdienst für First-, Second- und Third-Level-Support.
- **Gefordert:** Einheitlichen kostendeckenden Minutensatz (auf nächste Cent aufgerundet) berechnen: Bereitschaft 10 h (1st: 12 EUR/h, 2nd: 15 EUR/h, 3rd: 20 EUR/h) und Anrufzeit (1st: 0,50 EUR/min bei 150 min; 2nd: 1,00 EUR/min bei 100 min; 3rd: 1,50 EUR/min bei 50 min).

### Erwartungshorizont / Bewertungsmaßstab
- Gesamtkosten Bereitschaft (10 Stunden): (12,00 + 15,00 + 20,00) * 10 = 470,00 EUR (1 P.)
- Gesamtminuten pro Nachtschicht: 150 + 100 + 50 = 300 Minuten (1 P.)
- Kosten beanspruchte Anrufzeit: (0,50 * 150) + (1,00 * 100) + (1,50 * 50) = 75 + 100 + 75 = 250,00 EUR (1 P.)
- Gesamtkosten: 470,00 + 250,00 = 720,00 EUR (1 P.)
- Einheitlicher Minutensatz: 720,00 EUR / 300 Minuten = 2,40 EUR/Minute (1 P.)

### Typische Prüfungsfallen
- Zeitraum 20:00 bis 06:00 Uhr falsch als 8 oder 12 Stunden statt 10 Stunden ansetzen.
- Durchschnittliche Anrufzeit von der Bereitschaftszeit abziehen (laut Text sollen keine weiteren Zeiten berücksichtigt werden).

## Aufgabe 2f (4 Punkte) · Operator: Formulieren

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 6](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=6>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 3](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=3>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Deutsch_Englisch_Kommunikation/Geschäftsmail|Geschäftsmail]], [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/IT-Servicearten und Service-Management|IT-Servicearten und Service-Management]]
- **Skript-Belege im Vault:** [[02_Faecher/Deutsch/Quellen/Deutsch_2LJ_Skript|Deutsch_2LJ_Skript]] (S. [31, 37])
- **Handlungssituation:** Kundenkommunikation zur Einführung der kostenpflichtigen Nacht-Hotline.
- **Gefordert:** Zwei überzeugende Argumente in ganzen Sätzen als E-Mail-Text formulieren, um die Kostenpflichtigkeit der Hotline gegenüber den Kunden zu begründen.

### Erwartungshorizont / Bewertungsmaßstab
- Je überzeugendes Argument in ganzen Sätzen 2 P. (max. 4 P.): z. B. Zusatzangebot außerhalb der Geschäftszeiten, das nicht im Softwarepreis einkalkuliert ist
- Jederzeitige Erreichbarkeit qualifizierter Ansprechpartner sichert reibungslosen Geschäftsablauf beim Kunden
- Verursacherprinzip (nur wer den Nacht-Service nutzt, zahlt dafür) statt allgemeiner Preiserhöhung der Software

### Typische Prüfungsfallen
- Nur Stichpunkte statt der geforderten ganzen Sätze für eine E-Mail schreiben.

## Aufgabe 3a (2 Punkte) · Operator: Nennen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 6](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=6>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 4](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=4>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Datenschutz und Rollen|Datenschutz und Rollen]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/01_Algorithmus_Programm_Software_EVA|01_Algorithmus_Programm_Software_EVA]] (S. [99, 100])
- **Handlungssituation:** Nutzung eines firmeneigenen Laptops als heimbasierten Telearbeitsplatz unter Schutz von Kundendaten.
- **Gefordert:** Zwei in Deutschland für den Datenschutz relevante gesetzliche Grundlagen nennen.

### Erwartungshorizont / Bewertungsmaßstab
- Zwei gesetzliche Grundlagen (je 1 P., max. 2 P.): z. B. DSGVO (Datenschutz-Grundverordnung), BDSG (Bundesdatenschutzgesetz), Landesdatenschutzgesetz, StGB (z. B. Ausspähen/Abfangen von Daten) oder GG (Art. 10 Fernmeldegeheimnis)

### Typische Prüfungsfallen
- Allgemeine Normen/Standards wie ISO 27001 oder BSI IT-Grundschutz nennen, die keine gesetzlichen Grundlagen sind.

## Aufgabe 3b (4 Punkte) · Operator: Nennen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 6](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=6>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 4](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=4>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/BSI-Modellierung|BSI-Modellierung]], [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Physische Sicherheit und Infrastruktur|Physische Sicherheit und Infrastruktur]], [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Sicherheitsmanagement und Maßnahmen|Sicherheitsmanagement und Maßnahmen]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/IT_Sicherheit_Skript_Wittmann|IT_Sicherheit_Skript_Wittmann]] (S. [36, 40, 41])
- **Handlungssituation:** BSI-Umsetzungshinweise zum Schutz von Informationen bei Telearbeit.
- **Gefordert:** Für vier Bereiche (Zutrittsschutz Telearbeitsplatz, Sichere Anmeldung am Laptop, Sichere Datenkommunikation, Transport von Datenträgern) jeweils ein Beispiel für eine sinnvolle technisch-organisatorische Maßnahme nennen.

### Erwartungshorizont / Bewertungsmaßstab
- Zutrittsschutz Telearbeitsplatz: z. B. separater Arbeitsraum, Fenster/Türen schließen, abschließbarer Schrank für Laptop (1 P.)
- Sichere Anmeldung am Laptop: z. B. sichere Passwörter, Zwei-Faktor-Authentifizierung (1 P.)
- Sichere Datenkommunikation: z. B. VPN-Nutzung, sichere Protokolle, eingeschränkte Zugriffszeiten, Protokollierung (1 P.)
- Transport von Datenträgern: z. B. Verschlüsselung, staub-/wasserdichter Transportkoffer, Übergabe nur an berechtigte Personen, Protokollierung (1 P.)

### Typische Prüfungsfallen
- Maßnahmen dem falschen Bereich zuordnen (z. B. Passwort bei Zutrittsschutz statt Anmeldung).

## Aufgabe 3ca (2 Punkte) · Operator: Nennen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 6](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=6>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 4](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=4>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Sicherheitsmanagement und Maßnahmen|Sicherheitsmanagement und Maßnahmen]], [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/IT-Sicherheit Grundlagen|IT-Sicherheit Grundlagen]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/IT_Sicherheit_Skript_Wittmann|IT_Sicherheit_Skript_Wittmann]] (S. [3, 40])
- **Handlungssituation:** SSD-Vollverschlüsselung des Laptops mit TPM als Schlüsselspeicher und Passwortentsperrung beim Start.
- **Gefordert:** Zwei Kriterien für ein sicheres Passwort nennen.

### Erwartungshorizont / Bewertungsmaßstab
- Zwei Kriterien (je 1 P., max. 2 P.): z. B. ausreichende Mindestlänge (z. B. mind. 8 bzw. 12 Zeichen), Kombination aus Groß-/Kleinbuchstaben, Ziffern und Sonderzeichen, kein Wörterbuchwort / keine persönlichen Daten

### Typische Prüfungsfallen
- Nur „komplex“ schreiben, ohne konkrete Merkmale wie Zeichenarten oder Mindestlänge zu nennen.

## Aufgabe 3cb (3 Punkte) · Operator: Beurteilen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 7](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=7>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 4](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=4>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/IT-Sicherheit Grundlagen|IT-Sicherheit Grundlagen]], [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Kryptografie Hash und Signatur|Kryptografie, Hash und Signatur]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/IT_Sicherheit_Skript_Wittmann|IT_Sicherheit_Skript_Wittmann]] (S. [70, 100])
- **Handlungssituation:** Sicherung des Wiederherstellungsschlüssels für die SSD-Verschlüsselung.
- **Gefordert:** Drei Verfahren zur Sicherung des Wiederherstellungsschlüssels (In Cloud-Speicher hochladen, Auf USB-Stick speichern, Wiederherstellungsschlüssel ausdrucken) stichwortartig mit jeweils einem charakteristischen Vorteil und einem Nachteil beurteilen.

### Erwartungshorizont / Bewertungsmaßstab
- In Cloud-Speicher hochladen: Vorteil z. B. von verschiedenen IT-Geräten aus erreichbar; Nachteil z. B. Cloud-Provider hält Datenschutzrichtlinien ggf. nicht ein / Internetzugang nötig (1 P.)
- Auf USB-Stick speichern: Vorteil z. B. Mobilität / offline verfügbar; Nachteil z. B. kann leicht verloren gehen oder defekt werden (1 P.)
- Wiederherstellungsschlüssel ausdrucken: Vorteil z. B. kein IT-Endgerät zum Auslesen erforderlich; Nachteil z. B. Drucker und sichere Ablage erforderlich / Abtippfehler möglich (1 P.)

### Typische Prüfungsfallen
- Vorteile und Nachteile zu allgemein formulieren oder für die bereits vorgegebene erste Zeile (Textdatei auf PC) Punkte erwarten.

## Aufgabe 3cc (4 Punkte) · Operator: Beschreiben

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 7](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=7>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 4](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=4>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/IT-Sicherheit Grundlagen|IT-Sicherheit Grundlagen]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/IT_Sicherheit_Skript_Wittmann|IT_Sicherheit_Skript_Wittmann]] (S. [70, 100]), [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Abded_Mitschriften|FU_IT_2LJ_Abded_Mitschriften]] (S. [5])
- **Handlungssituation:** Schutzziele der Verschlüsselungssoftware auf der lokalen SSD.
- **Gefordert:** Beschreiben, was die beiden Sicherheitsziele Vertraulichkeit und Integrität in Bezug auf die Daten auf der SSD bedeuten.

### Erwartungshorizont / Bewertungsmaßstab
- Vertraulichkeit: Die Daten auf der SSD können nur von berechtigten Personen eingesehen/gelesen werden (2 P.)
- Integrität: Eine unbefugte/unbeabsichtigte Veränderung der gespeicherten Daten wird verhindert bzw. kann bemerkt werden (2 P.)

### Typische Prüfungsfallen
- Integrität mit Verfügbarkeit oder Authentizität verwechseln.

## Aufgabe 3cd (2 Punkte) · Operator: Beurteilen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 7](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=7>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 4](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=4>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Kryptografie Hash und Signatur|Kryptografie, Hash und Signatur]], [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/IT-Sicherheit Grundlagen|IT-Sicherheit Grundlagen]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/IT_Sicherheit_Skript_Wittmann|IT_Sicherheit_Skript_Wittmann]] (S. [40, 70])
- **Handlungssituation:** Diebstahl des gesamten Laptops mit TPM-gestützter SSD-Verschlüsselung und Pre-Boot-Passwort.
- **Gefordert:** Beurteilen, inwiefern das beschriebene Verschlüsselungssystem (TPM + Passwort beim Start) die Daten auf der SSD im Fall eines Diebstahls des gesamten Laptops sichert.

### Erwartungshorizont / Bewertungsmaßstab
- Auf die Daten kann nicht zugegriffen werden, da das Passwort zum Entsperren des Laufwerks (bzw. zur Freigabe des Schlüssels) nicht vorliegt (2 P.)

### Typische Prüfungsfallen
- Annehmen, das TPM allein würde ohne Passwortabfrage beim Diebstahl des gesamten Laptops keinen Schutz bieten, obwohl explizit ein Start-Passwort verlangt wird.

## Aufgabe 3da (2 Punkte) · Operator: Beschreiben

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 7](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=7>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 4](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=4>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Kryptografie Hash und Signatur|Kryptografie, Hash und Signatur]], [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/BSI-Modellierung|BSI-Modellierung]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/IT_Sicherheit_Skript_Wittmann|IT_Sicherheit_Skript_Wittmann]] (S. [40, 41, 100, 101, 103])
- **Handlungssituation:** Aufbau einer sicheren Verbindung vom Telearbeitsplatz auf einen Server im Firmennetz per VPN.
- **Gefordert:** Den sicherheitstechnischen Vorteil eines Virtual Private Network (VPN) beschreiben.

### Erwartungshorizont / Bewertungsmaßstab
- Eine sichere (verschlüsselte) Datenübertragung kann auch über ein unsicheres öffentliches Netz (Internet) gewährleistet werden (2 P.)

### Typische Prüfungsfallen
- Nur „verschlüsselte Verbindung“ nennen, ohne den Bezug zum unsicheren öffentlichen Transportnetz (Internet) herzustellen.

## Aufgabe 3db (3 Punkte) · Operator: Beschreiben

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 7](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=7>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 4](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=4>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/Kryptografie Hash und Signatur|Kryptografie, Hash und Signatur]]
- **Skript-Belege im Vault:** [[02_Faecher/ITT_IT_Technik/Quellen/IT_Sicherheit_Sicherheitsmanagement|IT_Sicherheit_Sicherheitsmanagement]] (S. [8, 9])
- **Handlungssituation:** Zusätzliche Ausstellung eines persönlichen digitalen Zertifikats durch den Arbeitgeber für den VPN-Zugriff.
- **Gefordert:** Die vom Arbeitgeber mithilfe des digitalen Zertifikats geplante Identifizierung beschreiben.

### Erwartungshorizont / Bewertungsmaßstab
- Das digitale Zertifikat dient der eindeutigen Authentifizierung (Identitätsprüfung) des Mitarbeiters am Telearbeitsplatz gegenüber dem Server im Firmennetz (3 P.)

### Typische Prüfungsfallen
- Zertifikat mit der Transportverschlüsselung durch das VPN verwechseln statt auf die Authentifizierung/Identitätsprüfung des Mitarbeiters einzugehen.

## Aufgabe 4aa (4 Punkte) · Operator: Nennen

- **Aufgabentyp:** `freitext`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 8](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=8>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 4](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=4>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Projektplanung und Netzplanmethode|Projektplanung und Netzplanmethode]]
- **Skript-Belege im Vault:** [[02_Faecher/BGWP_Betriebswirtschaft/Quellen/Bgwp_schredl|Bgwp_schredl]] (S. [18, 28, 30, 37])
- **Handlungssituation:** Einführung eines neuen Ticketsystems zur Verwaltung von Serviceanfragen; Projektüberwachung in der Planungsabteilung.
- **Gefordert:** Jeweils zwei wesentliche Merkmale von Gantt-Diagramm und Netzplan nennen.

### Erwartungshorizont / Bewertungsmaßstab
- Gantt-Diagramm (2 Merkmale, je 1 P.): z. B. bessere Visualisierung des zeitlichen Ablaufs, nutzbar für Terminplanung, Darstellung in Balkenform
- Netzplan (2 Merkmale, je 1 P.): z. B. übersichtliche Darstellung der Abhängigkeiten von Projektphasen, Darstellung von frühestem/spätestem Anfangs- und Endzeitpunkt (sowie Puffer/kritischem Pfad), besserer Vergleich einzelner Projektphasen

### Typische Prüfungsfallen
- Merkmale von Gantt-Diagramm und Netzplan vermischen (z. B. Balkendarstellung beim Netzplan nennen).

## Aufgabe 4ab (3 Punkte) · Operator: In Reihenfolge bringen

- **Aufgabentyp:** `zuordnung`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 8](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=8>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 4](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=4>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/Datenbankgrundlagen und Datenbankentwicklung|Datenbankgrundlagen und Datenbankentwicklung]], [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/Softwarelebenszyklus und Vorgehensmodelle|Softwarelebenszyklus und Vorgehensmodelle]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/AE_2LJ_Kislik_Mitschrift|AE_2LJ_Kislik_Mitschrift]] (S. [7, 8, 9]), [[02_Faecher/AE_Anwendungsentwicklung/Quellen/01_Algorithmus_Programm_Software_EVA|01_Algorithmus_Programm_Software_EVA]] (S. [26])
- **Handlungssituation:** Phasenplanung für das Ticketsystem-Projekt (Datenbank-/Systementwicklung).
- **Gefordert:** Sechs Vorgänge (1 Test und Validation, 2 Entwurf der Verteilung im Netz, 3 Logischer Entwurf, 4 Konzeptioneller Entwurf, 5 Anwendung und Wartung, 6 Physischer Entwurf/Implementierung) nach „Anforderungsanalyse“ in die richtige Reihenfolge bringen.

### Erwartungshorizont / Bewertungsmaßstab
- Korrekte Reihenfolge nach Anforderungsanalyse: 4 (Konzeptioneller Entwurf) -> 3 (Logischer Entwurf) -> 2 (Entwurf der Verteilung im Netz) -> 6 (Physischer Entwurf/Implementierung) -> 1 (Test und Validation) -> 5 (Anwendung und Wartung) (je richtigem Feld 0,5 P., gesamt 3 P.)

### Typische Prüfungsfallen
- Logischen Entwurf (3) und Konzeptionellen Entwurf (4) vertauschen.
- Entwurf der Verteilung im Netz (2) hinter die Implementierung (6) setzen.

## Aufgabe 4ba (6 Punkte) · Operator: Erstellen

- **Aufgabentyp:** `diagramm`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 8](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=8>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 5](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=5>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Projektplanung und Netzplanmethode|Projektplanung und Netzplanmethode]]
- **Skript-Belege im Vault:** [[02_Faecher/BGWP_Betriebswirtschaft/Quellen/Bgwp_schredl|Bgwp_schredl]] (S. [18, 28])
- **Handlungssituation:** Projektplanung für das Ticketsystem mit den Vorgängen A (3 Tage, Vorgabe), B (6 Tage nach A), D (8 Tage nach A), E (5 Tage nach A), C (4 Tage nach B), F (3 Tage nach C, D und E), G (2 Tage nach F).
- **Gefordert:** Gantt-Diagramm (Balken und Abhängigkeiten) für die Vorgänge B bis G auf Basis der Vorgangsdauern und Nachfolgerbeziehungen erstellen.

### Erwartungshorizont / Bewertungsmaßstab
- Vorgang B: Tage 4–9 (6 Tage) (1 P.)
- Vorgang C: Tage 10–13 (4 Tage) (1 P.)
- Vorgang D: Tage 4–11 (8 Tage) (1 P.)
- Vorgang E: Tage 4–8 (5 Tage) (1 P.)
- Vorgang F: Tage 14–16 (3 Tage, nach C, D, E) (1 P.)
- Vorgang G: Tage 17–18 (2 Tage, nach F) (1 P.)

### Typische Prüfungsfallen
- Vorgang F bereits nach D (Tag 12) oder E (Tag 9) beginnen lassen, statt auf das Ende aller drei Vorgänger C, D und E (Tag 13) zu warten.

## Aufgabe 4bb (1 Punkte) · Operator: Ermitteln

- **Aufgabentyp:** `berechnung`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 8](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=8>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 5](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=5>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Projektplanung und Netzplanmethode|Projektplanung und Netzplanmethode]]
- **Skript-Belege im Vault:** [[02_Faecher/BGWP_Betriebswirtschaft/Quellen/Bgwp_schredl|Bgwp_schredl]] (S. [39, 40, 43])
- **Handlungssituation:** Auswertung des erstellten Gantt-Diagramms für das Ticketsystem-Projekt.
- **Gefordert:** Ermitteln, nach wie vielen Tagen das Projekt frühestens beendet werden kann.

### Erwartungshorizont / Bewertungsmaßstab
- Nach 18 Tagen (kritischer Pfad: A 3 + B 6 + C 4 + F 3 + G 2 = 18 Tage) (1 P.)

### Typische Prüfungsfallen
- Aufgabenfehler aus 4ba fortpflanzen (z. B. Start von F an Tag 12 ergibt 16 Tage).

## Aufgabe 4bc (1 Punkte) · Operator: Ermitteln

- **Aufgabentyp:** `berechnung`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 8](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=8>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 5](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=5>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Wirtschaft_und_Recht/Projektplanung und Netzplanmethode|Projektplanung und Netzplanmethode]]
- **Skript-Belege im Vault:** [[02_Faecher/BGWP_Betriebswirtschaft/Quellen/Bgwp_schredl|Bgwp_schredl]] (S. [40, 41])
- **Handlungssituation:** Pufferanalyse im Gantt-Diagramm.
- **Gefordert:** Ermitteln, welcher Vorgang den größten Puffer in Tagen hat.

### Erwartungshorizont / Bewertungsmaßstab
- Vorgang E (Hinweis: In der offiziellen Lösung steht „Vorgang C“, rechnerisch liegt Vorgang E mit Tagen 4–8 vor F ab Tag 14 mit 5 Tagen Puffer; D hat 2 Tage Puffer, B und C haben 0 Tage Puffer) (1 P.)

### Typische Prüfungsfallen
- Hinweis auf offizielle IHK-Lösung: Im Lösungsheft ist „Vorgang C“ abgedruckt, obwohl nach dem Gantt-Diagramm auf derselben Lösungsseite Vorgang E (Ende Tag 8, F startet Tag 14 -> 5 Tage Puffer) bzw. D (2 Tage) Puffer hat, während C (Ende Tag 13) auf dem kritischen Pfad liegt.

## Aufgabe 4ca (5 Punkte) · Operator: Ergänzen

- **Aufgabentyp:** `diagramm`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 9](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=9>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 5](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=5>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/Datenbankmodellierung und ER-Modell|Datenbankmodellierung und ER-Modell]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/AE_2LJ_Kislik_Skript|AE_2LJ_Kislik_Skript]] (S. [58, 59, 60, 62])
- **Handlungssituation:** Erstellung des Datenbanksystems für das Ticketsystem; Erweiterung des bestehenden ER-Diagramms um die Entität „Taetigkeiten“ (Start, Ende, Beschreibung, Ergebnis).
- **Gefordert:** ERD um die fehlenden Beziehungen/Kardinalitäten (Ticket „führt zu“ Taetigkeiten, Mitarbeiter „führt aus“ Taetigkeiten) und die drei fehlenden Attribute bei Taetigkeiten (ZeitstempelStart, ZeitstempelEnde, MitarbeiterID(FK)) ergänzen.

### Erwartungshorizont / Bewertungsmaßstab
- Beziehung Ticket – führt zu – Taetigkeiten mit Kardinalität 1:n (1 Ticket -> n Tätigkeiten) (1 P.)
- Beziehung Mitarbeiter – führt aus – Taetigkeiten mit Kardinalität 1:n (1 Mitarbeiter -> n Tätigkeiten) (1 P.)
- Attribut ZeitstempelStart (oder Start) an Taetigkeiten (1 P.)
- Attribut ZeitstempelEnde (oder Ende) an Taetigkeiten (1 P.)
- Attribut MitarbeiterID(FK) (Fremdschlüsselkennung kann entfallen) an Taetigkeiten (1 P.)

### Typische Prüfungsfallen
- Kardinalitäten bei „führt zu“ oder „führt aus“ als n:m statt 1:n angeben.
- Den Fremdschlüssel MitarbeiterID bei Taetigkeiten vergessen.

## Aufgabe 4cb (2 Punkte) · Operator: Erstellen

- **Aufgabentyp:** `sql`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 10](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=10>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 6](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=6>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/SQL-Aggregatfunktionen und Gruppierung|SQL-Aggregatfunktionen und Gruppierung]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/AE_2LJ_Kislik_Mitschrift|AE_2LJ_Kislik_Mitschrift]] (S. [37, 40, 41])
- **Handlungssituation:** Statistische Auswertung der Ticketdatenbank (Tabelle Ticket mit TicketID, Prioritaet).
- **Gefordert:** SQL-Abfrage erstellen, um die Anzahl der Tickets pro Priorität zu ermitteln (Ausgabe: Prioritaet und zugehörige Anzahl).

### Erwartungshorizont / Bewertungsmaßstab
- SELECT Prioritaet, COUNT(TicketID) (oder COUNT(*)) (1 P.)
- FROM Ticket GROUP BY Prioritaet; (1 P.)

### Typische Prüfungsfallen
- GROUP BY Prioritaet vergessen, sodass nur eine Gesamtzeile ausgegeben wird.

## Aufgabe 4cc (3 Punkte) · Operator: Erstellen

- **Aufgabentyp:** `sql`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 10](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=10>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 6](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=6>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/SQL-Aggregatfunktionen und Gruppierung|SQL-Aggregatfunktionen und Gruppierung]], [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/SQL-Grundlagen und SELECT-Abfragen|SQL-Grundlagen und SELECT-Abfragen]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/AE_2LJ_Kislik_Skript|AE_2LJ_Kislik_Skript]] (S. [33, 34])
- **Handlungssituation:** Berechnung des Prozentsatzes von Kunden, die bereits Tickets eröffnet haben.
- **Gefordert:** SQL-Abfrage erstellen, um die Anzahl der unterschiedlichen Kunden mit mindestens einem Ticket in der Ticketdatenbank zu bestimmen (Tabelle Ticket, Spalte KundenID).

### Erwartungshorizont / Bewertungsmaßstab
- SELECT COUNT(DISTINCT KundenID) (z. B. AS AnzahlKunden) (2 P.)
- FROM Ticket; (1 P.)

### Typische Prüfungsfallen
- DISTINCT vergessen (COUNT(KundenID) zählt Tickets statt eindeutiger Kunden).

## Aufgabe 4cd (3 Punkte) · Operator: Analysieren und beschreiben

- **Aufgabentyp:** `code_trace`
- **Klausur-Referenz:** [AP1_2023_Herbst_Aufgaben.pdf S. 10](<06_Altklausuren/AP1/AP1_2023_Herbst_Aufgaben.pdf#page=10>)
- **Lösungs-Referenz:** [AP1_2023_Herbst_Loesung.pdf S. 6](<06_Altklausuren/Loesungen/AP1_2023_Herbst_Loesung.pdf#page=6>)
- **Kanonische Themen:** [[03_Themen/Visuell_geprueft/Anwendungsentwicklung/SQL-Grundlagen und SELECT-Abfragen|SQL-Grundlagen und SELECT-Abfragen]]
- **Skript-Belege im Vault:** [[02_Faecher/AE_Anwendungsentwicklung/Quellen/AE_2LJ_Kislik_Mitschrift|AE_2LJ_Kislik_Mitschrift]] (S. [29, 30, 35])
- **Handlungssituation:** Analyse einer vorgegebenen SQL-Abfrage auf der Tabelle Ticket.
- **Gefordert:** SQL-Abfrage `SELECT Problembeschreibung, Prioritaet, Zustand, ErfassungDatum FROM Ticket WHERE Month(NOW())-Month(ErfassungDatum) > 2 AND Zustand="offen" ORDER BY ErfassungDatum ASC;` analysieren und das zu erwartende Ergebnis beschreiben.

### Erwartungshorizont / Bewertungsmaßstab
- Filterkriterium: Alle offenen Tickets (Zustand = "offen"), deren Erfassungsmonat mehr als zwei Monate zurückliegt (1 P.)
- Projektion: Es werden nur Problembeschreibung, Prioritaet, Zustand und ErfassungDatum ausgegeben (1 P.)
- Sortierung: Aufsteigend nach ErfassungDatum (vom ältesten zum neuesten Ticket) (1 P.)

### Typische Prüfungsfallen
- Die Sortierreihenfolge (ASC = aufsteigend, ältestes Ticket zuerst) oder die konkreten ausgegebenen Spalten nicht benennen.

