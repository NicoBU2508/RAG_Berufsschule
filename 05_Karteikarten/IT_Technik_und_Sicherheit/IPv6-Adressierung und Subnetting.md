---
typ: karteikarten_deck
thema: IPv6-Adressierung und Subnetting
kategorie: IT_Technik_und_Sicherheit
pruefung: AP1/AP2
thema_quelle: 03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/IPv6-Adressierung
  und Subnetting.md
stand_karten: '2026-12-14'
stand_quelle: '2026-12-14'
quellseiten_anzahl: 7
quellseiten_hash: 4bfc26a24b83
quellseiten:
- 02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Abded_Mitschriften#page=29
- 02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell#page=38
- 02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell#page=39
- 02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell#page=40
- 02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell#page=41
- 02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell#page=42
- 02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell#page=43
rag_include: false
canonical_evidence: false
tags:
- karteikarten
- flashcards/it-technik-und-sicherheit/ipv6-adressierung-und-subnetting
---
# 🗂️ Karteikarten: IPv6-Adressierung und Subnetting

> [!tip] Quellenbasis
> Alle Karten basieren ausschließlich auf [[03_Themen/Visuell_geprueft/IT_Technik_und_Sicherheit/IPv6-Adressierung und Subnetting|IPv6-Adressierung und Subnetting]] (**7 visuell geprüfte Seiten**).

---

