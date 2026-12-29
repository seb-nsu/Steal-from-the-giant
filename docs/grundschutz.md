# Grundschutz

Stand 29.12.2026. Das Repository ist öffentlich und enthält noch keinen Code und keine CI. Dieses Dokument legt fest, was **mit der ersten CI zusammen** kommt, nicht danach. Die Vorlagen unten sind noch nicht aktiv, sie liegen absichtlich nicht unter `.github/`.

## Vier Regeln ab der ersten CI

1. **Feste Actions.** Jede Action steht mit vollem Commit (40 Zeichen) im Workflow, die Version als Kommentar in derselben Zeile. Tags wie `@v7` lassen sich nachträglich verschieben, ein Commit nicht. Nur Actions von `actions/` ohne Rückfrage, jede andere gibt Sebastian einzeln frei.
2. **`permissions` so klein wie möglich.** Oben im Workflow steht `contents: read`. Braucht ein Job mehr, bekommt nur dieser Job es, mit Begründung im Kommentar. Kein `pull_request_target`. Werte aus PR-Titel, Branchnamen oder Kommentaren kommen nur über `env:` in ein Skript, nie direkt über `${{ … }}`.
3. **Dependabot** für Actions ab dem ersten Workflow, für NuGet ab der ersten `.csproj`. Updates kommen als PR und werden nie automatisch gemergt.
4. **Gitleaks** prüft bei jedem PR und jedem Push auf `main` die ganze Historie. Ein Fund blockiert. Ein echter Fund heißt: Schlüssel zuerst sperren, dann aufräumen. Löschen allein reicht in einem öffentlichen Repository nicht.

## Vorlage: `.github/workflows/ci.yml` (Schutzteil)

Die Jobs für Kern und Godot kommen aus dem Aufbauplan dazu.

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  geheimnisse:
    name: Gitleaks
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    env:
      GITLEAKS_VERSION: "8.30.1"
      GITLEAKS_SHA256: "551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb"
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          fetch-depth: 0
          persist-credentials: false
      - name: Gitleaks laden und Prüfsumme vergleichen
        run: |
          curl -fsSL -o "$RUNNER_TEMP/gitleaks.tar.gz" "https://github.com/gitleaks/gitleaks/releases/download/v${GITLEAKS_VERSION}/gitleaks_${GITLEAKS_VERSION}_linux_x64.tar.gz"
          echo "${GITLEAKS_SHA256}  $RUNNER_TEMP/gitleaks.tar.gz" | sha256sum --check --strict
          tar -xzf "$RUNNER_TEMP/gitleaks.tar.gz" -C "$RUNNER_TEMP" gitleaks
      - name: Ganze Historie prüfen
        run: |
          "$RUNNER_TEMP/gitleaks" git --redact --no-banner .
```

### Feste Stände der übrigen Actions

Am 29.12.2026 aus den Tags der Original-Repositories gelesen. Beim Anlegen der CI noch einmal prüfen.

| Action | Version | Commit |
| --- | --- | --- |
| `actions/checkout` | v7.0.1 | `3d3c42e5aac5ba805825da76410c181273ba90b1` |
| `actions/setup-dotnet` | v6.1.0 | `0f4a354dd5547a28c70b7853dbd95d5b67886e73` |
| `actions/cache` | v6.1.0 | `55cc8345863c7cc4c66a329aec7e433d2d1c52a9` |
| `actions/upload-artifact` | v7.0.2 | `cf430e030ddbb5b0abf93d22962f4752f3646cd9` |

Godot lädt die CI ebenfalls als Datei. Auch dafür gilt: Version aus `.godot-version`, Prüfsumme fest im Repository.

### Warum das Programm und nicht `gitleaks-action`

Das Programm Gitleaks steht unter MIT (v8.30.1). Die fertige Action hat eine eigene Endnutzerlizenz (`gitleaks-action` v3.0.0, `LICENSE.txt`). Sie ist für persönliche Konten ohne Schlüssel nutzbar, für Organisationen nicht. Mit dem Programm bleibt es bei `contents: read`, und ein Umzug in eine Organisation ändert nichts. Nachteil: Dependabot hebt diese Version nicht an, das geschieht von Hand zusammen mit der Prüfsumme.

## Vorlage: `.github/dependabot.yml`

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: "/"
    schedule:
      interval: weekly
    cooldown:
      default-days: 7
  # erst mit der ersten .csproj einschalten
  - package-ecosystem: nuget
    directories:
      - "/core"
      - "/game"
      - "/tests/*"
      - "/tools/*"
    schedule:
      interval: weekly
    cooldown:
      default-days: 7
```

Die sieben Tage Wartezeit sind ein Vorschlag: Eine manipulierte neue Version fällt oft in den ersten Tagen auf. Sicherheitsupdates warten nicht. Kommt GiantCore als Submodul (offene Frage im Aufbauplan), wird `gitsubmodule` bewusst **nicht** eingetragen, weil ein neuer Stand das Schlafverhalten ändern kann.

## Einstellungen auf GitHub (nur Sebastian)

| Einstellung | Stand am 29.12.2026 | Vorschlag |
| --- | --- | --- |
| Regeln (Rulesets) für `main` | keine | PR Pflicht, kein Force-Push, kein Löschen. Ab der ersten CI zusätzlich grüne Prüfungen Pflicht |
| Private Meldung von Schwachstellen | aus | einschalten |
| Secret Scanning und Push Protection | nicht einsehbar | prüfen und einschalten |
| Actions: „Require actions to be pinned to a full-length commit SHA“ | nicht einsehbar | einschalten |
| Actions: „Workflow permissions“ | nicht einsehbar | nur lesen |

## Quellen

Nur gelesen, nichts davon ausgeführt oder übernommen, Formulierungen sind eigene.

- GitHub Docs: [Secure use reference](https://docs.github.com/en/enterprise-cloud@latest/actions/reference/security/secure-use), [Actions-Einstellungen](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository), [Dependabot-Optionen](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference), [Dependabot-Ökosysteme](https://docs.github.com/en/code-security/reference/supply-chain-security/supported-ecosystems-and-repositories)
- GitHub beschreibt inzwischen auch [Lockfiles für Workflows](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles), die feste Commits ersetzen können. Sie brauchen eine Erweiterung für `gh`. Vorschlag: mit festen Commits anfangen und beim Anlegen der CI neu ansehen.
- [gitleaks](https://github.com/gitleaks/gitleaks) v8.30.1, Commit `83d9cd684c87d95d656c1458ef04895a7f1cbd8e`, MIT: README, Lizenz, Prüfsummen
- [gitleaks-action](https://github.com/gitleaks/gitleaks-action) v3.0.0, Commit `e0c47f4f8be36e29cdc102c57e68cb5cbf0e8d1e`, eigene Endnutzerlizenz: README, Lizenz
