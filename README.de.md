# Golem

Golem ist ein MCP-Server, mit dem Claude einen entfernten Windows-Rechner sehen und bedienen kann: PowerShell ausführen, Dateien lesen und schreiben, Bildschirmfotos machen und Dienste verwalten.

[English](README.md) · [Español](README.es.md)

Golem ist für alle gedacht, die Windows-Anwendungen auf fremden Rechnern betreuen oder warten, mit Erlaubnis der zuständigen Person. Üblicherweise schickt der Kunde eine AnyDesk-ID, und Sie erledigen die Arbeit von Hand. Mit Golem startet der Kunde einen kleinen Agenten und schickt Ihnen eine Zeile. Claude arbeitet dann auf diesem Rechner mit eigenen Werkzeugen, und jeder Aufruf wird protokolliert.

## So funktioniert es

Golem besteht aus zwei Teilen.

| Teil | Wo er läuft | Was er ist |
|---|---|---|
| Der Agent, `golem.exe` | Auf dem Rechner, an dem Sie arbeiten wollen | Eine einzelne Datei, die kopiert und gestartet wird. Es wird nichts installiert. Er ist kostenlos |
| Der Client, `golem-client.exe` | Auf Ihrem Rechner, neben Claude | Ein lokaler MCP-Server über stdio. Die Werkzeuge, die etwas verändern, brauchen eine Lizenz |

1. Installieren Sie den Client. Das Installationsprogramm trägt den MCP-Server `golem` in Claude Desktop, Claude Code, Cursor, Codex und OpenCode ein und lässt vorhandene Einträge unberührt.
2. Auf dem anderen Rechner startet jemand den Agenten per Doppelklick. Der Agent gibt eine `golem_connect`-Zeile aus und kopiert sie in die Zwischenablage.
3. Fügen Sie diese Zeile in den Chat ein. Claude verbindet sich und erhält die Werkzeuge dieses Rechners.

Das Token in dieser Zeile ändert sich bei jedem Start, und der Agent beendet sich nach 30 Minuten ohne Anfragen von selbst.

## Was Claude auf dem entfernten Rechner tun kann

| Gruppe | Werkzeuge |
|---|---|
| Ansehen | `host_info`, `file_info`, `read_file`, `tail`, `list_processes`, `list_monitors`, `screenshot`, `list_com` |
| Handeln | `run_powershell`, `write_file`, `service`, `start_process`, `kill_process`, `register_dll`, `snapshot`, `reattach_console` |
| Lange Aufträge | `wait`, `jobs`, `kill_job` |
| Fenster auf dem Desktop | `ui_windows`, `ui_controls`, `ui_screenshot`, `ui_set_text`, `ui_click`, `ui_keys`, `ui_focus`, `ui_wait` |
| Verbindung und Dateien, im Client | `golem_connect`, `golem_disconnect`, `golem_status`, `golem_tools`, `golem_call`, `golem_push`, `golem_pull` |

Der Agent stellt außerdem zwei Arten eigener Werkzeuge bereit:

- Jede `.ps1`-Datei, die Sie in `scripts\` neben dem Agenten ablegen, wird zu einem Werkzeug.
- Die MCP-Server, die auf dem entfernten Rechner schon vorhanden sind. Sie werden in `golem.mcp.json` eingetragen, und der Agent startet sie und reicht ihre Werkzeuge mit einem Präfix weiter.

Ein Aufruf blockiert nie lange. Nach 45 Sekunden kommt er als "pending" zurück und wird mit einem zweiten Aufruf fortgesetzt, denn ein MCP-Client, der einen Aufruf aufgibt, startet den Server neu, und alle Verbindungen gehen verloren.

## Installation

| Teil | Für wen | Wo |
|---|---|---|
| Client | Sie, auf dem Rechner mit Claude | [Installation](https://irwinrodriguez.dev/de/docs/golem/installation/) |
| Server-Kit | Ein Techniker oder Administrator, auf einem Server oder PC | [Server-Kit](https://irwinrodriguez.dev/de/docs/golem/server-kit/) |
| Golem Assist | Die Person, die Hilfe braucht: ein Fenster und eine zwölfstellige Nummer | [Golem Assist](https://irwinrodriguez.dev/de/assist/) |

Alle Downloads stehen auf der [Produktseite](https://irwinrodriguez.dev/de/products/golem/), signiert und mit SHA-256. Die [ersten Schritte](https://irwinrodriguez.dev/de/docs/golem/quickstart/) führen bis zur ersten Verbindung.

Das Installationsprogramm schreibt den MCP-Eintrag für Sie. Wenn Sie ihn lieber von Hand eintragen, ist dies der Block. Das Installationsprogramm legt ihn auch als `mcp-golem.json` im Installationsordner ab.

```json
{
  "mcpServers": {
    "golem": {
      "command": "C:\\Users\\<Ihr-Benutzer>\\AppData\\Local\\Golem\\golem-client.exe",
      "args": ["proxy"]
    }
  }
}
```

## Evaluierung und Lizenz

Golem hat keinen Testzeitraum. Ohne Lizenz startet der Client im Evaluierungsmodus, mit den Werkzeugen zum Ansehen und einer Verbindung zur gleichen Zeit, und verlangt keine Registrierung. Die Werkzeuge, die etwas verändern, antworten, dass eine Lizenz nötig ist, und tun nichts.

Die Lizenz ist eine einmalige Zahlung für den Platz des Technikers, der sich verbindet. Der Agent braucht keine Lizenz: Kopieren Sie ihn auf so viele Rechner, wie Sie brauchen. Die Preise stehen auf der [Preisseite](https://irwinrodriguez.dev/de/pricing/), die Einzelheiten unter [Lizenzierung](https://irwinrodriguez.dev/de/docs/golem/licensing/).

## Was den entfernten Rechner schützt

- Das Token ist bei jedem Start neu und wird aus keiner Datei gelesen. Eine alte Zeile ist wertlos.
- Die Verbindung läuft über TLS mit einem Zertifikat, das für diesen Start erzeugt wird, und die Zeile enthält dessen Fingerabdruck, damit der Client es festlegen kann. Ein Rechner hinter einem Router kann einen Cloudflare-Tunnel nutzen.
- Der Agent ist kein Dienst und startet nicht mit Windows. Er beendet sich, wenn er nicht mehr benutzt wird.
- `--read-only` startet einen Agenten, der nur ansieht.
- `golem-audit.log` erhält eine Zeile pro Aufruf und pro übertragener Datei, ohne Tokens.

Golem ist für Rechner gedacht, an denen Sie arbeiten dürfen. Die [besonderen Bedingungen](https://irwinrodriguez.dev/de/golem-terms/) regeln Einwilligung, verbotene Nutzungen und Daten.

## Server, vor denen niemand sitzt

Der Guardian gehört zur Lizenz Golem Unternehmen. Er ist ein Windows-Dienst auf dem Server, der von außen nichts annimmt, solange ihn niemand braucht. Meldet sich ein Techniker mit gültigem Berechtigungsnachweis, öffnet er eine gewöhnliche Golem-Sitzung nur für diesen Techniker und schließt sie danach wieder. Siehe [Guardian](https://irwinrodriguez.dev/de/docs/golem/guardian/).

## Voraussetzungen

Windows auf beiden Rechnern. Der Client arbeitet mit Claude Desktop, Claude Code, Cursor, Codex und OpenCode.

## Dokumentation

Die [Dokumentation](https://irwinrodriguez.dev/de/docs/golem/) steht auf der Website, auf Deutsch, Englisch und Spanisch.

## Über dieses Repository

Dieses Repository enthält die öffentliche Beschreibung von Golem. Der Quellcode ist nicht veröffentlicht. Für Fragen und Fehlermeldungen eröffnen Sie hier ein Issue oder schreiben Sie an soporte@irwinrodriguez.dev.

Golem stammt von Irwin Rodríguez, [irwinrodriguez.dev](https://irwinrodriguez.dev/de/).
