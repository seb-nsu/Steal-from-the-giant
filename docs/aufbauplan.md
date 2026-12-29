# Aufbauplan

Stand 29.12.2026. Übersetzt das [Entwicklungskonzept](konzept.md) in Module, Datenfluss und Reihenfolge. Regeln und Zahlen stehen im Konzept und werden hier nicht wiederholt. Es gibt noch keinen Spielcode.

**Annahme** heißt: nicht im Konzept festgelegt, von Claude gewählt, bis Sebastian etwas anderes sagt. Offene Fragen tragen Nummern (A-01 und folgende), die Entscheidungen E-01 bis E-07 stehen im Konzept, Abschnitt 9.

## 1. Voraussetzung

Laut Konzept beginnt der Bau erst, wenn Sleeping Giant im Test und am Markt trägt (E-07) und der Technik-Test bestanden ist. Dieser Plan ist keine Freigabe. Ob der Technik-Test selbst schon vorher laufen darf, ist offen (A-01).

## 2. Module

```
steal-from-the-giant/
├─ extern/sleeping-giant/  fester Stand von Sleeping Giant, daraus nur giant-core/ (A-02)
├─ core/                   StealFromTheGiant.Core, ohne Godot
├─ game/                   Godot-Projekt, project.godot liegt hier
│  ├─ data/                alle Zahlen als JSON
│  ├─ locale/texts.csv     alle Texte, Deutsch und Englisch
│  ├─ scenes/  src/
├─ tests/                  StealFromTheGiant.Core.Tests, StealFromTheGiant.Net.Tests (xUnit, ohne Godot)
├─ tools/                  alles_pruefen.py, Simulation (Lärm mit Bots), ci/
├─ licenses/               Lizenztexte und liste.csv
└─ docs/
```

Erlaubte Abhängigkeiten: `game` → `core` → `GiantCore`. `tests` und `tools` dürfen `core` und `GiantCore` benutzen. Nichts zeigt in die Gegenrichtung.

| Modul in `core/` | Aufgabe | Eingang | Ausgang |
| --- | --- | --- | --- |
| `Expedition` | führt einen Schritt aus, hält den Gesamtzustand, Ende und Ausgang | Befehle und Meldungen der Spieler | neuer Zustand, Ereignisse |
| `Players` | Lärm je Spieler, Sturz, Sicherungsseil, Auswertung des Mikrofonpegels | Lage, Gangart, Pegel | Lärmquellen je Zone, einmaliger Lärm |
| `Dreams` | wählt die Traumart, führt Vorzeichen und bewegte Körperteile | Ereignisse aus GiantCore | Traumereignis, Lage der Plattformen |
| `Loot` | Schätze, geführte Kiste, Ablassen, Beuteziel | Griffe, Ablageort | Kistenlage, gesicherte Beute |
| `Meta` | Lager, Ausrüstung, Profil | Abrechnung | Ausstattung der nächsten Expedition |
| `Net` | Nachrichten, Transport-Schnittstelle, Vorhersage, künstliche Latenz | Bytes | Nachrichten |
| `GameData` | liest und prüft `game/data/` | JSON | Definitionen, Fehler bei unsinnigen Werten |

**Annahme:** `Net` liegt zum Teil im Kern. Das Konzept nennt es nur unter `game/src`. Die Netztests mit Latenz sollen aber ohne Godot laufen, und so machen es auch You are not allowed und Two behind the wheel. In `game/src/Net` bleibt nur, was Steam oder Godot braucht.

| Modul in `game/src/` | Aufgabe |
| --- | --- |
| `Net`, `Lobby` | Steam-Transport, Lobby, Einladung |
| `Player` | Steuerung der eigenen Figur, Kamera, Anzeige der anderen |
| `Giant` | Kollision je Lage, Atem als Plattform-Versatz, bewegte Teile, Überblendung beim Umdrehen |
| `Crate`, `Rope` | Anzeige und Vorhersage von Kiste und Seil |
| `Mic` | misst den Pegel lokal, Kalibrierung, Ersatztaste |
| `Audio`, `Ui` | Ton, HUD, Lager, Abrechnung |

