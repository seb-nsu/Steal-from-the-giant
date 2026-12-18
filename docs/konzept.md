# Steal from the Giant – Entwicklungskonzept

Gepflegte Fassung als Claude-Doc: https://claude.ai/artifact/3kLFHEcvcHprpmid9gBVFo

Dec 18, 2026 · @Sebastian

## 1. Pitch und Leitplanken

**Vier Diebe, ein schlafender Riese, eine schwere Kiste. Wer schreit, weckt ihn.** Steal from the Giant ist ein Online-Koop für 2 bis 4 Spieler, ausgelegt auf zwei. Die Gruppe klettert über einen schlafenden Riesen, bricht Schätze heraus und trägt sie selbst über seinen atmenden Körper zum Seil.

| Eckdaten | Festlegung |
| --- | --- |
| Titel | Arbeitstitel „Steal from the Giant“ \[Offen E-01\] |
| Genre | Koop, Extraktion, Physik-Komik |
| Spieler | 1 bis 4 online, ausgelegt auf 2 |
| Plattform | PC über Steam, Steam Deck |
| Expedition | 15 bis 25 Minuten |
| Spielzeit | 6 bis 10 Stunden bis zum Finale, danach Wiederholung |
| Technik | Godot 4.7.2 .NET, C#, Steam-Netzwerk, GiantCore aus Sleeping Giant |
| Sprachen | Englisch und Deutsch |
| Preis | 7,99 bis 9,99 €, Friends Pass prüfen |
| Laufende Kosten | keine: Host bei einem Spieler, keine eigenen Server |

**Voraussetzung \[Fest\]:** Dieses Spiel wird erst gebaut, wenn Sleeping Giant im Test und am Markt trägt und der Technik-Test aus Abschnitt 7 bestanden ist. Es ist der Nachfolger, kein Modus.

**Leitplanken für jede Entscheidung**

1. **Zu zweit vollständig.** Alles muss mit zwei Spielern funktionieren. Drei und vier erhöhen nur das Chaos.
2. **Der Riese ist das Level.** Er atmet, zuckt, träumt und dreht sich. Die Komik entsteht aus seinen Bewegungen, nicht aus geschriebenen Gags.
3. **Chaos ja, Zuschauen nein.** Wer fällt, hängt am Seil und kann gerettet werden. Niemand wartet minutenlang.
4. **Nur so viel Physik wie nötig.** Der Riese ist technisch ein statisches Level mit wechselnder Schwerkraft, die Kiste wird geführt.
5. **Das Mikrofon ist ein Moment, keine Strafe.** Reden und Lachen sind erlaubt, außer wenn das Ohr offen ist.
6. **Ein Kern für beide Spiele.** Das Schlafverhalten kommt unverändert aus GiantCore.

**Kennzeichnung:** **\[Fest\]** gilt verbindlich. **\[Startwert\]** ist eine Zahl zum Ausbalancieren und liegt in Daten. **\[Offen E-xx\]** entscheidet Sebastian, bis dahin gilt die Empfehlung aus Abschnitt 9. Grundlage sind das Kurzkonzept „Riese als Koop-Bergung“, die externe Prüfung 1 und das Entwicklungskonzept Sleeping Giant.

## 2. Spielablauf

Eine Partie besteht aus Expeditionen auf Riesen und dem Lager am Knöchel dazwischen. Jeder Riese hat ein Beuteziel. Wer es erreicht, darf zum nächsten.

### Ablauf einer Expedition \[Fest\]

1. **Lager, bis 2 Minuten:** Ausrüstung wählen, Seilwinde am Knöchel aufstellen, Route auf einer Skizze des Riesen markieren.
2. **Aufstieg:** über Knöchel, Schienbein und Hüfte zum Rumpf. Der Boden hebt und senkt sich mit dem Atem.
3. **Abbau:** Schätze sitzen unter Schuppen, in Narben, im Bart, unter Rüstungsresten. Werkzeug macht Lärm.
4. **Tragen:** Kleine Schätze trägt einer, große brauchen zwei. Wer trägt, ist langsam und kann nicht klettern.
5. **Ablassen:** An der Seilwinde wird die Beute hinuntergelassen. Erst dann zählt sie \[Fest\].
6. **Ende:** Die Gruppe zieht sich freiwillig zurück, der Riese wacht auf, oder der Morgen kommt nach 20 Minuten \[Startwert\].
7. **Abrechnung im Lager:** Beute, Beuteziel, Ausrüstung kaufen.

