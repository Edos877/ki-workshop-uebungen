# KI-Workshop · Übungsrepo

Übungsprojekt für den Workshop **„Generative KI in der Softwareentwicklung“**
von [KI-Fit](https://ki-fit.com). Ein kleiner, fiktiver Bestellservice eines
Onlineshops: kein Produktivcode, keine echten Daten, keine Zugangsdaten.

## Einrichtung (bitte vor dem Workshop testen)

Benötigt:
- Git
- **.NET 8 SDK** oder neuer (mit .NET 10 getestet)
- **Node.js 20** oder neuer (nur für die TypeScript-Variante)
- Visual Studio, VS Code oder Rider
- Claude Code und/oder GitHub Copilot mit Ihrer Lizenz

```bash
git clone https://github.com/Edos877/ki-workshop-uebungen.git
cd ki-workshop-uebungen

dotnet test            # erwartet: 18 Tests bestanden

cd ts
npm ci                 # installiert genau die Versionen aus package-lock.json
npm test               # erwartet: 11 Tests bestanden
```

Wenn beide Testläufe grün sind, ist alles bereit.

## Aufbau

| Ordner | Inhalt |
|---|---|
| `src/Bestellservice` | C#-Code: Bestellverarbeitung, Rabattberechnung |
| `tests/Bestellservice.Tests` | xUnit-Tests |
| `ts/` | TypeScript-Variante der Preisberechnung (Vitest) |
| `uebungen/` | Aufgabenblätter der drei Übungen, Antworten des Fachbereichs für Übung 3, Bonus |
| `bonus/` | Eigenes kleines Projekt für die Bonus-Aufgabe (eigene Tests, eigene Daten) |
| `material/` | Checkliste für KI-generierten Code, Team-Regeln |
| `CLAUDE.md`, `.github/copilot-instructions.md` | Projektregeln für die KI |
| `.claude/skills/abschluss/` | Beispiel-Skill: Tests, Prüfung gegen Regeln und Checkliste, Commit-Vorschlag |
| `.claude/commands/`, `.github/prompts/` | Beispiel für einen eigenen Command |

## Übungen

1. [Refactoring mit KI führen](uebungen/01-refactoring.md)
2. [Tests und Pull-Request-Review](uebungen/02-tests-review.md)
3. [Eine Funktion mit Agenten umsetzen](uebungen/03-agenten-ablauf.md), danach: [Ihr erster Skill](uebungen/03-eigener-skill.md)

Jede Übung hat Zusatzstufen für alle, die schneller fertig sind. Für besonders
Schnelle gibt es eine harte Zusatzaufgabe: [Bonus · Reif für die Freigabe?](uebungen/04-bonus-freigabe.md).

Arbeiten Sie bitte auf einem eigenen Branch, zum Beispiel mit Ihrem Kürzel.

## Während des Workshops

### Fragen-Parkplatz und Mitmachen

Öffnen Sie im Browser, am Handy oder am Laptop:
**[ki-fit.com/workshop/live](https://ki-fit.com/workshop/live)**

Den Zugangscode sehen Sie im Workshop am Beamer. Auf der Seite können Sie
jederzeit Fragen stellen und mit dem Daumen für Fragen anderer abstimmen. Im
Laufe des Tages nutzen wir sie auch für die Teamregeln, Ihren nächsten Schritt
und Ihre Rückmeldung zum Workshop.

### Eigenen Branch anlegen

```bash
git checkout -b <ihr-kürzel>
```

### Nützliche Befehle

| Wofür | Claude Code | GitHub Copilot |
|---|---|---|
| Auslastung des Kontexts sehen | `/context` | Anzeige im Chat |
| Verlauf zusammenfassen | `/compact` | „Zusammenfassen“ im Chat |
| Neu beginnen | `/clear` | neuer Chat |
| Modell wählen | `/model` | Modellauswahl im Chat |
| Erst einen Plan zeigen lassen | Plan-Modus (Umschalt+Tab) | im Agent-Modus um einen Plan bitten |
| Beispiel-Skill aufrufen | `/abschluss` | siehe [Ihr erster Skill](uebungen/03-eigener-skill.md) |

### Links aus dem Workshop

- Fragen-Parkplatz: [ki-fit.com/workshop/live](https://ki-fit.com/workshop/live)
- Sicherheitsprüfung als Skill (Cloudflare): [github.com/cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)

## Wichtig

Bitte geben Sie in den Übungen keine vertraulichen Projekt- oder Kundendaten
in KI-Werkzeuge ein. Dieses Repo enthält ausschließlich Beispielcode.