`Vector3` im Kern ist `System.Numerics.Vector3`, nie der Typ aus Godot.

## 3. Datenfluss

```mermaid
flowchart LR
  subgraph Mitspieler
    E[Eingabe, eigene Figur] --> M[Meldung: Lage, Griffe, Befehle]
    P[Mikrofon, nur Pegel] --> M
    Z[Anzeige und Vorhersage]
  end
  subgraph Host
    H[Meldungen prüfen] --> L[Lärm je Zone]
    L --> G[GiantCore: Schlaf]
    G --> T[Träume, Körperteile]
    T --> B[Beute, Seil, Ziel]
    K[Kiste aus den Griffen]
    H --> K
    K --> B
    B --> S[Zustand und Ereignisse]
  end
  M --> H
  S --> Z
```

Ein Kernschritt auf dem Host, zehnmal je Sekunde wie in GiantCore:

1. Meldungen der Spieler einsammeln und auf Plausibilität prüfen.
2. Dauerlärm als `NoiseSource` je Zone sammeln, mit `ZoneAmplifier` verstärken. Einmaliger Lärm wird im Kern mit dem Zonenfaktor verrechnet und geht als `Push` hinein (siehe Abschnitt 5).
3. `Giant.Advance` aufrufen.
4. Aus den Ereignissen Traumart, bewegte Teile und Aufwachen ableiten.
5. Seile, Beute und Beuteziel fortschreiben.
6. Zustand und Ereignisse verschicken.

Zwei Dinge laufen schneller als der Kernschritt: Die Kiste rechnet der Host mit 20 Hz aus den Griffen, lose Beute bewegt die Physik von Godot auf dem Host. Der Kern erfährt davon nur Ergebnisse, etwa „hart abgesetzt in Zone Hand“. So bleibt eine Expedition aus Startwert und Liste der Meldungen im Kern wiederholbar, auch wenn die Physik es nicht ist.

Wer etwas entscheidet:

- **Host:** Schlaf, Träume, Beute, Kiste, Stürze, Ende.
- **Jeder Spieler:** eigene Bewegung, eigener Mikrofonpegel. Sonst nichts.
- **Ohr-Moment:** Er beginnt bei jedem Spieler wegen der Laufzeit etwas später. Der Pegel trägt deshalb den Schritt, in dem er gemessen wurde, und der Host wertet nur Werte im Zeitfenster (Annahme).

## 4. Was aus den anderen Spielen übernommen wird

Alle drei Repositories gehören Sebastian und haben keine Lizenzdatei. Gelesen am 29.12.2026, nichts davon ausgeführt.

### Aus Sleeping Giant (Commit `4f395dc`)

| Teil | Übernahme | Bemerkung |
| --- | --- | --- |
| `giant-core/` | unverändert, per festem Stand | Schlaf, Phasen, Traumstöße, Zucken, Hand, Umdrehen, Atem, Aufwachen, `StableHash`, feste Schrittweite. Kennt keine Maschinen, kein Gold und keine Spielerzahl |
| `game/data/giants/*.json` | als Ausgangspunkt, eigene Dateien | Zonen, Zeiten und Lärm sind hier anders |
| Modelle Brom, Ilse, Orm | Vorlage | dort 1024 × 512 Textur für die Ansicht aus der Ferne. Ob das in Lebensgröße reicht, ist nicht geprüft. Kollision je Lage entsteht neu |
| Ton und Musik | auswählen | Herkunft und Lizenzen aus `licenses/` und `docs/ki-protokoll.csv` mitnehmen |
| Glocke, Spieluhr, Kissen | nur Werte und Idee | stecken in `core/` und `game/data/`, **nicht** in GiantCore. Wirken über `Push` und `RestOffset` |
| Aufbau von CI und `tools/alles_pruefen.py` | Muster | mit den Schutzregeln aus Abschnitt 6 |
| Steuerung, Ansicht, Wirtschaft, Werkstatt | nein | so auch in dessen Konzept, Abschnitt „Verhältnis zu Steal from the Giant“ |

### Aus You are not allowed (Commit `24ba7ba`)