### Beuteziel und Fortschritt

- Jeder Riese hat ein Beuteziel über mehrere Expeditionen \[Startwert: Brom 600, Ilse 1.400, Orm 3.000\].
- Gesicherte Beute ist Geld für Ausrüstung und zählt gleichzeitig zum Ziel. Ausgeben verzögert also das Ziel, das ist die Wirtschaftsentscheidung.
- Kein Scheitern der ganzen Partie: Ein verpatztes Ziel kostet Zeit, nicht den Spielstand.

### Riesen und Finale

Die drei Riesen aus Sleeping Giant mit demselben Schlafverhalten, aber als begehbare Level.

| Riese | Level | Besonderheit |
| --- | --- | --- |
| Brom | liegt auf dem Rücken, breiter Brustkorb, kurze Wege | Lernriese |
| Ilse | liegt auf der Seite, steile Flanken, Arm als Brücke | zuckt oft, viele Stürze |
| Orm | wechselt die Lage, Bauch- und Rückenseite | dreht sich, oben wird unten |

**Finale:** Orm wird absichtlich geweckt. Während er aufsteht, klettert die Gruppe ins offene Hemd zur Herzkammer und muss den Herzstein zu zweit tragen, während der Boden senkrecht wird.

### Spielerzahl

| Spieler | Anpassung \[Startwert\] |
| --- | --- |
| 1 | große Schätze mit Schlitten allein tragbar, langsamer |
| 2 | Grundwerte, so wird balanciert |
| 3 | Beuteziel ×1,3, Lärm wie bei 2 |
| 4 | Beuteziel ×1,6, ein zusätzlicher Traum pro Expedition |

Eine Expedition kann zu zweit begonnen werden, weitere Freunde können bis zum Aufstieg dazukommen.

## 3. Regelwerk

Das Schlafverhalten kommt aus GiantCore und gleicht Sleeping Giant: Unruhe von 0 bis 100, Zyklus, Phasen, Zucken, Aufwachen bei 100. Neu sind die Lärmquellen, das Tragen, Stürze, Träume als Ereignisse und das Mikrofon.

### Lärm

| Quelle | Lärm \[Startwert\] |
| --- | --- |
| Gehen | 0,05 pro Sekunde |
| Rennen | 0,3 pro Sekunde |
| Meißel | 0,6 pro Sekunde |
| Spitzhacke | 1,5 pro Sekunde, dreimal so schnell |
| Kiste hart absetzen | +4 einmalig |
| Sturz eines Spielers | +6 einmalig |
| Hochziehen am Sicherungsseil | 1,0 pro Sekunde |
| Mikrofon, nur bei offenem Ohr | 3,0 pro Sekunde und laute Person |

Zonen verstärken Lärm wie in Sleeping Giant (Ohr ×2,5, Augenbereich ×2,0). Phasen und Ertragsfaktoren bleiben gleich: In unruhigen Phasen wachsen Schätze schneller nach und größere Adern werden sichtbar.

### Träume als Ereignisse

In jeder Traumphase löst GiantCore ein Traumereignis aus. Jedes hat ein Vorzeichen von 4 Sekunden \[Startwert\], das man sehen und hören kann.

| Traum | Vorzeichen | Wirkung |
| --- | --- | --- |
| Essen | Lippen schmatzen | Die Hand fährt zum Mund, wer auf ihr steht, wird mitgenommen |
| Laufen | Zehen zucken | Die Beine bewegen sich, der Aufstieg wird zur Rutschbahn |
| Kratzen | Haut rötet sich an der Abbaustelle | Die Hand kratzt genau dort, Maschinen und Spieler fliegen weg |
| Niesen | Nasenflügel beben | Lose Gegenstände fliegen durch die Luft, auch Beute |
| Decke | Arm tastet | Er zieht ein Tuch über sich, ein Bereich wird dunkel und verdeckt |
| Ohr | Ohrmuschel dreht sich | Das Ohr ist 10 Sekunden offen, das Mikrofon zählt |

### Das Mikrofon

