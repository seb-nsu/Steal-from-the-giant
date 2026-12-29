# Hinweise für Claude

Steal from the Giant (Arbeitstitel) ist ein Online-Koop mit Physik-Komik für 1 bis 4 Spieler, ausgelegt auf zwei (Godot 4.7.2 .NET, C#).
Antworten auf Deutsch, schlicht und praxisnah.

**Stand: Konzeptphase, noch kein Code.** Spielcode erst nach Sebastians Freigabe (`docs/konzept.md`, Voraussetzung in Abschnitt 1 und E-07).

Allgemeine Regeln für alle Spiele (Kosten, Freigaben, Ablage auf dem Spiele-PC, Umgang mit `werkzeuge`) stehen in
`E:\Claude\Spiele-Basis\CLAUDE.md`. Liegt das Repo unter `Spiele-Basis\projekte`, lädt Claude Code sie automatisch;
sonst zu Beginn lesen. In Cloud-Sitzungen gibt es sie nicht, dort gilt mindestens: KI-Kosten vorher schätzen und
eine Grenze nennen; Push, Löschen und Bezahlen nur nach wörtlicher Freigabe.

## Vor jeder Arbeit lesen

- `docs/konzept.md`: Regeln, Startwerte, Phasen. Die Code-Regeln stehen in Abschnitt 6 („Verbindliche Regeln für den Code“), offene Entscheidungen E-01 bis E-07 in Abschnitt 9.
- `docs/aufbauplan.md`: Module, Datenfluss, Übernahme aus Sleeping Giant, offene Fragen A-01 bis A-06.
- `docs/entscheidungen.md`: entsteht mit der ersten Entscheidung nach dem Konzept. Weicht es vom Konzept ab, gilt es.

## Aufbau (geplant, Einzelheiten im Aufbauplan)

- `core/`: alle Regeln, ohne Godot. `game/`: Godot-Projekt (`project.godot` liegt hier, nicht in der Wurzel), zeigt an und verbindet mit Steam.
- `game/data/`: alle Zahlen zum Ausbalancieren. `game/locale/texts.csv`: alle Texte, Deutsch und Englisch.
- `tests/`: xUnit, laufen ohne Godot. `tools/`: Prüfungen und Simulation.
- Das Schlafverhalten kommt aus GiantCore im Repo Sleeping-Giant. Hier nie ändern oder kopieren, Änderungen gehören dorthin.

## Feste Regeln

- Der Host rechnet Schlaf, Träume, Beute und Kiste. Mitspieler melden nur ihre Figur und ihren Mikrofonpegel.
- Vom Mikrofon wird nie Audio übertragen, nur ein Pegelwert, und nur im Ohr-Moment gemessen.
- Zufall nur über `StableHash`, nie über `System.Random` oder `GetHashCode()`.
- Unruhe und Schlafphase nie anzeigen.
- Tests nicht abschwächen, um sie grün zu bekommen. Jede Fehlerbehebung bekommt einen Test, der vorher rot war.

## Arbeitsweise im Repo

- Das Repo ist öffentlich: keine Schlüssel, keine persönlichen Daten, nichts aus privaten Projekten in Code, Commits und PRs.
- Branch und Pull Request für Änderungen, nicht direkt auf `main`. Merge, Tag und Release macht Sebastian.
- Fremde Repositories nur lesen, nichts daraus ausführen. Gedanken neu schreiben, Quelle mit Commit und Lizenz nennen.
- Die erste CI kommt nur zusammen mit festen Actions, `permissions`, Dependabot und Gitleaks (Aufbauplan, Abschnitt 6).
- Unklares als Annahme kennzeichnen. In PRs sagen, was nicht echt getestet wurde.
- Bau- und Prüfbefehle gibt es noch nicht. Mit dem Gerüst hier eintragen, nach dem Muster der anderen Spiele
  (`tools/alles_pruefen.py`, Bauen mit `-warnaserror`, `dotnet test`).
- Zeilenenden LF, Dateien UTF-8.
- Lizenzen: Jede Schrift und jedes Addon, das im Export steckt, mit Lizenztext nach `licenses/` und in
  `licenses/liste.csv`.
