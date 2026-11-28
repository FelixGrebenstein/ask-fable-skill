# ask-fable

Ein Skill für Claude Code und andere Werkzeuge, die Agent Skills lesen, zum Beispiel Google Antigravity: Eine Session, die auf einem anderen Modell läuft (etwa Claude Opus 5.5 oder Gemini), holt sich bei schwierigen Entscheidungen Rat von Claude Fable 5.2. Die Fragen an Fable gehen über die Anthropic-API.

Kein offizielles Anthropic-Produkt.

English version: [README.en.md](README.en.md)

## Wozu

Claude Code hat einen eingebauten Advisor (`/advisor`). Der rechnet über das Konto ab, mit dem die Session läuft. Dieser Skill ist für den Fall gedacht, dass die Beratung stattdessen über die API laufen soll, etwa um API-Guthaben zu nutzen, während die Session selbst über ein Abo läuft. In einem Werkzeug mit dem Modell eines anderen Anbieters holt er eine zweite Meinung von Claude ein.

Der Preis dafür: Fable sieht nicht den ganzen Verlauf, sondern nur die Frage und die Dateien, die die Session ihm mitschickt. Fehlt ihm etwas Entscheidendes, bittet es darum, und die Session liefert es im selben Gespräch nach (siehe [Rückfragen](#rückfragen)).

## Voraussetzungen

- Claude Code (Desktop-App oder CLI) oder ein anderes Werkzeug, das Agent Skills liest und Befehle ausführen kann
- Python 3.8 oder neuer
- Die Anthropic-CLI [`ant`](https://github.com/anthropics/anthropic-cli), im `PATH` oder über die Umgebungsvariable `ANT_EXE` auffindbar
- Zugangsdaten für die API: entweder einmal `ant auth login` ausführen oder die Umgebungsvariable `ANTHROPIC_API_KEY` setzen
- Ein API-Konto mit Zugriff auf `claude-fable-5-2`

## Installation

Den Inhalt dieses Repositorys in einen Ordner namens `ask-fable` im Skill-Verzeichnis des Werkzeugs legen. Neue Sessions finden den Skill danach von selbst.

### Claude Code

Das Skill-Verzeichnis ist `~/.claude/skills`.

macOS, Linux und Git Bash:

```
git clone https://github.com/FelixGrebenstein/ask-fable-skill ~/.claude/skills/ask-fable
```

Windows, Eingabeaufforderung:

```
git clone https://github.com/FelixGrebenstein/ask-fable-skill "%USERPROFILE%\.claude\skills\ask-fable"
```

Windows, PowerShell:

```
git clone https://github.com/FelixGrebenstein/ask-fable-skill "$env:USERPROFILE\.claude\skills\ask-fable"
```

### Google Antigravity

Antigravity liest Skills für alle Projekte aus `~/.gemini/config/skills` und Skills eines einzelnen Projekts aus `.agents/skills` im Projektordner (Stand der Antigravity-Dokumentation im November 2026).

```
git clone https://github.com/FelixGrebenstein/ask-fable-skill ~/.gemini/config/skills/ask-fable
```

Unter Windows steht `~` für den Benutzerordner, also `%USERPROFILE%` in der Eingabeaufforderung und `$env:USERPROFILE` in PowerShell.

## Benutzung

In einer Session, die nicht selbst auf Fable läuft:

- auf Zuruf: „Frag Fable, ob …“ oder „hol dir eine zweite Meinung“,
- von selbst: Die Anleitung in `SKILL.md` sagt dem Modell, dass es vor weitreichenden Entscheidungen, beim Festhängen und vor dem Abschluss heikler Lösungen fragen soll.

Das Skript lässt sich auch direkt aufrufen:

```
python scripts/ask_fable.py --question-file frage.md --file src/beispiel.py --tree .
```

Unter macOS und Linux heißt der Befehl oft `python3`.

| Option | Bedeutung |
|---|---|
| `--question-file` | Textdatei mit Frage und Kontext |
| `--question` | kurze Frage direkt als Text |
| `--file` | Textdatei, die Fable sehen soll; mehrfach möglich |
| `--tree` | Ordner, dessen Dateiliste mitgeht: nur Namen und Größen, höchstens 500 Dateien; mehrfach möglich |
| `--continue` | Gesprächsdatei, die fortgesetzt wird (siehe [Rückfragen](#rückfragen)) |
| `--effort` | Gründlichkeit: `low`, `medium`, `high` (Standard), `xhigh`, `max` |
| `--max-tokens` | Obergrenze je Aufruf für Nachdenken und Antwort zusammen (Standard 32000) |
| `--max-input-chars` | Größenschutz für die Anfrage; zählt das ganze Gespräch (Standard 300000 Zeichen) |
| `--model` | anderes Modell als `claude-fable-5-2`; nur für ein neues Gespräch |
| `--no-fallback` | kein Ersatzmodell, falls Fable die Anfrage ablehnt |

Unter der Antwort steht eine Zeile mit dem Modell, den Tokens und den ungefähren Kosten, darunter die Gesprächsdatei zum Fortsetzen.

Fables Nachdenken zählt zur Grenze `--max-tokens`. Verbraucht es sie ganz, bevor Antworttext entsteht, bittet das Skript im selben Gespräch um die Antwort, höchstens zweimal. Fable setzt dann auf seinem bisherigen Nachdenken auf, statt von vorn zu beginnen; die Fußzeile zählt alle Aufrufe zusammen. Bricht eine Antwort mitten im Text ab, lässt sie sich mit `--continue` zu Ende schreiben.

## Rückfragen

Fable kann selbst nichts nachschlagen oder ausprobieren. Fehlt ihm etwas, das seinen Rat ändern würde, nennt es am Ende der Antwort unter „Nachliefern“, was die Session nachsehen oder ausprobieren soll. Die Dateiliste aus `--tree` zeigt ihm, welche Dateien es gibt.

Die Session besorgt das Gewünschte und schickt es ins selbe Gespräch:

```
python scripts/ask_fable.py --continue <Gesprächsdatei> --question-file nachtrag.md --file README.md
```

Fable sieht dann das ganze bisherige Gespräch samt den früheren Anhängen. Mit `--continue` lässt sich auch eine eigene Rückfrage zu Fables Rat stellen.

Was Fable erbittet, ist ein Vorschlag. Ob die Session es beschafft, entscheidet sie nach den Regeln des Nutzers und ihren Berechtigungen. Die Anleitung in `SKILL.md` sagt ihr das ausdrücklich und begrenzt die Folgerunden auf zwei.

## Kosten

Jede Frage ist ein API-Aufruf zum Preis des Modells. Für Fable 5.2 waren das im November 2026 8 USD je Million Eingabe-Tokens und 40 USD je Million Ausgabe-Tokens. Werte aus den Tests:

| Frage | Einstellung | Kosten |
|---|---|---|
| kurze Frage mit Dateiliste | `--effort low` | 0,08 USD |
| Frage mit einem angehängten Skript von rund 190 Zeilen | Standard | 0,22 USD |
| Frage mit einem angehängten Skript von rund 370 Zeilen und Dateiliste | Standard | 0,55 USD |

Eine Folgerunde schickt das ganze bisherige Gespräch erneut mit und kostet deshalb eher mehr als die Runde davor. Im Test folgten auf die Frage für 0,55 USD eine Folgerunde für 0,53 USD (`--effort medium`) und auf die Frage für 0,08 USD eine für 0,15 USD.

## Was hinausgeht und was gespeichert wird

Das Skript schickt die Frage, die angehängten Dateien und mit `--tree` die Namen und Größen der Dateien eines Ordners an die Anthropic-API, sonst nichts. Pfade gehen so mit, wie sie im Aufruf stehen; ein absoluter Pfad enthält meist den Benutzernamen. Zugangsdaten gehören nicht in die Frage und nicht in die Anhänge. Die Anleitung weist das Modell darauf hin, auch für den Fall, dass Fable darum bittet.

Damit sich ein Gespräch fortsetzen lässt, speichert das Skript es als JSON-Datei: Frage, Anhänge und Antworten im Klartext. Die Dateien liegen außerhalb des Projekts in `~/.cache/ask-fable`. Ist `XDG_CACHE_HOME` gesetzt, liegen sie dort im Unterordner `ask-fable`; die Umgebungsvariable `ASK_FABLE_DIR` legt einen Ordner eigener Wahl fest. Dateien, die älter als sieben Tage sind, löscht das Skript beim nächsten Speichern.

Lehnt Fable eine Anfrage aus Richtliniengründen ab, beantwortet die API sie über die Beta-Funktion `server-side-fallback-2026-07-01` mit einem Ersatzmodell. `--no-fallback` schaltet das ab.

## Stand

Getestet mit Claude Code unter Windows 11, mit Python 3.14 und `ant` 2.13.0. Mit Google Antigravity sowie unter macOS und Linux nicht ausprobiert. Anleitung und Meldungen sind auf Deutsch; das Modell antwortet in der Sprache der Frage.

Zwei Dinge hängen an der Version von `ant`:

- **Dateiverweise:** `ant` ersetzt in einer Anfrage jede Zeichenkette, die mit „@“ beginnt, durch den Inhalt der Datei, die sie nennt. Das Skript verhindert das für alles, was es sendet, auch für Antworten, die es beim Fortsetzen zurückschickt. Geprüft ist das mit `ant` 2.13.0.
- **Sehr lange Antworten:** Wie `ant` mit einer Antwort umgeht, die länger als zehn Minuten braucht, ist nicht getestet. In den Tests kam das nicht vor.