- **Nur im Ohr-Moment:** Außerhalb des Ohr-Traums wird das Mikrofon nie gemessen \[Fest\].
- **Kalibrierung:** Beim ersten Start spricht jeder Spieler einen Satz. Die Schwelle liegt 6 dB \[Startwert\] über seinem normalen Sprechen. Nur wer lauter wird, macht Lärm.
- **Abschaltbar:** Ohne Mikrofon oder ausgeschaltet zählt stattdessen eine Taste „leise sein“, die gehalten werden muss.
- Es wird nur ein Pegelwert übertragen, nie Audio \[Fest\].

### Tragen mit der geführten Kiste

- Große Schätze haben zwei Griffe. Ihre Lage ergibt sich aus den Positionen der beiden Träger: Mittelpunkt, Neigung nach dem Höhenunterschied \[Fest\].
- **Belastung:** Ist der Abstand der Träger größer als 1,5 m oder die Neigung steiler als 35 Grad \[Startwert\], rutscht die Kiste dem tieferen Träger aus den Händen.
- **Tempo:** zu zweit 70 % der Gehgeschwindigkeit, allein mit Schlitten 40 % \[Startwert\].
- **Atemtakt:** Beim Einatmen hebt sich der Brustkorb. Wer dann bergab trägt, rutscht schneller. Das ist gewollt und lernbar.

### Stürze und Sicherungsseil

- Jeder Spieler ist am Knöchel gesichert. Wer fällt, hängt am Seil an der nächsten Kante \[Fest\].
- **Selbst befreien:** 20 Sekunden \[Startwert\], leise.
- **Hochziehen:** Ein anderer Spieler zieht 5 Sekunden, das macht Lärm. Wer Beute trägt, muss sie dafür absetzen.
- Niemand scheidet während einer Expedition aus \[Fest\].

### Aufwachen und Flucht

1. **Das Auge öffnet sich**, 20 Sekunden \[Startwert\] bis er steht. Alle hören den Atem stocken.
2. **Flucht zum Seil:** Wer die Seilwinde erreicht, behält die Beute in seinen Händen. Große Kisten schaffen es nur, wenn beide Träger durchhalten.
3. **Er steht auf:** Wer dann noch oben ist, wird abgeschüttelt, landet im Gestrüpp und verliert, was er trägt. Ausrüstung bleibt erhalten \[Fest\].

Wie in Sleeping Giant gilt: Beute zählt erst, wenn sie abgelassen ist. Verlust tut weh, beendet aber nichts.

### Werkzeuge zur Manipulation

Spieluhr, Glocke und Kissen aus Sleeping Giant gibt es auch hier, mit denselben Werten. Neu ist der Lockvogel: Er macht an einer gewählten Stelle Lärm und lenkt Kratzen und Niesen dorthin.

## 4. Inhalt

Die Demo zeigt Brom mit drei Bereichen, das Release drei Riesen und das Finale. Alle Zahlen sind \[Startwert\].

### Bereiche am Körper

| Bereich | Eigenheit | Demo |
| --- | --- | --- |
| Beine | Aufstieg, bewegen sich beim Lauf-Traum | ja |
| Brustkorb | hebt und senkt sich, breite Fläche, viele Goldsplitter | ja |
| Hand | fährt beim Ess-Traum zum Mund, Ringe an den Fingern | ja |
| Bart | dicht, verlangsamt, versteckte Schätze | nein |
| Gesicht | Ohr, Nase, Augen: wertvoll und gefährlich | nein |
| Herzkammer | nur im Finale | nein |

### Schätze

| Schatz | Wert | Tragen | Fundort |
| --- | --- | --- | --- |
| Goldsplitter | 5 | Tasche, einer | Brustkorb, Beine |
| Kristall | 25 | einer, beide Hände | ab Traumphase |
| Ring | 60 | zwei | Finger der Hand |
| Zahnkrone | 120 | zwei, schwer | Mund, nur offen beim Ess-Traum |
| Bartperle | 40 | einer | Bart |
| Herzstein | Ziel des Finales | zwei, sehr schwer | Herzkammer |

### Ausrüstung

| Gegenstand | Wirkung | Demo |
| --- | --- | --- |
| Leise Sohlen | Gehen und Rennen −50 % Lärm | ja |
| Schlitten | große Schätze allein ziehen, langsam | ja |
| Dämpferdecke | Kiste hart absetzen ohne Lärm | nein |
| Kletterhaken | Abkürzung an steilen Flanken | nein |
| Zweite Seilwinde | näher an der Beute, kostet Aufbauzeit | nein |
| Spieluhr, Glocke, Kissen, Lockvogel | Manipulation des Schlafs | Spieluhr ja |

