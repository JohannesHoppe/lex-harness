# Architektur: Leitplanken

Stand: 2026-12-08. Noch kein Code, das hier sind die Entscheidungen, nach denen wir bauen.

## 1. Lexware Office bleibt der Datenspeicher

Alle Belege, Kontakte, Kategorien und Zuordnungen leben in Lexware Office. lex-harness ist kein zweites Buchhaltungssystem, sondern ein Werkzeug, das **die Daten in Lexware verbessert**. Eigene Daten hält der Harness nur als Regeln, Zwischenspeicher und Protokoll.

Folge: Jede Aktion endet als Änderung in Lexware, und Johannes kann jederzeit in der normalen Lexware-Oberfläche nachsehen, was passiert ist.

## 2. Der Bestand ist der erste Anwendungsfall

Viele Belege liegen längst in Lexware, laut Johannes vor allem über die Lexware-Scan-App eingespielt, von der Lexware-Erkennung vorbelegt und nur halb gut katalogisiert. Der Harness muss deshalb zuerst **vorhandene Belege lesen, bewerten und korrigieren** können, nicht nur neue Belege einspielen. Der Scan-Workflow selbst bleibt, wie er ist: Scannen in der App ist bequem, der Harness setzt danach an.

## 3. Zwei Zugänge: Public API und Browser

Die Public API deckt nur einen Teil der Funktionen ab (siehe [machbarkeit.md](machbarkeit.md)): kein Zugriff auf Kontoumsätze, keine Zuordnungen, kein „Privat bezahlt“, und bei Ausgabenbelegen ist offen, was sich ändern lässt. Wir planen deshalb von Anfang an mit zwei Zugängen:

| Zugang | Wofür | Eigenschaften |
|---|---|---|
| **Public API** | alles, was sie kann: Belege lesen und anlegen, Dateien, Kontakte, Kategorien, Zahlstatus, Webhooks | stabil, dokumentiert, Rate Limit 2/s |
| **Browser** (Automation der Lexware-Weboberfläche in Johannes' eigener, eingeloggter Sitzung) | alles andere: Kontoumsätze lesen, Zuordnungen vornehmen und auflösen, Belege korrigieren, die die API nicht ändern lässt | mächtiger, aber fragil: Oberfläche kann sich jederzeit ändern |

Regel: **API zuerst, Browser nur für die Lücken.** Jede Browser-Funktion bekommt eine klare Schnittstelle, damit sie durch die API ersetzt werden kann, sobald Lexware sie dort anbietet.

## 4. Eigener MCP-Server als Schnittstelle zum Agenten

Der Agent spricht nicht direkt mit API oder Browser, sondern mit einem eigenen MCP-Server von lex-harness, der lokal beim Nutzer läuft (ein Nutzer, ein Lexware-Konto). Er bündelt beide Zugänge hinter fachlichen Werkzeugen, etwa *offene Belege mit Status zu prüfen*, *Kontoumsätze ohne Zuordnung*, *Beleg korrigieren*. Ob API oder Browser dahintersteckt, ist ein Implementierungsdetail.

Vorbilder aus den Community-Servern (siehe [mcp-server.md](mcp-server.md)): nur lesend als Standard, Trockenlauf vor jedem Schreiben, Protokoll jedes Aufrufs, gestufte Rechte.

## 5. Regeln in Klartext, getrennt vom Code

Das Wissen über das eigene Geschäft (*der Telefonanbieter ist immer Telekommunikation*, *Tankstelle unter X € ist privat*, *sehr große Rechnung vom Steuerberater ist der Jahresabschluss*) steht als lesbare Regeln in Dateien, die der Agent als Prompt bekommt. Dazu kommt eine Plausibilitätsprüfung gegen die eigene Buchungshistorie in Lexware: Weicht ein Beleg stark vom Üblichen ab, fragt der Harness nach, statt zu buchen.

Die Regeln eines echten Nutzers sind private Daten (Lieferanten, Beträge, Gewohnheiten) und gehören **nicht** ins öffentliche Repo. Das Repo liefert Format, Beispiele und Code; die eigenen Regeln liegen in einem ausgeschlossenen Verzeichnis oder außerhalb des Repos.

## 6. Mensch gibt frei

Schreiben in Lexware geschieht nur nach Freigabe, bis eine Regel ausdrücklich als *darf automatisch* markiert ist. Festgeschriebene Buchungen sind nach GoBD nicht rücknehmbar, deshalb nie automatisch festschreiben.

## Offene Fragen zur Architektur

1. Was sagen die Nutzungsbedingungen von Lexware Office zur Automation der Weboberfläche? Vor dem ersten Browser-Baustein lesen und hier festhalten.
2. Wie läuft die Anmeldung für den Browser-Zugang (Zwei-Faktor, Sitzungsdauer), und wie bleibt die Sitzung lokal beim Nutzer, ohne dass Zugangsdaten im Harness landen?
3. Wie erscheinen Belege aus der Scan-App in der API (Status, Dateien, welche Felder vorbelegt)?
4. Lässt sich die Weboberfläche über ihre eigenen internen Datenabrufe lesen statt über das Klicken durch Seiten? Robuster, aber ebenso undokumentiert.
