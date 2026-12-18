<p align="center"><img src="logo.png" alt="ParallelU" width="120"></p>

<h1 align="center">Chinesischer Wahrsager</h1>

<p align="center"><sub>奇門算命師</sub></p>

<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <b>Deutsch</b> ·
  <a href="README.pt-BR.md">Português</a> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center"><b>Keine Horoskop-App. Frag deinen Agenten und erhalte eine Deutung aus einem echten Chart.</b></p>

<p align="center">Eine Agent-Skill für Qimen Dunjia (奇門遁甲) und BaZi (八字): dein Tag, eine Entscheidung, dein Lebenschart, eine Partnerschaft oder ein Traum. Das Chart wird auf deinem Rechner berechnet; dein Agent schreibt die Deutung, in deiner Sprache.</p>

<p align="center">
  <a href="#quick-start">Schnellstart</a> ·
  <a href="../SKILL.md">Die Skill</a> ·
  <a href="#just-talk">Was du fragen kannst</a> ·
  <a href="#privacy">Datenschutz</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center"><a href="hero.mp4"><img src="hero.webp" width="720" alt="Auf die Frage nach dem Tag füllt sich die Neun-Paläste-Tafel und die besten Richtungen leuchten auf"></a></p>

<p align="center"><sub>Das gezeigte Chart ist die Ausgabe des Skripts für den 16. Dezember 2026, 09:00. Die Antwort ist ein gekürztes Beispiel.</sub></p>

## Warum Chinesischer Wahrsager?

Bitte einen Chatbot um eine Qimen-Deutung, und er hat kein Chart zum Lesen, also füllt er die Lücke mit Vermutungen. Diese Skill gibt deinem Agenten zuerst das echte Chart: Ein kleines Python-Skript berechnet es, und dein Agent deutet es mit erprobten Prompt-Vorlagen.

- **Keine App, kein Konto.** Funktioniert mit Claude, Claude Code, Codex, Cursor und jedem Agenten, der Skills unterstützt.
- **Berechnet, nicht geraten.** Dein Agent darf nur die Stämme, Sterne, Tore und Geister verwenden, die das Skript liefert, und eine schwere Warnung zählt mehr als eine hohe Punktzahl.
- **Bleibt auf deinem Rechner.** Das Skript stellt keine Netzwerkanfragen. Kein Server, kein API-Schlüssel.

<a id="quick-start"></a>
## Schnellstart

| Variante | Ideal für | So startest du |
|---|---|---|
| **Skills-Befehl** | Claude Code, Codex, Cursor und andere Agenten mit Skill-Unterstützung | `npx skills add ketherchau/chinese-fortune-teller` |
| **Claude-Code-Plugin** | Verwalten mit `/plugin` | `/plugin marketplace add ketherchau/chinese-fortune-teller`, danach `/plugin install chinese-fortune-teller@parallelu` |
| **Skills-Ordner** | Jeder Agent, der einen Skills-Ordner liest | `git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller` (Codex: `~/.codex/skills/`) |
| **Ohne Agent** | Nichts zu installieren (Anmeldung nötig) | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

> **Nur eine Bibliothek:** Python 3.10 oder neuer, dazu `pip install sxtwl==2.0.7`. Manche Systeme, darunter Macs mit Apple Silicon, kompilieren sie und brauchen einen C++-Compiler (Mac: `xcode-select --install`). Dein Agent fragt, bevor er etwas installiert.

<a id="get-started"></a>
## Schritt für Schritt

Jeden Schritt kannst du deinem Agenten genau so sagen.

1. **Skill installieren:** `npx skills add ketherchau/chinese-fortune-teller`
2. **Bibliothek hinzufügen:** „Installiere, was die Wahrsager-Skill braucht.“
3. **Testen:** „Führe den Selbsttest des Wahrsagers aus.“ (`python3 scripts/test_reading.py` im Skill-Ordner)
4. **Space anlegen:** „Lege den interaktiven 奇門算命師-Space an.“ Nur wenn dein Agent Apps oder Spaces erstellen kann.
5. **Nach heute fragen:** „Wie wird mein Tag?“
6. **Tiefer gehen:** „Deute mein Lebenschart: geboren am 15. Mai 1990, 14:30, weiblich.“

Oder füge das einmal ein:

```text
Installiere die Skill chinese-fortune-teller (https://github.com/ketherchau/chinese-fortune-teller), prüfe, ob sie funktioniert, lege ihren interaktiven Space an, wenn du kannst, und gib mir dann die Deutung für heute. Frag mich, bevor du etwas installierst.
```

- Gib deine genaue Geburtszeit an, wenn du sie kennst. Wenn nicht, sag es: Die Deutung ist dann viel weniger verlässlich, und dein Agent darf nie eine Zeit erfinden.
- Die Geburtszeit ist die Ortszeit am Geburtsort.

<a id="just-talk"></a>
## Sprich einfach mit deinem Agenten

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="Sonnenaufgang über Bergen mit einem Kompass" width="100%"><br><b>Heute</b><br><sub>„Wie wird mein Tag?“</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="Eine Weggabelung zwischen zwei Laternen" width="100%"><br><b>Eine Entscheidung</b><br><sub>„Soll ich das Angebot diese Woche annehmen?“</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="Zwei Koi, die einander umkreisen" width="100%"><br><b>Partnerschaft</b><br><sub>„Passen wir zusammen?“</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="Eine Mondsichel über einer Welle" width="100%"><br><b>Träume</b><br><sub>„Ich habe von einer Flut geträumt. 解夢“</sub></td>
  </tr>
