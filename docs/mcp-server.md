# MCP-Server für Lexware Office

Stand: 2026-12-08. Nichts davon ist installiert. Vor einer Installation gilt die globale Regel: Paket prüfen, Johannes fragen, feste Version.

## Offizieller Server von Lexware

Quelle: https://www.lexware.de/funktionen/lexware-mcp/

- Adresse: `https://mcp.lexware.de/mcp`, von Lexware betrieben.
- Anmeldung per OAuth mit dem Lexware-Konto, kein API-Schlüssel. In Claude bzw. ChatGPT werden Server-Adresse, Client-ID und Client Secret „aus der Anleitung“ eingetragen.
- In der **Version XL** enthalten.
- Umfang: „Der Lexware Office MCP bildet den Umfang der Public API ab, zum Lesen und zum Schreiben.“ Damit gelten dieselben Lücken wie bei der API, insbesondere **kein Zugriff auf Kontoumsätze**.
- Rechnungen und andere wichtige Belege legt er als Entwurf an, „wenn du nicht aktiv einen finalisierten Beleg anforderst“.
- Belege: „Dein Assistent legt Belege an, durchsucht sie nach Status, Kontakt und Zeitraum und prüft, ob sie bezahlt sind. **Die Belegdatei lädst du selbst über den Link hoch, den er dir gibt.**“ Der offizielle MCP lädt also keine Dateien hoch.
- „Jede GoBD-relevante Aktion deines Assistenten wird protokolliert.“ Zugriff jederzeit in Lexware Office widerrufbar.
- Nur-Lesen: Beim Verbinden wird der volle Umfang bestätigt, einschränken lässt er sich danach im KI-Assistenten durch Abschalten einzelner Werkzeuge.
- Offiziell genannte Clients: Claude und ChatGPT.

Für lex-harness interessant als schneller Weg für Ad-hoc-Fragen im Chat. Für einen eigenen, regelbasierten Ablauf mit Datei-Upload brauchen wir die Public API direkt.

## Community-Server (GitHub, Auswahl)

Abgerufen per `gh` am 2026-12-08. Sterne und letzter Push zum Abrufzeitpunkt. Alle nutzen die Public API mit privatem API-Schlüssel, keiner bietet Kontoumsätze (die API hat keine).

| Repository | Sterne | Letzter Push | Merkmale laut README |
|---|---|---|---|
| [JannikWempe/mcp-lexware-office](https://github.com/JannikWempe/mcp-lexware-office) | 78 | 2026-11-06 | „Code Mode“: nur zwei Tools (`search` im API-Katalog, `execute` für sandboxed JavaScript mit `lexware`-SDK). Standardmäßig nur lesend, Schreiben per Umgebungsvariable, Trockenlauf (`dryRun`), Audit-Log je HTTP-Aufruf, Datei-Upload aus freigegebenen Verzeichnissen. |
| [marselsel/Lexware-MCP-Server](https://github.com/marselsel/Lexware-MCP-Server) | 46 | 2026-12-02 | Selbst hostbar mit OAuth 2.1, MIT, 62 Tools in drei Stufen (Lesen, Entwürfe, Finalisieren), `LEXWARE_READ_ONLY`, optionaler Upload von Share-Links. |
| [lazyants/lexware-mcp-server](https://github.com/lazyants/lexware-mcp-server) | 9 | 2026-12-07 | 65 Tools in 20 Bereichen, aufteilbar in mehrere Einstiegspunkte, `LEXWARE_READ_ONLY`, Lizenz „Other“. |
| [benethos-hub/lexware-office-mcp](https://github.com/benethos-hub/lexware-office-mcp) | 5 | 2026-12-08 | stdio oder HTTP |
| [corvek-solutions/lexware-office-skills](https://github.com/corvek-solutions/lexware-office-skills) | 2 | 2026-11-27 | Agent Skills statt MCP („Entwurf zuerst“) |
| [OEM-Mrks/lxw-cli](https://github.com/OEM-Mrks/lxw-cli) | 0 | 2026-11-13 | CLI, TUI und MCP |

Weitere Treffer mit 0 bis 1 Stern (u. a. NikoMix/mcp-lexoffice, PoJo93/mcp-lexoffice, dmesh-io/lexoffice-mcp, makririch/buchpilot-mcp, lepatrick/lexware-mcp-community) haben wir nicht näher angesehen. Daneben gibt es Zapier (https://zapier.com/mcp/lexware-office) und einen Microsoft-Power-Platform-Connector (https://learn.microsoft.com/en-us/connectors/lexoffice).

Gute Ideen zum Übernehmen, unabhängig davon, ob wir einen dieser Server nutzen: Nur-Lesen als Standard, Trockenlauf vor jedem Schreiben, Audit-Log jedes Aufrufs, gestufte Rechte.
