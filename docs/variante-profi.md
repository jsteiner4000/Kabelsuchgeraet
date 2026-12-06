# Vorschlag: Variante „Profi“

**Stand:** 06.12.2026 · **Status:** Vorschlag, wartet auf Julius' Entscheidung (E-045)

Anlass: Julius möchte ein Gerät, das richtig gut funktioniert, technisch sauber gebaut ist, lange hält, wie ein
Profigerät aussieht, möglichst weite Kabelstrecken schafft und möglichst universell ist. Das geht über die
Variante „Einfach“ (E-034) hinaus und auch über die frühere Variante C.

---

## 1. Was „Profi“ hier konkret heißt

| Ziel | Woran man es merkt | Womit wir es erreichen |
|---|---|---|
| **Weite Kabelstrecken** | 500 m und mehr mit Erde am Ende, ca. 300–500 m mit offenem Ende | Endstufe mit Stromregelung bis ca. 150 mA und bis 25 V eff, drei Frequenzen, Strommessung im Handgerät |
| **Universell** | jede Suchaufgabe aus dem Alltag ohne Umbauen | drei Frequenzen, Einspeisung G/A/P, Spitze, Null, Links/Rechts, Tiefe, Strom, Stromrichtung, Zange für Bündel, Spitze für die Ader am Ende |
| **Technisch sauber** | ruhige, stabile Anzeige; echte Messwerte | 24-bit-Wandler in beiden Geräten, digitale Lock-in-Auswertung, kalibrierte Spulen |
| **Langlebig** | übersteht Baustelle, Kurzschluss, Fremdspannung, Jahre im Koffer | Leistungs-OPV mit eingebautem Kurzschluss- und Übertemperaturschutz, Ausgangsrelais, Schutz bis 60 V DC / 50 V AC, Sicherheitsbuchsen, Akku mit Schutzschaltung, hergestellte Platinen |
| **Profi-Look** | sieht aus wie ein Messgerät, nicht wie ein Bastelprojekt | Gehäuse mit Gummiprotektoren, Sichtfenster, echten Tasten, eingeprägter Beschriftung; Anzeige im Stil eines Messinstruments |

## 2. Sender

- **Signal:** sauberer Sinus aus einem 24-bit-D/A-Wandler (PCM5102A) statt des 8-bit-Wandlers im ESP32-S2.
- **Drei Frequenzsätze** (aus E-029, alle neben den 50-Hz-Oberwellen):
  - **Tief** 1041,7 + 520,8 Hz: lange Leitungen mit Erde am Ende, wenig Übersprechen auf Nachbarkabel
  - **Standard** 8333 + 4167 Hz: Alltag
  - **Hoch** 33 333 Hz: offene Enden, Hohlwand; treibt bei gleicher Spannung ca. viermal mehr Strom in die
    Leitungskapazität
- **Endstufe:** Brücke aus zwei Leistungs-OPV (TO-220 auf Kühlblech, z. B. OPA548 oder LM1875) an 36 V. Bis
  25 V eff (Grenze Schutzkleinspannung, S-04) und ca. 150 mA. Die Bausteine begrenzen Strom und Temperatur selbst;
  das hält Kurzschlüsse auf Dauer aus.
- **Stromregelung:** Der Sender misst Spannung und Strom am Ausgang (24-bit-Wandler PCM1808, gleicher Takt wie
  der D/A-Wandler) und regelt auf einen eingestellten Strom, z. B. 10 / 30 / 100 mA. Dann ist das Signal im
  Handgerät auf jeder Leitung gleich stark, egal wie lang sie ist.
- **Lastbild:** Aus Spannung, Strom und Phase zeigt der Sender Impedanz in Ω und den Zustand des Endes:
  offen (kapazitiv), gebrückt oder geerdet, Gerät dran. Bei offenen Paaren schätzt er die Länge aus der
  Kapazität. Den Schleifenwiderstand (Durchgang) zeigt er bei Tief in Ω.
- **Ausgangsrelais und Fremdspannungsprüfung:** Das Relais trennt die Endstufe von den Buchsen, solange nicht
  gesendet wird. Vor dem Einschalten misst der Sender die Spannung an den Buchsen und sendet nicht, wenn dort
  etwas anliegt. Er zeigt nie „spannungsfrei“ an (Grundsatz aus E-022).