</table>

| Du sagst | Dein Agent |
|---|---|
| „Wie wird mein Tag?“ | Stellt das Chart der aktuellen Doppelstunde auf, ordnet die Richtungen und schreibt deinen Ausblick |
| „Soll ich das Angebot diese Woche annehmen?“ | Stellt das Chart des Moments deiner Frage auf und deutet es dafür |
| „Deute mein Lebenschart: geboren am 15. Mai 1990, 14:30, weiblich.“ | Deutet deine vier Säulen, dein Lebenschart (終身盤) und deine Glückszyklen |
| „Welcher Partner passt zu mir?“ | Beschreibt deinen idealen Partner aus deinem Geburtschart |
| „Welche Jahre sind gut für die Liebe?“ | Geht deine Zeiten für die Liebe Jahr für Jahr durch |
| „Passen wir zusammen?“ | Stellt beide Charts auf und vergleicht sie; braucht beide Geburtszeiten |
| „Ich habe letzte Nacht von einer Flut geträumt. 解夢“ | Deutet den Traum mit Pflaumenblüten-Hexagrammen |
| „Gib mir eine kurze Selbstreflexion.“ | Stellt ein paar Entweder-oder-Fragen und deutet deine Antworten |
| „Zeig es als Seite.“ | Zeichnet die Neun-Paläste-Tafel, Deutungskarten und eine Richtungstabelle |

- **Karten, Tabellen oder Text.** Kann dein Agent eine Seite anzeigen (Artifact, Canvas, Browser), zeichnet `scripts/render.py` die Tafel, die Deutung als Karten und eine sortierte Richtungstabelle. Im Chat nutzt er Markdown-Tabellen, sonst kurze Listen.
- **Jede Sprache.** Die Vorlagen sind auf Chinesisch und Englisch; dein Agent schreibt in deiner Sprache und lässt Qimen- und BaZi-Begriffe in chinesischen Zeichen mit kurzer Erklärung.

### Der interaktive Space

Kann dein Agent Apps oder Spaces erstellen, bietet er bei der Installation einen an und legt ihn nur nach deinem Ja an.

- **Vier Tabs:** 命盤 (Chart), 方位 (Richtungen), 解讀 (Deutungen) und 問事 (Fragen), beschriftet in deiner Sprache.
- **Frag darin:** Deine Frage wartet als 等候解讀中 (wartet auf Deutung). Dein Agent schaut etwa alle 15 Minuten nach und legt die Antwort an dieselbe Stelle, sie kommt also nicht sofort.
- **Ein Space, echte Deutungen:** Eine Neuinstallation aktualisiert deinen bestehenden Space, und er startet mit einer echten Deutung, nie mit Demodaten.

Ohne App-Unterstützung zeigt dein Agent stattdessen die visuelle Seite.

### So entsteht eine Deutung

```mermaid
flowchart LR
  A["Du fragst"] --> B["reading.py<br>berechnet das Chart"]
  B --> C["Agent wählt eine<br>Vorlage in references/"]
  C --> D["Deutung in deiner Sprache"]
```

Führe das Skript selbst aus, um zu sehen, was dein Agent sieht:

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang en
```

Es gibt JSON mit den vier Säulen (八字), den neun Palästen, einer Punktzahl und Musterhinweisen (格局) je Richtung, Pflaumenblüten-Hexagrammen und, mit `--gender`, den Glückszyklen aus. Ohne `--at` gilt der aktuelle Moment.

<a id="privacy"></a>
## Datenschutz und ehrliche Grenzen

### Was auf deinem Rechner bleibt
- **Das Chart:** Das Skript läuft offline, ohne Konto und ohne Server.
- **Die visuelle Seite:** eine eigenständige Datei, die keine Skripte ausführt und nichts aus dem Web laden darf.

### Ehrliche Grenzen
- **Dein Modellanbieter sieht deinen Chat** mit dem Agenten, einschließlich Chart und Geburtsdaten.
- **Der Space speichert deine Fragen,** und Geburtsdaten, die du mit ihnen angibst, in der App deines Agenten. Gib keine Passwörter oder anderen Geheimnisse ein.
- **Keine Korrektur auf wahre Sonnenzeit.** Zeiten gelten als lokale Uhrzeit.
- **Punktzahlen sind eine grobe Rangfolge.** Ein sehr ungünstiges Muster wie 六儀擊刑 landet unabhängig von der Punktzahl bei den Warnungen.
- **Zur Reflexion und Unterhaltung,** keine medizinische, rechtliche oder finanzielle Beratung.

## Lizenz

[MIT-0](../LICENSE): Nutze sie, wie du willst, ohne Namensnennung.

---

<p align="center">Von <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>Kartenbilder und Header-Hintergrund mit <a href="https://gemini.google.com/">Gemini</a> erstellt; Header mit <a href="https://github.com/heygen-com/hyperframes">HyperFrames</a> animiert.</sub></p>