### Umfang auf einen Blick

| Bestandteil | Demo | Release |
| --- | --- | --- |
| Riesen | 1 (Brom) | 3 und Finale |
| Bereiche | 3 | 5–6 pro Riese |
| Schätze | 3 Arten | 6 Arten |
| Ausrüstung | 3 | 9 |
| Träume | 3 | 6 |
| Spielzeit | 45 Minuten zu zweit | 6–10 Stunden |

Wenig Text: Ausrüstung, Lager, kurze Bemerkungen auf der Abrechnung, Prolog. Geschätzt 2.000 Wörter je Sprache.

## 5. Oberfläche, Grafik und Ton

Die Spieler sehen ihre Figur von hinten, damit Größe des Riesen, Partner und Stürze im Bild sind. Der Riese ist die Hauptfigur, die Spieler sind klein und einfach.

### Kamera und Ansichten

- **Kamera \[Offen E-02\]:** Empfehlung Third Person über die Schulter. Komik und Größenverhältnis sind dann im eigenen Bild sichtbar, nicht nur in Clips anderer. Ego-Perspektive wäre billiger, verschenkt aber genau das.
- **HUD:** fast leer. Beute in der Hand, Seil-Status, Partner-Markierung. Keine Unruhe, keine Phase \[Fest\].
- **Lager:** Ausrüstung, Beuteziel des Riesen, Skizze des Körpers mit markierbarer Route.
- **Abrechnung:** Beute, Ziel, Stürze, „Schreihals“ der Expedition (wer im Ohr-Moment am lautesten war).

### Grafik

- **Riese:** dasselbe Blockbench-Modell wie in Sleeping Giant, aber in Lebensgröße als begehbares Level. Für jede Lage (Rücken, Seite, Bauch) eine statische Kollisionsform. Atem und Zucken bewegen nur das Bild und kleine Teilbereiche, nicht die ganze Kollision (Abschnitt 6).
- **Spieler:** einfache Figuren aus Blockbench mit wenigen Animationen (gehen, klettern, tragen, hängen, fallen), Variation über Hut und Farbe.
- **PS1-Shader** aus Two-behind-the-wheel, Nebel für Größe.
- **Kapsel:** vier winzige Diebe tragen eine Kiste über ein riesiges, halb offenes Auge.

### Ton

- Herzschlag und Atem wie in Sleeping Giant, aus der Nähe lauter und dumpfer, als Rumpeln unter den Füßen.
- Jedes Traum-Vorzeichen hat ein eigenes Geräusch (Schmatzen, Kratzen, Schnauben).
- **Ohr-Moment:** Alle Geräusche werden leiser, man hört nur noch den Atem des Riesen und die eigenen Stimmen. So weiß jeder ohne Anzeige, dass er still sein muss.
- Sprachchat über Steam oder Discord, das Spiel misst nur den Pegel.

### Bedienung

Gamepad zuerst, Maus und Tastatur gleichwertig. Greifen und Tragen auf einer Taste, Klettern automatisch an Kanten, Hochziehen durch Halten. Steam Deck mit Fernspiel (Remote Play Together) prüfen \[Offen E-03\].

## 6. Technik

Der Host rechnet Riesen, Beute und Kisten. Jeder Spieler steuert seine Figur selbst und meldet sie dem Host. Physik gibt es nur für Figuren und lose Beute, der Riese und die getragenen Kisten sind geführt.

### Netzwerk

| Was | Wer rechnet | Rate \[Startwert\] |
| --- | --- | --- |
| Schlaf, Träume, Aufwachen (GiantCore) | Host | Zustand 10 Hz, Ereignisse sofort |
| Lage und Pose des Riesen | Host wählt, alle spielen dieselbe vorbereitete Bewegung mit Zeitstempel ab | bei Änderung |
| Eigene Figur | der Spieler selbst, Host prüft Plausibilität | 20 Hz |
| Getragene Kiste | Host aus den Griffpositionen | 20 Hz, Spieler sagen voraus |
| Lose Beute und Stürze | Host | 15 Hz |
| Mikrofonpegel | jeder Spieler misst lokal | nur im Ohr-Moment, 10 Hz |