- **Anschlüsse:** zwei 4-mm-Sicherheitsbuchsen A (rot) und E (grün-gelb) mit Schutzklappe, dazu abnehmbare
  Messleitungen mit Abgreifklemmen. Verschlissene Leitungen tauscht man aus, das Gerät bleibt.
- **Bedienung und Anzeige:** 2″-Farbdisplay, vier Tasten. Das Display zeigt zum gewählten Modus das
  Anschlussbild, dazu Strom, Spannung, Lastbild, Batterie und Restlaufzeit.
- **Versorgung:** wahlweise Akku (2 × 18650 mit Schutzschaltung, Laden über USB-C) oder 6 × AA.

## 3. Handgerät

- **Drei Spulen:**
  - Spule 1 quer im Kopf, direkt unter der Abtastfläche (Spitze, wie bisher)
  - Spule 2 senkrecht im Kopf (Null und Links/Rechts-Pfeile)
  - Spule 3 quer am unteren Ende des Griffs, ca. 20 cm unter Spule 1
- **Tiefe und Strom:** Aus dem Verhältnis von Spule 1 und Spule 3 rechnet das Gerät die Tiefe und den Strom in
  der Leitung in mA, wie Profigeräte. Beim Verfolgen sieht man daran, ob man noch auf der richtigen Leitung ist:
  An einer Abzweigung oder auf einem Nachbarkabel ist der Strom deutlich kleiner.
- **Stromrichtung** wie gehabt (Zweiton, Referenztaste) für volle Trassen.
- **Auswertung:** vier Kanäle mit 24 bit (zwei PCM1808, gemeinsamer Takt), rauscharme Vorverstärker, Lock-in in
  allen Kanälen, Frequenz wird automatisch erkannt.
- **Zubehörbuchse** (robuster 4-poliger Rundstecker, kein Kopfhöreranschluss) für:
  - **Empfängerzange:** ein Klappferrit, den man um ein einzelnes Kabel in der Trasse legt. Zeigt Strom und
    Stromrichtung genau dieses Kabels. So findet man die richtige Leitung im Bündel eindeutig.
  - **Aderspitze:** kleine Tastspitze, um am abisolierten Ende die gesuchte Ader zu finden (Modus A).
- **Anzeige und Ton:** 2″-Farbdisplay, Lautsprecher mit Verstärker (laut genug für Baustellen), vier Tasten.
- **Versorgung:** wahlweise Akku (1 × 18650, Laden über USB-C) oder 4 × AA.

## 4. Bauweise und Gehäuse

- **Gefertigte Platinen**, kein Lochraster. Alle Teile bedrahtet oder als steckbares Modul (ESP32-S3,
  Wandlermodule, Display, Spannungswandler). Das kannst du selbst löten, und jedes Teil lässt sich einzeln
  tauschen. Das hält länger als eine kompakte SMD-Platine, an der man nichts reparieren kann.
- **Gehäuse (Phase 7):** PETG als Grundkörper, TPU für Stoßschutz, Griffzonen und Tastenmembran.
  Gewindeeinsätze und Edelstahlschrauben, Sichtfenster vor dem Display, eingeprägte Beschriftung,
  Trageöse bzw. Gurt. Sender mit Klappe über den Buchsen. Klare Formensprache in zwei Farben, z. B. Graphit
  mit einer Signalfarbe. Die Farbe entscheidest du in Phase 7.
- **Anzeige:** großes, ruhiges Messwertfeld, Balken mit Spitzenwert, eindeutige Symbole, gleiche Gestaltung in
  beiden Geräten. Keine Spielereien, jeder Wert ist ein Messwert (A-01).

## 5. Was von der bisherigen Arbeit bleibt

Die Physik (Einspeisen gegen Erde), die Lock-in-Auswertung mit Stromrichtung (auf dem PC getestet), die Firmware
für den PCM1808 aus Variante C, die Bauform mit dem Kopf oben, der Platinen-Generator in `hardware/kicad/` und
die Messprogramme. Neu sind vor allem Endstufe, Stromregelung, dritte Spule, Zubehör, Akku und das Gehäuse.

## 6. Reichweite (Abschätzung)

