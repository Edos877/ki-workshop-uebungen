# Übung 3 · Teil 2: Ihr erster Skill

**Zeit:** 15 Minuten, direkt nach dem Agenten-Ablauf aus
[`03-agenten-ablauf.md`](03-agenten-ablauf.md). Auch wenn der Expressversand
noch nicht fertig ist: Den können Sie später zu Ende bauen.

## Ziel

Einen Ablauf, den Sie jede Woche gleich prompten, einmal als Skill speichern.
Danach ruft ihn jeder im Team mit einem Wort auf.

## Was ist ein Skill?

Ein Ordner mit einer Datei `SKILL.md`. Oben stehen Name und Beschreibung,
darunter der Ablauf. Der Ordner darf weitere Dateien mitbringen, zum Beispiel
eine Vorlage oder eine Checkliste.

- **Claude Code:** `.claude/skills/<name>/SKILL.md`. Aufruf mit `/<name>`.
  Claude lädt den Skill auch selbst, wenn Ihre Bitte zur Beschreibung passt.
- **GitHub Copilot:** Copilot liest Skills ebenfalls (VS Code, Visual Studio
  2026 ab Version 18.5). Der eigene Ordner für Copilot ist
  `.github/skills/<name>/SKILL.md`.

## Beispiel ausprobieren (2 Minuten)

Im Repo liegt der Skill `.claude/skills/abschluss/`. Er führt die Tests aus,
prüft Ihre Änderungen gegen `CLAUDE.md` und die Checkliste und schlägt eine
Commit-Nachricht vor. Er ändert nichts.

Probieren Sie beide Wege: einmal `/abschluss`, einmal nur „Mach den Abschluss.“

## Ihren eigenen Skill bauen (13 Minuten)

1. **Aufgabe wählen:** Was prompten Sie jede Woche gleich? (Ideen unten)
2. **Ordner und Datei anlegen:** `.claude/skills/<name>/SKILL.md`.
   Der Name besteht nur aus Kleinbuchstaben, Zahlen und Bindestrichen und ist
   gleich dem Ordnernamen.
3. **Beschreibung schreiben:** Was macht der Skill, und wann soll er verwendet
   werden? Daran erkennt die KI, wann sie ihn lädt.
4. **Ablauf schreiben:** nummerierte Schritte, wann es fertig ist, was die KI
   nicht darf.
5. **Testen:** einmal mit `/<name>`, einmal nur mit einem Satz, der zur
   Beschreibung passt. Nachschärfen, bis das Ergebnis passt.

## Vorlage

```markdown
---
name: mein-skill
description: Was der Skill tut. Verwenden, wenn …
---

1. …
2. …
3. …

Fertig, wenn …

Nicht erlaubt: …
```

## Ideen

- `test-plan` – Testfälle inklusive Grenzfällen für eine Klasse vorschlagen
- `review-checkliste` – Diff gegen `material/checkliste-ki-code.md` prüfen
- `commit-nachricht` – Commit-Text nach Team-Konvention aus dem Diff
- `erklaere-code` – eine Klasse für neue Kollegen verständlich erklären
- `akzeptanzkriterien` – stellt zuerst Rückfragen und schlägt dann Kriterien vor
- `pr-beschreibung` – aus dem Command im Repo einen Skill mit Vorlage machen

## Früher fertig? Gegenprüfung einbauen

Ergänzen Sie Ihren Skill um einen zweiten Schritt, zum Beispiel:

```markdown
Schritt 2: Prüfe jedes Ergebnis aus Schritt 1 gegen den Code.
Versuche, es zu widerlegen. Übernimm nur, was du mit einer Codestelle
belegen kannst. Markiere den Rest als „verworfen“ oder „unbelegt“.
```

In Claude Code können Sie Schritt 2 auch an einen Subagenten geben, damit er
mit frischem Kontext prüft. Wie viele Ergebnisse überstehen die Gegenprüfung?

## Gute Skills haben

- eine klare Aufgabe statt vieler,
- eine Beschreibung mit „Verwenden, wenn …“,
- einen festen Aufbau für das Ergebnis,
- die Anweisung, nichts zu erfinden und Unklares nachzufragen.

## Command oder Skill?

Ein Command (`.claude/commands/`, bei Copilot `.github/prompts/`) ist ein
gespeicherter Auftrag in einer Datei, Beispiel: `pr-beschreibung`. Ein Skill
ist ein ganzer Ablauf in einem Ordner, mit eigenen Dateien, und die KI kann ihn
selbst laden. Beides rufen Sie mit `/name` auf.