- **Transport:** Steam-Netzwerk mit Lobby und Einladung. Lobby-Code aus You-are-not-allowed übernehmen, wenn er passt (Annahme, vor Phase T prüfen).
- **Latenz-Ziel:** spielbar bis 150 ms und 2 % Paketverlust \[Startwert\]. Ein Latenz-Simulator ist Teil der Tests.
- **Host verlässt das Spiel:** Die Expedition endet, Beute bis dahin bleibt gesichert. Keine Host-Übergabe im ersten Release.

### Der Riese als Level

- **Statische Kollision pro Lage:** Rücken, Seite, Bauch. Umdrehen ist ein Wechsel der Kollisionsform während einer 3-Sekunden-Überblendung mit Kamerakippen, Staub und geänderter Schwerkraftrichtung \[Fest\].
- **Atem:** bewegt nur das Bild und die Spieler als Plattform-Versatz (Brustkorb hebt alle Figuren darauf um bis zu 0,4 m), nicht die Kollision.
- **Träume:** Hand, Beine und Kopf sind eigene bewegliche Plattformen mit vorbereiteten Pfaden. Wer darauf steht, wird mitgenommen.

### Die geführte Kiste

```csharp
// enginefrei, im Kern testbar
public sealed record Grip(Vector3 Position, bool Holding);
public sealed record CrateState(Vector3 Center, float Tilt, CrateStatus Status);
CrateState Carry(CrateDefinition def, Grip a, Grip b, float slope, float dt);
// Status: Carried, Slipping(toward lower grip), Dropped
```

Die Kiste folgt dem Mittelpunkt der Griffe mit Glättung. Überschreiten Abstand oder Neigung die Grenzen aus Abschnitt 3, rutscht sie. Fallengelassene Kisten werden zu loser Beute mit einfacher Physik.

### Projektstruktur

```
steal-from-the-giant/
├─ giant-core/            GiantCore als Paket aus Sleeping Giant (nicht kopieren)
├─ core/                  StealFromTheGiant.Core, enginefrei
│  ├─ Expedition/         ExpeditionState, Engine, Command, Event, Outcome
│  ├─ Loot/               Treasure, Crate, Carry, Storage, Quota
│  ├─ Players/            PlayerNoise, Rope, Fall, MicLevel
│  ├─ Dreams/             DreamEvent, Omen, MovingPart
│  └─ Meta/               Camp, Gear, Profile
├─ game/
│  ├─ data/               giants/*.json, treasures.json, gear.json, dreams.json, balance.json
│  ├─ scenes/             Camp.tscn, Giant_Brom.tscn, Player.tscn
│  └─ src/                Net, Lobby, PlayerController, GiantView, CrateView, Rope, Mic, Audio
├─ tests/                 Core.Tests, Net.Tests (Latenz-Simulator)
└─ tools/Simulation/      Lärm-Simulation mit Bot-Spielern
```

**GiantCore teilen \[Offen E-04\]:** Empfehlung als lokales NuGet-Paket oder Git-Submodul aus Sleeping Giant. Änderungen am Schlafverhalten passieren nur dort.

### Verbindliche Regeln für den Code \[Fest\]

1. Spielregeln liegen im Kern ohne Godot, Netzwerk und Ansicht nur in `game/`.
2. Zufall nur über `StableHash` mit Startwert der Expedition, damit Host und Tests dasselbe Ergebnis haben.
3. Alle Zahlen aus den Daten.
4. Kein Audio übertragen, nur Pegel.
5. Clients rechnen nie Beute oder Schlaf, sie zeigen nur, was der Host meldet.

### Pflichttests

- Geführte Kiste: Rutschen bei zu großem Abstand und zu steiler Neigung, nie sonst.
- Sturz: Ein Spieler am Seil kann sich in 20 Sekunden befreien oder in 5 Sekunden hochgezogen werden.
- Mikrofon zählt nur während des Ohr-Traums.
- Beute zählt erst nach dem Ablassen.
- Netz: Bei 150 ms und 2 % Verlust bleibt eine getragene Kiste für beide Spieler innerhalb von 0,2 m deckungsgleich.
- GiantCore liefert mit gleichem Startwert und gleichem Lärm dieselben Ereignisse wie in Sleeping Giant.

## 7. Umsetzung

Zuerst kommt ein Technik-Test über echtes Internet, sonst nichts. Erst wenn die Kiste zu zweit stabil läuft, wird gebaut. Bis zum Release rechnet die externe Prüfung mit 8 bis 14 Monaten.