| Teil | Befund |
| --- | --- |
| `game/src/Net/SteamLobby.cs`, `SteamTransport.cs`, `SteamService.cs` | passt als Vorlage: Freundes-Lobby, Einladung, Steam-Relay, nur Mitglieder dürfen senden. Anzupassen: 8 Plätze auf 4, Spielkennung, eigene Protokollversion |
| `core/Net/INetTransport.cs`, `LoopbackNetwork.cs` | passt für mehr als zwei Spieler. Simuliert Verlust, aber keine Latenz |
| `core/Voice/VoiceGate.cs` | die Berechnung des Pegels aus PCM-Daten ist brauchbar. Sprache selbst wird hier nie übertragen |
| Nachrichten als JSON | nicht übernehmen, für 20 Meldungen je Sekunde zu groß (Annahme, nicht gemessen) |

### Aus Two behind the wheel (Commit `4ffbf14`)

| Teil | Befund |
| --- | --- |
| `LatencyTransport` in `core/Net/INetTransport.cs` | künstliche Latenz, Schwankung und Verlust, genau das braucht der Technik-Test. Nur für zwei Spieler gebaut |
| `ClientPrediction.cs`, `ByteIo.cs`, `NetStats.cs` | Muster für Vorhersage, knappe Nachrichten und Messwerte |
| `game/shaders/ps1*` | PS1-Look. Sleeping Giant hat daraus eine neuere eigene Fassung, zuerst dort nachsehen |

Übernommener Code bekommt einen Kommentar mit Herkunft und Commit.

## 5. Wo Konzept und Stand von Sleeping Giant auseinanderlaufen

Das Konzept ist vom 18.12.2026, Sleeping Giant ist seitdem weitergewachsen. Leitplanke 6 („unverändert aus GiantCore“) hält, wenn diese Punkte im eigenen Kern oder in eigenen Daten gelöst werden:

| Thema | Konzept | GiantCore heute | Vorschlag |
| --- | --- | --- | --- |
| Traumarten | GiantCore löst Essen, Laufen, Kratzen usw. aus | kennt nur einen Traumstoß mit Stärke, keine Art | `Dreams` wählt die Art beim Vorzeichen über `StableHash` |
| Wann geträumt wird | in jeder Traumphase | zufällig in jeder Schlafphase | A-03 |
| Vorzeichen | 4 Sekunden | 1,5 Sekunden, steht in den Daten | eigener Wert in eigenen Riesendateien |
| Aufstehen | 20 Sekunden | 12 Sekunden, steht in den Daten | ebenso |
| Hand | fährt beim Ess-Traum zum Mund | schließt sich ab Unruhe 65, abschaltbar | zuerst abschalten, sonst wirken zwei Regeln auf dieselbe Hand |
| Lagen | Rücken, Seite, Bauch | zwei Zustände: vorn oder hinten | reicht, solange kein einzelner Riese alle drei nutzt: Ilse liegt immer auf der Seite, Orm wechselt Rücken und Bauch |
| Zonenfaktoren | Ohr ×2,5, Augen ×2,0 | Ohr 1,4 bei einem Grundwert von 0,667, also rund ×2,1. Keine Augenzone | eigene Zonen und Faktoren |
| Einmaliger Lärm (Sturz +6) | ja | `Push` wirkt ohne Zonenfaktor | Faktor vorher im Kern anwenden |
| Vierter Spieler | ein zusätzlicher Traum | kein Eingang, der einen Traum auslöst | A-04 |

**Die Lärmzahlen müssen neu simuliert werden.** Sleeping Giant hat Schlaf und Lärm um das 1,5-Fache gestreckt. Bei Broms heutigem Zug zur Ruhe (0,0667) hebt Dauerlärm die Unruhe langfristig um Lärm ÷ 0,0667: Rennen (0,3) um 4,5, zwei Spitzhacken (3,0) um 45. Eine laute Person im Ohr-Moment (3,0 über 10 Sekunden) hebt sie um rund 22, mit dem Ohr-Faktor 2,5 um rund 55. Damit könnte ein einziger Lacher den Riesen wecken (A-05). Das ist überschlagen, nicht simuliert.