<!-- card-id: ipv6-adressierung-und-subnetting-01 | typ: definition | pruefung: AP1/AP2 -->
**Welche vier kanonischen Kürzungsregeln legt RFC 5952 für die Textdarstellung von IPv6-Adressen fest?**
?
**1. Führende Nullen weglassen** (ein reiner Nullblock `0000` wird zu `0`). **2. `::` maximal nutzen** (längste zusammenhängende Nullblock-Folge kürzen). **3. Kein `::` für nur einen 16-Bit-Nullblock** (`2001:db8:0:1:1:1:1:1` statt `::`). **4. Bei gleich langen Nullblock-Folgen die erste kürzen** und **Hex-Zeichen `a–f` klein schreiben**.
*Quelle: ITT IT-Technik (2. LJ) · [Einf Funktsw OSI 23-3.pdf · S. 38](<99_Originale/Berufsschule/ITT/2_LJ/FU_IT_Ott/Einf Funktsw OSI 23-3.pdf#page=38>) (von 43) · [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell|Quellnotiz]]*

---

<!-- card-id: ipv6-adressierung-und-subnetting-02 | typ: pruefungsfalle | pruefung: AP1/AP2 -->
**Warum ist `2001:db8::1:1:1:1:1` nach RFC 5952 ungültig, obwohl nur ein 16-Bit-Feld `0000` ausgelassen wurde?**
?
Nach Abschnitt 4.2.2 darf **`::` niemals eingesetzt werden, um nur ein einzelnes 16-Bit-`0`-Feld zu kürzen**. Korrekt ist **`2001:db8:0:1:1:1:1:1`**.
*Quelle: ITT IT-Technik (2. LJ) · [Einf Funktsw OSI 23-3.pdf · S. 38](<99_Originale/Berufsschule/ITT/2_LJ/FU_IT_Ott/Einf Funktsw OSI 23-3.pdf#page=38>) (von 43) · [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell|Quellnotiz]]*

---

<!-- card-id: ipv6-adressierung-und-subnetting-03 | typ: anwendung | pruefung: AP1/AP2 -->
**Wie lautet die kanonische Kurzschreibweise nach RFC 5952 für `2001:0db8:0000:0000:0001:0000:0000:0001` und für `3ffe:1944:0100:000a:0000:00bc:2500:0d0b`?**
?
`2001:0db8:0000:0000:0001:0000:0000:0001` → **`2001:db8::1:0:0:1`** (bei gleich langen Nullsequenzen wird die **erste** gekürzt). `3ffe:1944:0100:000a:0000:00bc:2500:0d0b` → **`3ffe:1944:100:a:0:bc:2500:d0b`** (ein einzelnes Nullfeld bleibt `0`, führende Nullen entfallen).
*Quelle: ITT IT-Technik (2. LJ) · [Einf Funktsw OSI 23-3.pdf · S. 38–39](<99_Originale/Berufsschule/ITT/2_LJ/FU_IT_Ott/Einf Funktsw OSI 23-3.pdf#page=38>) (von 43) · [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell|Quellnotiz]]*

---

<!-- card-id: ipv6-adressierung-und-subnetting-04 | typ: anwendung | pruefung: AP1/AP2 -->
**Wie bestimmt man zu einer IPv6-Adresse mit Präfixlänge (z. B. `dead:beef:coed:1434::/48` oder `1:0:3:333::1/64`) die Prefix-Adresse?**
?
Die ersten **`/n` Bits** von links bleiben unverändert, alle übrigen Host-/Interface-Bits bis Bit 128 werden auf **`0`** gesetzt und als **`::`** gekürzt (z. B. `/48` = erste drei 16-Bit-Blöcke: **`dead:beef:coed::/48`**; `/64` = erste vier 16-Bit-Blöcke: **`1:0:3:333::/64`**).
*Quelle: ITT IT-Technik (2. LJ) · [Einf Funktsw OSI 23-3.pdf · S. 40](<99_Originale/Berufsschule/ITT/2_LJ/FU_IT_Ott/Einf Funktsw OSI 23-3.pdf#page=40>) (von 43) · [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell|Quellnotiz]]*

---

<!-- card-id: ipv6-adressierung-und-subnetting-05 | typ: anwendung | pruefung: AP1/AP2 -->
**Ein ISP erhält ein `/32`-IPv6-Netz und vergibt an Firmenkunden jeweils `/48`-Netze. Wie viele Firmenkunden kann er damit bedienen?**
?
Zwischen `/32` und `/48` liegen **`48 - 32 = 16` Subnetz-Bits**. Damit lassen sich **`2^16 = 65.536`** `/48`-Firmennetze bilden (und innerhalb eines `/48`-Firmennetzes bis `/64` erneut `2^16 = 65.536` Subnetze).
*Quelle: ITT IT-Technik (2. LJ) · [Einf Funktsw OSI 23-3.pdf · S. 41](<99_Originale/Berufsschule/ITT/2_LJ/FU_IT_Ott/Einf Funktsw OSI 23-3.pdf#page=41>) (von 43) · [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell|Quellnotiz]]*

---

<!-- card-id: ipv6-adressierung-und-subnetting-06 | typ: anwendung | pruefung: AP1/AP2 -->
**Aus `2000:1234:5678:100::/56` sollen 7 interne Netzwerke mit `/64` gebildet werden. Wie viele `/64`-Netze sind insgesamt möglich und wie lautet das 2. Netz?**
?
Von `/56` bis `/64` stehen **8 Subnetz-Bits** zur Verfügung (`2^8 = 256` `/64`-Netze). Das 1. Netz ist `2000:1234:5678:100::/64`, das **2. Netz** lautet **`2000:1234:5678:101::/64`** (1. Host: `...::1`, letzter Host: `...::ffff:ffff:ffff:ffff`).
*Quelle: ITT IT-Technik (2. LJ) · [Einf Funktsw OSI 23-3.pdf · S. 42](<99_Originale/Berufsschule/ITT/2_LJ/FU_IT_Ott/Einf Funktsw OSI 23-3.pdf#page=42>) (von 43) · [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Ott_OSI_Modell|Quellnotiz]]*

---

<!-- card-id: ipv6-adressierung-und-subnetting-07 | typ: definition | pruefung: AP1/AP2 -->
**Warum benötigt IPv6 für die grundlegende IP-Konfiguration häufig keinen DHCP-Server, und welches Verfahren übernimmt diese Aufgabe?**
?
IPv6 nutzt **SLAAC** (*Stateless Address Autoconfiguration*): Damit konfiguriert sich ein IPv6-Host anhand der Router-Informationen vollautomatisch selbst und bezieht die notwendige IP-Konfiguration ohne klassischen DHCP-Dienst.
*Quelle: ITT IT-Technik (2. LJ) · [Mitschriften_Abde.pdf · S. 29](<99_Originale/Berufsschule/ITT/2_LJ/FU_IT_Abded/Mitschriften_Abde.pdf#page=29>) (von 33) · [[02_Faecher/ITT_IT_Technik/Quellen/FU_IT_2LJ_Abded_Mitschriften|Quellnotiz]]*