| Phase | Inhalt | Dauer | Ende, wenn |
| --- | --- | --- | --- |
| T Technik-Test | Kapsel als Riese mit Atem und einem Umdrehen, eine Kiste für zwei, Seilwinde, Sicherungsseil, Mikrofonpegel. Zwei Rechner über echtes Internet. | 1 Woche | Technik-Test bestanden |
| 1 Spielprototyp | Brom als graues Level, Träume Hand und Ohr, GiantCore angebunden, 3 Schätze | 2 Wochen | Spieltest bestanden |
| 2 Spielbarer Ausschnitt | Brom fertig, Lager, Beuteziel, 3 Träume, Grafik und Ton, Steam-Lobby | 6–8 Wochen | Clip-Test bestanden, Steam-Seite live |
| 3 Demo | Polieren, Friends Pass oder kostenlose Mitspieler-Fassung, Steam Deck | 3–4 Wochen | Demo live |
| 4 Release | Ilse, Orm, Finale, 6 Träume, 9 Ausrüstungen | 4–7 Monate | Release |

### Tests und Abbruchkriterien

**Technik-Test (Phase T):** zwei Rechner an verschiedenen Orten, künstlich 150 ms und 2 % Verlust.

- **Bestanden, wenn:** die gemeinsam getragene Kiste für beide gleich aussieht, beim Umdrehen niemand durch den Boden fällt und Hochziehen am Seil zuverlässig funktioniert.
- **Abbruch, wenn:** die Kiste nach einer Woche nicht stabil läuft. Dann wird das Tragen vereinfacht (Kiste auf Rollen, einer zieht) oder das Projekt ruht.

**Spieltest (Ende Phase 1):** 3 Runden zu zweit und zu viert, mindestens zwei Fremde.

- **Bestanden, wenn:** nach einem Umdrehen oder Traum ungefragt gelacht wird, jemand sofort „noch eine“ sagt, Spieler gemeinsame Rettungen improvisieren und beim Zuschauen ein Clip-Moment entsteht.
- **Abbruch, wenn:** die Spieler vor allem gegen die Steuerung kämpfen oder die Runden ohne Lachen enden.

**Clip-Test (Ende Phase 2):** 10 Aufnahmen von Testrunden. Bestanden, wenn mindestens 5 einen Moment enthalten, der als 15-Sekunden-Clip ohne Erklärung funktioniert.

### Erster Auftrag an Claude Code (erst nach Freigabe)

```
Baue im Repository steal-from-the-giant den Technik-Test aus Abschnitt 7 des Entwicklungskonzepts
(docs/konzept.md). Kein Spielinhalt, nur Technik.

1. Godot-Szene mit einem kapselförmigen "Riesen" in zwei Lagen (Rücken, Seite) als statische Kollision.
   Atem als Plattform-Versatz, Umdrehen als 3-s-Überblendung mit Schwerkraftwechsel.
2. Zwei Spielerfiguren über das Steam-Netzwerk (Lobby-Code aus you-are-not-allowed prüfen und übernehmen).
3. Eine Kiste mit zwei Griffen nach Abschnitt 6 (Carry im enginefreien Kern mit Tests).
4. Sicherungsseil mit Hängen, Selbstbefreiung und Hochziehen.
5. Mikrofonpegel lokal messen, nur den Wert übertragen, Kalibrierung mit einem Satz.
6. Latenz-Simulator (150 ms, 2 % Verlust) als Schalter.

Zum Schluss: Bericht, was stabil läuft und was nicht, mit Messwerten zur Abweichung der Kiste.
```

## 8. Markt und Vermarktung

Freundes-Koop mit Physik-Komik ist gefragt und dicht besetzt. Steal from the Giant grenzt sich über den Riesen als bewegtes Level und das Erbe von Sleeping Giant ab. Stand der Angaben: 18.12.2026, Zahlen der Vergleichsspiele nicht geprüft.

