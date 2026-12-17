<p align="center">
  <img src="logo.png" alt="ParallelU" width="120">
</p>

<h1 align="center">Chinesischer Wahrsager</h1>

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

<p align="center"><b>Tages- und Lebensdeutungen mit Qimen Dunjia (奇門遁甲) und BaZi (八字) für deinen KI-Agenten.</b></p>

<p align="center">Das Chart wird auf deinem Rechner berechnet. Dein Agent schreibt die Deutung.</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/Skill_installieren-12172A?style=for-the-badge" height="40" alt="Skill installieren"></a>&nbsp;
  <a href="https://parallelu.vitapia.app"><img src="https://img.shields.io/badge/ParallelU_im_Web_%C3%B6ffnen-2E7D66?style=for-the-badge" height="40" alt="ParallelU im Web öffnen"></a>
</p>

<p align="center">
  <a href="#quick-start">Schnellstart</a> ·
  <a href="#what-you-can-ask">Was du fragen kannst</a> ·
  <a href="#how-it-works">So funktioniert es</a> ·
  <a href="#privacy-and-limits">Datenschutz</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center">
  <a href="hero.mp4"><img src="hero.webp" width="100%" alt="Frage nach dem Tag: Das Neun-Paläste-Chart füllt sich und die besten Richtungen leuchten auf"></a>
</p>

<p align="center"><sub>Das gezeigte Chart ist die echte Skriptausgabe für den 16.12.2026, 09:00 Uhr. Die Antwort ist ein gekürztes Beispiel.</sub></p>

Frag deinen Agenten nach dem heutigen Tag, einer Entscheidung, deinem Lebenschart oder einem Traum. Ein kleines Python-Skript erstellt das Qimen-Chart, und der Agent deutet es mit den Vorlagen in [`references/`](../references). Kein Konto, kein Server, kein zusätzlicher API-Schlüssel.

## So kannst du es nutzen

