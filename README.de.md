# Hallo, ich bin Yusong

[English](https://github.com/yusongcao2004/yusongcao2004) · [简体中文](https://github.com/yusongcao2004/yusongcao2004/blob/main/README.zh-CN.md) · Deutsch

Ich studiere Elektrotechnik und Informationstechnik an der TUM. Das meiste, was ich baue, dreht sich um LLM-Agenten: mehrere Modelle an einer Aufgabe arbeiten lassen, nachprüfen, was ein Agent tatsächlich getan hat, und dafür sorgen, dass ein Mensch über alles entscheidet, was den Rechner verlässt.

## Messen statt raten

- **[frametime-check](https://github.com/yusongcao2004/frametime-check)** vergleicht Frametime-Aufzeichnungen wiederholter Spiele-Benchmarks und meldet „langsamer“ nur, wenn der Unterschied größer ist als die Streuung zwischen den Läufen. Dabei sind eine selbst aufgenommene Messung und ein kleiner MCP-Server mit reinem Lesezugriff.

## Agenten-Werkzeuge mit menschlicher Freigabe

- **[Storage Steward](https://github.com/yusongcao2004/storage-steward)** ist ein Datei-Organizer für macOS mit lokalem Dashboard. Ein Agent schlägt Dateioperationen vor und führt freigegebene Pläne über neun MCP-Werkzeuge aus. Keines dieser Werkzeuge kann einen Plan freigeben oder Originale löschen; jede Kopie wird zurückgelesen und per SHA-256 geprüft.

## Sicherheit von Agenten

- **[prompt-injection-demo](https://github.com/yusongcao2004/prompt-injection-demo)** ist ein reproduzierbarer Fall von indirekter Prompt Injection. Ein manipuliertes Lieferantendokument versucht, einen Agenten mit Werkzeugzugriff dazu zu bringen, ein hinterlegtes Canary-Geheimnis preiszugeben und das zu verschweigen. Eingaben, Ausgaben und Hashwerte liegen im Repository. Es ist ein einzelnes Szenario mit einer Agentenkonfiguration, kein Benchmark.

## Mehrere Modelle an einer Aufgabe

- **[Pantheon](https://github.com/yusongcao2004/pantheon-llm-roundtable)** ist ein Telegram-Bot, in dem mehrere LLMs eine Frage über mehrere Runden diskutieren und am Ende eine neutrale Zusammenfassung liefern. Er hat Adapter für die verschiedenen Anbieter, eine Prüfung dagegen, dass die Modelle einander einfach zustimmen, und eine Token-Abrechnung pro Diskussion.
- **[codex-claude-relay](https://github.com/yusongcao2004/codex-claude-relay)** übergibt eine fertige Codex-Änderung für eine Review-Runde ohne Schreibzugriff an Claude Code und liest das Ergebnis zurück.
- **[ask-models](https://github.com/yusongcao2004/ask-models)** schickt dieselbe Frage parallel an die anderen KI-Coding-CLIs auf dem Rechner und bewahrt jede Antwort auf.
- **[personal-llm-agent-stack](https://github.com/yusongcao2004/personal-llm-agent-stack)** sammelt meine Notizen aus dem Betrieb von Agenten mit mehreren Modellen: Deployment, Modell-Routing und Kostenkontrolle.

## Täglich mit Coding-Agenten arbeiten

- **[claude-phone](https://github.com/yusongcao2004/claude-phone)** ist eine mobile Web-App mit einem kleinen FastAPI-Server, mit der ich Claude Code auf meinem Mac vom Handy aus steuere: frühere Sitzungen durchsehen, eine davon fortsetzen und die Ergebnisse live verfolgen.
- **[agent-session-digest](https://github.com/yusongcao2004/agent-session-digest)** macht aus lokalen Sitzungsprotokollen von Codex und Claude Code geschwärzte Markdown-Zusammenfassungen.
- **[claude-pick](https://github.com/yusongcao2004/claude-pick)** listet und durchsucht lokale Claude-Code-Sitzungen im Terminal, und **[longtask](https://github.com/yusongcao2004/longtask)** lässt einen lang laufenden Befehl in tmux weiterlaufen und hält Log und Exit-Code fest.
- Skills, die ich für Agenten geschrieben habe; den letzten Schritt gibt jeweils ein Mensch frei: **[imap-drafts](https://github.com/yusongcao2004/imap-drafts)** legt vorbereitete E-Mails im Entwurfsordner ab und sendet nie, **[publish-gate](https://github.com/yusongcao2004/publish-gate)** prüft private Arbeit, bevor sie auf GitHub landet, und **[local-privacy-sweep](https://github.com/yusongcao2004/local-privacy-sweep)** findet persönliche Spuren auf einem Mac, bevor er verliehen wird.

## Weitere Projekte

- **[Transformer Quest](https://github.com/yusongcao2004/transformer-quest)** ist ein Browserspiel, das Schritt für Schritt zeigt, was in einem Transformer passiert, jeweils einen Attention-Schritt. [Im Browser spielen.](https://yusongcao2004.github.io/transformer-quest/)
- **[local-llm-self-distillation](https://github.com/yusongcao2004/local-llm-self-distillation)** ist ein Bericht über das Fine-Tuning eines kleinen Modells mit meinen eigenen Nachrichten, vollständig auf dem Laptop.
- **[TUM Moodle Archive](https://github.com/yusongcao2004/tum-moodle-archive)** ist eine Browser-Erweiterung, die die eigenen Kursdateien lokal archiviert und nichts hochlädt.

Eine Regel halte ich bei all dem ein: Private Daten bleiben auf meinem Rechner, und das Modell entwirft, während ein Mensch entscheidet.

Erreichbar unter go36fuz@mytum.de · wohnhaft in München.