| Titel | Überschneidung |
| --- | --- |
| [R.E.P.O.](https://store.steampowered.com/app/3241660/REPO/) | Beute mit Physik tragen, Kommunikation, Extraktion |
| [PEAK](https://store.steampowered.com/app/3527290/PEAK/) | gemeinsames Klettern, Abstürze, gegenseitige Rettung, Multiplayer unter Freunden |
| Lethal Company | Gier, Risiko, Rücktransport, Flucht |
| [The Wandering Village](https://store.steampowered.com/app/1121640/The_Wandering_Village/) | lebendes Wesen als Spielwelt |
| [SCRAP THE GIANT](https://store.steampowered.com/app/5231510) | Februar 2027, bis 20 Spieler zerlegen einen leblosen Roboter, kein Aufwachen. Thema nah, Kern anders. |

- **Freundes-Koop:** gilt laut [How To Market A Game](https://howtomarketagame.com/?p=6596) als hungrig. Spitzentitel verlieren in 3 bis 9 Monaten viel Anteil ihrer Vergleichsgruppe, eine allgemeine Lebensdauer folgt daraus nicht.
- **Mindestspielerzahl:** Zu zweit ist die Hürde gering. Öffentliche Spielersuche ist nicht nötig.
- **Pakete:** Steam erstellt keine neuen Pakete mit mehreren Kopien ([Steamworks](https://partner.steamgames.com/doc/store/application/packages)). Stattdessen Friends Pass oder kostenlose Mitspieler-Fassung, Umsetzung in Steamworks prüfen \[Offen E-05\].

### Positionierung

- **Tags:** Co-op, Online Co-Op, Physics, Funny, Extraction, Climbing.
- **Pitch:** „Vier Diebe, ein schlafender Riese, eine schwere Kiste. Wer schreit, weckt ihn.“
- **Verbindung zu Sleeping Giant:** gleicher Riese, gleiche Welt. Wer Sleeping Giant kennt, erkennt Brom, Ilse und Orm wieder. Die Steam-Seite verweist auf das erste Spiel.

### Plan

1. Clips aus den Testrunden ab Phase 2, je 15 Sekunden: Umdrehen, Ess-Traum, Ohr-Moment.
2. Steam-Seite mit Demo zum nächsten passenden Next Fest.
3. Streamer-Gruppen gezielt mit Schlüsseln für zwei bis vier Personen ansprechen.
4. Community von Sleeping Giant früh einladen.

## 9. Risiken und offene Entscheidungen

Das größte Risiko ist die Technik: Netzwerk, bewegter Boden und gemeinsames Tragen hängen voneinander ab. Deshalb gibt es den Technik-Test vor allem anderen und die Voraussetzung, dass Sleeping Giant zuerst trägt.

| Risiko | Gegenmaßnahme | Prüfung |
| --- | --- | --- |
| Gemeinsam getragene Kiste läuft im Netz nicht stabil | geführte Kiste ohne Physik, Host rechnet, Spieler sagen voraus. Rückfall: Kiste auf Rollen. | Technik-Test |
| Umdrehen lässt Spieler durch den Boden fallen | statische Kollision pro Lage, Überblendung mit Sicherung aller Figuren | Technik-Test |
| Mikrofon bestraft Reden und Lachen | nur im Ohr-Moment, kalibriert, abschaltbar | Spieltest |
| Abgestürzte Spieler langweilen sich | Sicherungsseil, Selbstbefreiung, Rettung als eigenes Ereignis | Spieltest |
| Zu nah an R.E.P.O. oder PEAK | Riese als Level und Träume als Kern, Verbindung zu Sleeping Giant | Clip-Test, Fragen nach Vergleichsspielen |
| Umfang und Dauer (8 bis 14 Monate) | Voraussetzung Sleeping Giant, kleine Demo zuerst | Freigabe vor Phase T |

### Offene Entscheidungen

| Nr. | Frage | Empfehlung |
| --- | --- | --- |
| E-01 | Endgültiger Titel | kein „Giant“, wenn SCRAP THE GIANT bis dahin bekannt ist. Mit dem Titel von Sleeping Giant abstimmen. |
| E-02 | Third Person oder Ego-Perspektive | Third Person über die Schulter |
| E-03 | Steam Remote Play Together | prüfen, wäre eine billige Couch-Option |
| E-04 | GiantCore als Paket oder Submodul | lokales NuGet-Paket aus Sleeping Giant |
| E-05 | Friends Pass oder kostenlose Mitspieler-Fassung | nach Prüfung der Steamworks-Möglichkeiten |
| E-06 | Host-Übergabe, wenn der Host geht | nicht im ersten Release |
| E-07 | Projekt starten | erst nach Erfolg von Sleeping Giant und bestandenem Technik-Test |