| Fall | Strom am Anfang | Strom kurz vor dem Ende | Ergebnis |
|---|---|---|---|
| 500 m, Ende geerdet, Tief, 100 mA geregelt | 100 mA | 100 mA | Feld in 1 m Abstand ca. 20 nT, also ca. 200-mal über der Erkennungsgrenze; die Länge ist kein Problem |
| 500 m, Ende offen, Standard, 20 V | ca. 25 mA | ca. 2,5 mA bei 90 % der Länge | in 0,5 m Abstand ca. 1 nT, gut ortbar |
| 500 m, Ende offen, Hoch, 20 V | ca. 100 mA | ca. 10 mA bei 90 % der Länge | ca. viermal mehr als Standard |
| zum Vergleich Variante „Einfach“, Ende offen | ca. 14 mA | ca. 1,4 mA | reicht, aber mit wenig Reserve |

Annahme: Kapazität des Bündels gegen Erde ca. 50 pF/m. Am offenen Ende fließt physikalisch kein Strom mehr; die
letzten Meter findet man deshalb nur mit Erde am Ende oder mit der Aderspitze.

## 7. Kosten (Schätzung, ±25 %)

| Posten | Sender | Handgerät |
|---|---|---|
| Controller ESP32-S3 | 4 € | 4 € |
| Wandler (D/A bzw. A/D, 24 bit) | 6 € | 6 € |
| Endstufe mit Kühlblech bzw. Vorverstärker | 8–20 € | 4 € |
| Spannungswandler 36 V, Relais, Schutz | 8 € | – |
| Spulen (3) | – | 7 € |
| Display 2″ farbig, Tasten | 7 € | 6 € |
| Lautsprecher mit Verstärker | – | 3 € |
| Buchsen, Messleitungen bzw. Zubehörbuchse | 12 € | 2 € |
| Akku mit Lade- und Schutzschaltung (alternativ AA-Halter) | 15 € (5 €) | 8 € (3 €) |
| Platine (anteilig), Gehäuse-Kleinteile | 11 € | 11 € |
| **Summe** | **ca. 70–85 €** | **ca. 50 €** |
| Zubehör: Empfängerzange und Aderspitze | | ca. 10 € |

**Gesamt ca. 130–145 € pro Satz** mit Akku und Zubehör, **ca. 110–120 €** mit AA-Zellen und ohne Zubehör.
Das ist rund das Dreifache des bisherigen Ziels von 40 € (B-01). Darüber musst du entscheiden (B-02).

Zum Vergleich: Ein gekauftes Profigerät dieser Klasse (Sender + Empfänger mit Stromrichtung, Tiefe und Strom)
kostet ein Vielfaches davon.

## 8. Ablauf

1. Du entscheidest die Punkte in Kap. 9.
2. Konzept v3.0 und Lastenheft v3.0 mit Zielwerten, visuelle Übersicht mit Konzeptbildern des Profi-Looks.
3. Phase 3 neu zuschneiden: getestet werden die neuen Teile (Endstufe mit Stromregelung, zwei PCM1808 an einem
   Takt, Tiefe und Strom mit zwei Spulen, Empfängerzange). Was aus dem Mini-Test schon bestellt ist, kann
   weiterverwendet werden.
4. Danach Schaltung, Platinen, Firmware, Gehäuse wie gehabt.

## 9. Offene Entscheidungen (mit Empfehlung)

| # | Frage | Empfehlung |
|---|---|---|
| P-1 | Budget: Ist ca. 120–145 € pro Satz in Ordnung? Oder wo liegt deine Obergrenze? | deine Entscheidung |
| P-2 | Versorgung: Akku (18650, USB-C) oder AA wie bisher? | Akku: mehr Leistung für den Sender, laden statt Zellen kaufen |
| P-3 | Zubehör: Empfängerzange und Aderspitze mitbauen? | ja, die Zange ist für Trassen das wichtigste Werkzeug |
| P-4 | Bauweise: gefertigte Platinen mit bedrahteten Teilen und Modulen, oder Platinen fertig bestückt vom Hersteller (SMD, kompakter, für einen Satz teurer)? | bedrahtet und Module: reparierbar, du lötest selbst |
| P-5 | Display: Farbdisplay 2″ oder OLED wie bisher? | Farbdisplay: Pfeile und Warnungen farbig, wirkt wie ein Messgerät |
