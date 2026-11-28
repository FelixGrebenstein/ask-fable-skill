# ask-fable

Ein Skill für Claude Code: Eine Session, die auf einem anderen Modell läuft (zum Beispiel Claude Opus 5.5), holt sich bei schwierigen Entscheidungen Rat von Claude Fable 5.2. Die Fragen an Fable gehen über die Anthropic-API.

Kein offizielles Anthropic-Produkt.

## Wozu

Claude Code hat einen eingebauten Advisor (`/advisor`). Der rechnet über das Konto ab, mit dem die Session läuft. Dieser Skill ist für den Fall gedacht, dass die Beratung stattdessen über die API laufen soll, etwa um API-Guthaben zu nutzen, während die Session selbst über ein Abo läuft.

Der Preis dafür: Fable sieht nicht den ganzen Verlauf, sondern nur die Frage und die Dateien, die die Session ihm mitschickt.

## Voraussetzungen

- Claude Code (Desktop-App oder CLI)
- Python 3.8 oder neuer
- Die Anthropic-CLI [`ant`](https://github.com/anthropics/anthropic-cli), im `PATH` oder über die Umgebungsvariable `ANT_EXE` auffindbar
- Zugangsdaten für die API: entweder einmal `ant auth login` ausführen oder die Umgebungsvariable `ANTHROPIC_API_KEY` setzen
- Ein API-Konto mit Zugriff auf `claude-fable-5-2`

## Installation

Den Inhalt dieses Repositorys in einen Ordner namens `ask-fable` im Skill-Verzeichnis von Claude Code legen:

```
git clone https://github.com/FelixGrebenstein/ask-fable-skill ~/.claude/skills/ask-fable
```

Unter Windows ist das Ziel `%USERPROFILE%\.claude\skills\ask-fable`. Neue Sessions finden den Skill danach von selbst.

## Benutzung

In einer Session, die nicht selbst auf Fable läuft:

- auf Zuruf: „Frag Fable, ob …“ oder „hol dir eine zweite Meinung“,
- von selbst: Die Anleitung in `SKILL.md` sagt dem Modell, dass es vor weitreichenden Entscheidungen, beim Festhängen und vor dem Abschluss heikler Lösungen fragen soll.

Das Skript lässt sich auch direkt aufrufen:

```
python scripts/ask_fable.py --question-file frage.md --file src/beispiel.py
```

| Option | Bedeutung |
|---|---|
| `--question-file` | Textdatei mit Frage und Kontext |
| `--question` | kurze Frage direkt als Text |
| `--file` | Textdatei, die Fable sehen soll; mehrfach möglich |
| `--effort` | Gründlichkeit: `low`, `medium`, `high` (Standard), `xhigh`, `max` |
| `--max-tokens` | Obergrenze für die Antwort samt Nachdenken (Standard 16000) |
| `--max-input-chars` | Größenschutz für die Anfrage (Standard 300000 Zeichen) |
| `--model` | anderes Modell als `claude-fable-5-2` |
| `--no-fallback` | kein Ersatzmodell, falls Fable die Anfrage ablehnt |

Unter der Antwort steht eine Zeile mit dem Modell, den Tokens und den ungefähren Kosten.

## Kosten

Jede Frage ist ein API-Aufruf zum Preis des Modells. Für Fable 5.2 waren das im November 2026 8 USD je Million Eingabe-Tokens und 40 USD je Million Ausgabe-Tokens. Eine Frage mit einem angehängten Skript von rund 190 Zeilen kostete im Test etwa 0,22 USD.

## Was hinausgeht

Das Skript schickt die Frage und die angehängten Dateien an die Anthropic-API, sonst nichts. Zugangsdaten gehören nicht in die Frage und nicht in die Anhänge; die Anleitung weist das Modell darauf hin.

Lehnt Fable eine Anfrage aus Richtliniengründen ab, beantwortet die API sie über die Beta-Funktion `server-side-fallback-2026-07-01` mit einem Ersatzmodell. `--no-fallback` schaltet das ab.

## Stand

Getestet unter Windows 11 mit Python 3.14 und `ant` 2.13.0. Unter macOS und Linux nicht ausprobiert. Anleitung und Meldungen sind auf Deutsch; das Modell antwortet in der Sprache der Frage.
