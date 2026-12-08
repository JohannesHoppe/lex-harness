# Machbarkeit: Wie weit trägt die Public API für lex-harness?

Stand: 2026-12-08. Grundlage: [lexware-public-api.md](lexware-public-api.md), [lexware-automatik.md](lexware-automatik.md), [mcp-server.md](mcp-server.md).

## Kurzfazit

Lexware Office lässt sich für **Belege** gut automatisieren, für **Kontoumsätze** gar nicht. Die Public API deckt Upload, Lesen des OCR-Ergebnisses, Kategorien, Kontakte und Zahlstatus ab, und Webhooks melden neue Belege und Zahlungen. Kontoumsätze und ihre Zuordnung zu Belegen oder Kategorien bleiben in der Lexware-Oberfläche. Genau dort sitzt aber ein Teil von Johannes' Schmerz (Tankstellen-Umsätze).

## Was geht

| Baustein | Wie | Status |
|---|---|---|
| Belege einspielen (Scan, PDF, E-Rechnung-XML) | `POST /v1/files`, liefert Beleg-ID | dokumentiert |
| OCR-Ergebnis von Lexware lesen und prüfen | `GET /v1/vouchers/{id}` nach `voucher.created` (Status `unchecked`) | dokumentiert, Inhalt der OCR-Felder noch unbekannt |
| Eigene Erkennung statt Lexware-OCR | Datei selbst mit einem Modell auslesen, Ergebnis per `PUT` setzen | hängt an offener Frage 1 |
| Kategorie nach eigenen Regeln wählen | Regeln im Harness, Kategorien aus `GET /v1/posting-categories` | dokumentiert |
| Beleg finalisieren (Zu prüfen → offen) | `PUT /v1/vouchers/{id}` mit `voucherStatus: open` | dokumentiert, für Ausgaben unklar (offene Frage 1) |
| Plausibilitätsprüfung gegen Historie | `GET /v1/voucherlist` je Kontakt und Zeitraum, dann Belege im Detail | dokumentiert |
| Erkennen, dass Lexware einen Umsatz zugeordnet hat | Webhook `payment.changed`, `GET /v1/payments/{voucherId}` | dokumentiert |
| Kontakte pflegen (Lieferant mit IBAN, USt-ID) | `/v1/contacts`, verbessert auch Lexwares eigenes Kontakt-Matching | dokumentiert |

## Was nicht geht

- Kontoumsätze lesen, Umsätze Belegen oder Kategorien zuordnen, Zuordnungsvorschläge annehmen oder ablehnen.
- „Privat bezahlt“ setzen, Festschreibung, Kassenbuch, Auswertungen.
- Eigene Regeln in die Lexware-Automatik einspeisen (dort gibt es keine Regeln).

## Wege um die Lücke bei Kontoumsätzen

Grundsatzentscheidung: Wir bauen mit Public API **und** Browser-Automation, gebündelt in einem eigenen MCP-Server (siehe [architektur.md](architektur.md)). Die Wege im Einzelnen, noch nicht untersucht:

1. **Umsätze direkt von der Bank holen** (z. B. FinTS/HBCI oder ein Export/Abruf des Bankkontos), im Harness nach eigenen Regeln bewerten, dann Johannes eine fertige Liste „so zuordnen“ geben, die er in Lexware abarbeitet. Kein Schreibzugriff auf Lexware nötig.
2. **Belege so vorbereiten, dass Lexwares eigenes Matching trifft:** Belegnummer und Notiz so setzen, dass sie im Verwendungszweck auftauchen, Kontakte mit IBAN pflegen, Beträge exakt. Die Hilfe nennt genau diese Kriterien.
3. **Kontrolle im Nachhinein:** Über `payment.changed` jede Zuordnung prüfen, die Lexware oder Johannes vorgenommen hat, und Verdächtiges melden (z. B. ein 15-€-Tankstellenbeleg, der als Betriebsausgabe verbucht ist).
4. **Bedienung der Weboberfläche per Browser-Automation** in der eigenen, eingeloggten Sitzung des Nutzers: Umsätze lesen, zuordnen, Zuordnungen auflösen. Der einzige Weg, der die Lücke wirklich schließt. Fragil, weil die Oberfläche undokumentiert ist; die Nutzungsbedingungen sind vor dem ersten Baustein zu lesen (offene Frage in [architektur.md](architektur.md)).

## Offene Fragen (mit echtem Schlüssel zu klären)

1. **Lassen sich hochgeladene Ausgabenbelege (`purchaseinvoice`) per API von `unchecked` auf `open` setzen?** Referenz sagt allgemein ja, das Cookbook nennt nur Einnahmen als änderbar. Entscheidend für den Harness.
2. Welche Felder füllt die Lexware-OCR in einem `unchecked`-Beleg tatsächlich (Kontakt, Datum, Betrag, Kategorie, Steuer)?
3. Welche Buchungskategorien hat Johannes' Konto (`GET /v1/posting-categories`), gibt es dort eine Kategorie für Privatentnahmen, und wie bildet man „privat bezahlt“ über die API ab, wenn überhaupt?
4. Welche Einzelberechtigungen bietet die Schlüsselverwaltung (nur als Screenshot dokumentiert)? Ideal: ein Lese-Schlüssel für die Analyse, ein getrennter Schreib-Schlüssel.
5. Wie viel Buchungshistorie liefert die `voucherlist` (Jahre zurück), reicht sie für Plausibilitätsprofile je Lieferant?
6. Webhooks brauchen eine öffentlich erreichbare HTTPS-URL. Wo läuft der Harness (lokal mit Tunnel, kleiner Server)? Lexware rät von Polling ab, gelegentliches Abholen über `updatedDateFrom` wäre die Alternative für einen lokalen Betrieb.
7. Wie kommen die Belege heute zu Lexware (Upload in der App, E-Mail-Eingang, App-Scan)? Davon hängt ab, wo der Harness einhakt.

## Nächster Schritt

Mit Johannes: einen API-Schlüssel (zunächst nur lesend, falls die Berechtigungen das hergeben) anlegen, dann die offenen Fragen 2, 3 und 5 lesend klären. Frage 1 erst mit einem Testkonto (kostenlos, 30 Tage) oder einem Testbeleg, nach Freigabe.