## 6. Grundschutz ab der ersten CI

Das Repository ist öffentlich. Die erste CI kommt deshalb nur zusammen mit diesen vier Punkten, im selben PR:

1. **Feste Actions:** jede Action mit vollem Commit, Version als Kommentar.
2. **`permissions`:** `contents: read` für den ganzen Workflow, mehr nur je Job und begründet. Kein `pull_request_target`.
3. **Dependabot:** für Actions sofort, für NuGet ab der ersten `.csproj`. Kein automatischer Merge.
4. **Gitleaks:** ganze Historie bei jedem PR und jedem Push auf `main`, ein Fund blockiert.

Vorlagen mit geprüften Commits, die Einstellungen auf GitHub und der Lizenzvorschlag stehen in `docs/grundschutz.md` und `docs/lizenz-vorschlag.md` (eigener PR). Die CI-Dateien der anderen Spiele taugen hier nur als Muster für die Schritte: Sie nutzen Tags wie `@v4`, und in den meisten fehlt `permissions`.

Dazu kommen aus dem Muster der anderen Spiele: Bauen ohne Warnungen, xUnit, mindestens 85 % Abdeckung des Kerns, Godot-Ladetest ohne Fenster.

## 7. Reihenfolge

| Schritt | Inhalt | Fertig, wenn |
| --- | --- | --- |
| 0 Freigabe | A-01, A-02 und die Lizenz entschieden | Sebastian hat Ja gesagt |
| 1 Gerüst | leere Projekte, `.godot-version`, `.gitignore`, `.gitattributes`, CI mit Abschnitt 6, GiantCore angebunden | CI grün, ein Test ruft `Giant.Advance` auf |
| 2 Kern für den Technik-Test | Kiste, Seil, Mikrofonregel, Netz mit künstlicher Latenz | Pflichttests aus dem Konzept grün |
| 3 Technik-Test (Phase T) | Kapsel-Riese in Godot, Steam, zwei Rechner über echtes Internet | Kriterien aus Konzept, Abschnitt 7 |
| 4 danach | Phasen 1 bis 4 laut Konzept | |

Schritt 1 steht nicht als eigene Phase im Konzept (Annahme).

Zum Pflichttest „gleiche Ereignisse wie in Sleeping Giant“: Er läuft mit dessen Riesendatei, nicht mit der eigenen, sonst vergleicht er verschiedene Zahlen.

## 8. Offene Fragen

| Nr. | Frage | Empfehlung |
| --- | --- | --- |
| A-01 | Darf der Technik-Test laufen, bevor Sleeping Giant sich am Markt bewährt hat? | ja, als einziger Teil. Er dauert eine Woche und klärt das größte Risiko. Alles danach wartet auf E-07 |
| A-02 | GiantCore als Submodul oder NuGet-Paket? (E-04) | Submodul mit festem Commit. Das Konzept empfiehlt ein lokales Paket, das liegt aber nur auf dem PC: CI und Cloud kämen nicht heran, und GiantCore hat noch keine Versionsnummer. Nachteil: Das Submodul zieht das ganze Spiel mit |
| A-03 | Träumt der Riese nur in der Traumphase oder immer? | Traumereignisse erst ab der Traumphase, davor nur ein Seufzer. So bleibt der Anfang ruhig und man lernt die Vorzeichen |
| A-04 | Woher kommt der zusätzliche Traum bei vier Spielern? | der eigene Kern plant ihn zu einem festen Zeitpunkt aus dem Startwert, ohne Unruhe. GiantCore bleibt unberührt |
| A-05 | Gilt der Ohr-Faktor auch für das Mikrofon? | nein, 3,0 pro Sekunde gilt schon für das offene Ohr |
| A-06 | .NET-Version | .NET 10 wie Sleeping Giant. Die Steam-Anbindung aus You are not allowed läuft dort noch mit .NET 8, vor Schritt 3 prüfen |

Aus dem Konzept weiter offen: E-01 Titel, E-02 Kamera, E-03 Remote Play Together, E-05 Friends Pass, E-06 Host-Übergabe, E-07 Projektstart. Es gelten die Empfehlungen dort.