| | Geeignet für | Start |
|---|---|---|
| **Dein Coding-Agent** | Claude Code, Codex, Cursor und andere Agenten mit Skill-Unterstützung | `npx skills add ketherchau/chinese-fortune-teller` |
| **Claude-Code-Plugin** | Verwaltung mit `/plugin` | [Plugin-Befehle](#quick-start) |
| **Visuelle Seite** | Palasttafel, Karten und Tabellen in Artifact, Canvas oder Browser | `python3 scripts/render.py --out chart.html` |
| **Nur das Skript** | Das Chart als JSON erhalten | `python3 scripts/reading.py` |
| **ParallelU im Web** | Nichts zu installieren (Anmeldung nötig) | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

<a id="what-you-can-ask"></a>

## Was du fragen kannst

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="Sonnenaufgang über Bergen mit Kompass" width="100%"><br><b>Heute</b><br><sub>„Wie wird mein Tag?“</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="Ein gegabelter Weg zwischen zwei Laternen" width="100%"><br><b>Eine Entscheidung</b><br><sub>„Soll ich das Angebot diese Woche annehmen?“</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="Zwei Kois, die einander umkreisen" width="100%"><br><b>Partnervergleich</b><br><sub>„Passen wir zusammen?“</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="Eine Mondsichel über einer Welle" width="100%"><br><b>Träume</b><br><sub>„Ich habe von einer Flut geträumt“</sub></td>
  </tr>
</table>

| Deutung | Sag zum Beispiel | Benötigt |
|---|---|---|
| Heute oder die nächsten zwei Stunden | „Wie wird mein Tag?“ | nichts |
| Eine Entscheidung | „Soll ich das Angebot diese Woche annehmen?“ | deine Frage |
| Lebenschart (終身盤) | „Lies mein Lebenschart: geboren am 15.05.1990 um 14:30, weiblich.“ | Geburtsdatum, -zeit, Geschlecht |
| Idealer Partner | „Welcher Partner passt zu mir?“ | deine Geburtsdaten |
| Liebe Jahr für Jahr | „Welche Jahre sind gut für die Liebe?“ | deine Geburtsdaten |
| Partnervergleich | „Passen wir zusammen?“ | beide Geburtszeiten |
| Traum | „Ich habe letzte Nacht von einer Flut geträumt.“ | den Traum |
| Selbstreflexions-Quiz | „Gib mir eine kurze Deutung zur Selbstreflexion.“ | deine Antworten |

Die Deutungen kommen in deiner Sprache. Die Vorlagen sind auf Chinesisch und Englisch; für andere Sprachen nutzt der Agent die englische Vorlage und schreibt in deiner Sprache.

<a id="quick-start"></a>

## Schnellstart

**1. Skill installieren.** Mit der [skills](https://skills.sh)-Kommandozeile:

```bash
npx skills add ketherchau/chinese-fortune-teller
```

Als Claude-Code-Plugin:

```text
/plugin marketplace add ketherchau/chinese-fortune-teller
/plugin install chinese-fortune-teller@parallelu
```

Oder in den Skills-Ordner deines Agenten klonen (für Codex `~/.codex/skills/` verwenden):

```bash
git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller
```

**2. Die eine Bibliothek hinzufügen.** Du brauchst Python 3.10 oder neuer.

```bash
pip install sxtwl==2.0.7
```

Für manche Systeme, darunter Macs mit Apple Silicon, gibt es kein fertiges `sxtwl`-Paket, daher kompiliert pip es. Dafür brauchst du einen C++-Compiler (Mac: `xcode-select --install`).

**3. Fragen.** Zum Beispiel: _Wie wird mein Tag?_

Wenn dein Agent Apps oder Spaces erstellen kann, bietet er bei der Installation an, den interaktiven 奇門算命師-Space anzulegen: Chart, Richtungen und Deutungen in Tabs, dazu ein 問事-Posteingang, in dem du im Space fragst und die Antwort dort erscheint. Um direkt darum zu bitten, sag: _Prüfe und installiere diese Skill und erstelle ihren interaktiven Space._

Zum Prüfen der Installation im Skill-Ordner ausführen:

```bash
python3 scripts/test_reading.py
```

<a id="how-it-works"></a>

## So funktioniert es

```mermaid
flowchart LR
  A["Du fragst"] --> B["reading.py<br>berechnet das Chart"]
  B --> C["Der Agent wählt eine<br>Vorlage in references/"]
  C --> D["Deutung in deiner Sprache"]
```

Führe das Skript selbst aus, um zu sehen, was der Agent sieht:

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang en
```

Es gibt als JSON die vier Säulen (八字), das Chart der neun Paläste, je Richtung eine Bewertung und Musterhinweise (格局), Pflaumenblüten-Hexagramme und mit `--gender` die Glückszyklen aus. Ohne `--at` gilt der aktuelle Zeitpunkt.

## Warum dieser Skill

- **Berechnet statt geraten.** Der Agent ist angewiesen, nur Symbole aus der Skriptausgabe zu verwenden.
- **Warnungen zählen.** Eine hoch bewertete Richtung mit einem sehr ungünstigen Muster wie 六儀擊刑 wird als Warnung genannt, nicht als Empfehlung.
- **Berechnung auf deinem Rechner.** Das Skript stellt keine Netzwerkanfragen.
- **Frei nutzbar.** MIT-0, keine Namensnennung nötig.

<a id="privacy-and-limits"></a>

## Datenschutz und Grenzen

- Der Modellanbieter deines Agenten sieht deine Eingaben und das Chart weiterhin, wie in jedem Gespräch.
- Zeiten sind die Ortszeit am Geburtsort; es gibt keine Korrektur auf wahre Sonnenzeit.
- Richtungsbewertungen sind eine grobe Rangfolge.
- Die Deutungen dienen der Reflexion und Unterhaltung und sind keine medizinische, rechtliche oder finanzielle Beratung.

## Lizenz

[MIT-0](../LICENSE): Nutze es, wie du möchtest.

---

<p align="center">Von <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>Kartenbilder und Header-Hintergrund mit Google Gemini erzeugt; Header mit HyperFrames animiert.</sub></p>
