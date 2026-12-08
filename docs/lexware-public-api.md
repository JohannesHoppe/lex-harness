# Lexware Office Public API

Stand: 2026-12-08. Quelle, wenn nicht anders angegeben: offizielle Referenz https://developers.lexware.io/docs/ (Änderungsprotokoll dort zuletzt 11.08.2026).

## Grundlagen

| Thema | Fakt |
|---|---|
| Art | REST, JSON, Gateway unter `https://api.lexware.io`, alle Pfade unter `/v1/` |
| Voraussetzung | Lexware Office **Version XL** („Um die Public API zu nutzen, benötigst du die Lexware Office Version XL.“, [Hilfe-Artikel](https://help.lexware.de/de-form/articles/548863-alles-rund-um-public-api)) |
| Kosten | „Die Nutzung der Lexware Office Public API verursacht keine zusätzlichen Kosten.“ ([Partnerseite](https://www.lexware.de/partner/public-api/)) |
| Authentifizierung | `Authorization: Bearer {apiKey}` |
| Schlüssel anlegen | https://app.lexware.de/addons/public-api (in der App: Erweiterungen → „Weitere Apps“ → Public API → „API-Schlüssel erstellen“). Der Schlüssel wird nur einmal angezeigt. |
| Mehrere Schlüssel | möglich, je Benutzer, mit Namen |
| Berechtigungen | entweder „alle Berechtigungen“ oder einzeln gewählte Bereiche (z. B. Lesen/Schreiben für Kontakte und Rechnungen). Nachträglich nicht änderbar, dann neuen Schlüssel anlegen. Die vollständige Liste der Einzelbereiche steht nur in Screenshots der Hilfe, nicht als Text. |
| Laufzeit | höchstens 24 Monate, danach automatisch deaktiviert und gelöscht. „Verlängern“ setzt das Ablaufdatum um 24 Monate weiter. |
| Rate Limit | **2 Anfragen pro Sekunde**, über alle Endpunkte zusammen (Token-Bucket). Bei Überschreitung HTTP 429, Aufruf wird nicht ausgeführt. Lexware empfiehlt clientseitigen Token-Bucket und Backoff mit Puffer. Der Autorisierungsserver hat eigene, nicht veröffentlichte Limits und sperrt bei Dauerbeschuss vorübergehend bis dauerhaft. |
| Paging | `page` (ab 0), `size` (Standard 25, je nach Endpunkt max. 100 oder 250), `sort`. Suchfenster höchstens 10.000 Einträge, sonst „Maximum search window size exceeded“. |
| Optimistic Locking | Ressourcen tragen `version`. PUT nur mit aktueller Version, sonst HTTP 409 → neu lesen, zusammenführen, erneut senden. |
| Testkonten | kostenlos, 30 Tage gültig, Funktionsumfang XL mit Ausnahmen ([Cookbook Public API](https://developers.lexware.io/cookbooks/public-api/)) |
| Statusseite | https://status.lexware.de (E-Mail-Benachrichtigung abonnierbar) |

Zusätzlich gibt es deutschsprachige „Kochbücher“: https://developers.lexware.io/cookbooks/ (u. a. [Buchhaltung](https://developers.lexware.io/cookbooks/bookkeeping/), [Public API](https://developers.lexware.io/cookbooks/public-api/)).

## Endpunkte

Alle Pfade relativ zu `https://api.lexware.io`.

### Buchhaltung (für lex-harness zentral)

| Methode und Pfad | Zweck |
|---|---|
| `POST /v1/files` (multipart, `type=voucher`) | Belegdatei hochladen: pdf, jpg, png, xml, max. 5 MB. Antwort 202 mit Datei-ID **und Beleg-ID**. Der Beleg landet in „Zu prüfen“. |
| `GET /v1/files/{id}` | Belegdatei herunterladen. Mit `Accept: application/xml` die XML einer E-Rechnung. |
| `POST /v1/vouchers` | Buchungsbeleg anlegen (Status `open` oder `unchecked`) |
| `GET /v1/vouchers/{id}` | Buchungsbeleg lesen, inkl. Positionen, Kategorien, Dateien |
| `PUT /v1/vouchers/{id}` | Buchungsbeleg ändern (Einschränkungen siehe unten) |
| `POST /v1/vouchers/{id}/files` | Datei an bestehenden Beleg hängen |
| `GET /v1/voucherlist` | Metadaten aller Belegarten filtern: `voucherType` und `voucherStatus` Pflicht (auch `any`), optional `archived`, `contactId`, `voucherDateFrom/To`, `createdDateFrom/To`, `updatedDateFrom/To`, `voucherNumber`. Seitengröße bis 250. |
| `GET /v1/posting-categories` | alle Buchungskategorien mit `id`, `name`, `type` (`income`/`outgo`), `contactRequired`, `splitAllowed`, `groupName` |
| `GET /v1/payments/{voucherId}` | Zahlstatus eines Belegs: `openAmount`, `paymentStatus` (`balanced`, `openRevenue`, `openExpense`), `paidDate`, `paymentItems` mit Typ (u. a. `partPaymentFinancialTransaction` = Zahlung über ein Bankkonto, `partPaymentCashBox`, `manualPayment`) |

### Stammdaten und Referenz

| Methode und Pfad | Zweck |
|---|---|
| `GET/POST /v1/contacts`, `GET/PUT /v1/contacts/{id}` | Kontakte (Kunden, Lieferanten). Filter `email`, `name` (Teilstring, mind. 3 Zeichen, `_` und `%` wirken als Platzhalter), `number`, `customer`, `vendor` |
| `GET/POST /v1/articles`, `GET/PUT/DELETE /v1/articles/{id}` | Artikel |
| `GET /v1/profile` | Organisation, u. a. Steuerart, Kleinunternehmer, `businessFeatures`, `distanceSalesPrinciple` |
| `GET /v1/countries`, `GET /v1/payment-conditions`, `GET /v1/print-layouts` | Referenzdaten |

### Ausgangsbelege (Vertrieb)

Rechnungen, Gutschriften, Angebote, Auftragsbestätigungen, Lieferscheine, Mahnungen, Abschlagsrechnungen (nur lesen), Serienrechnungs-Vorlagen (nur lesen). Muster jeweils `POST /v1/{art}[?finalize=true]`, `GET /v1/{art}/{id}`, `GET /v1/{art}/{id}/file` (PDF bzw. XRechnung), Folgebelege über `?precedingSalesVoucherId=`. Für lex-harness vorerst nicht im Fokus.

### Webhooks

`POST/GET/DELETE /v1/event-subscriptions`. Ereignisse u. a.:

- `voucher.created`, `voucher.changed`, `voucher.deleted`, `voucher.status.changed`
- `payment.changed`: „The payment of a bookkeeping or sales voucher has changed due to a manual payment or a transaction assignment.“ Damit erfahren wir, wenn Lexware (oder Johannes) einen Bankumsatz einem Beleg zugeordnet hat.
- `contact.*`, `article.*`, `invoice.*`, `credit-note.*` usw.
- `token.revoked`: API-Verbindung getrennt bzw. Schlüssel gelöscht.

Jeder Webhook trägt eine RSA-SHA512-Signatur im Header `X-Lxo-Signature` (öffentlicher Schlüssel in der Referenz). Die Callback-URL braucht ein einwandfreies HTTPS-Zertifikat („Grade A und besser“), Zustellung mit Wiederholungen innerhalb von 48 Stunden, tote Abos werden automatisch beendet. Das Cookbook sagt: „Polling von Ressourcen ist unbedingt zu vermeiden.“

## Lebenszyklus eines hochgeladenen Belegs

Aus der Referenz (Abschnitte Files und Vouchers):

1. `POST /v1/files` mit `type=voucher` → HTTP 202, `id` der Datei und `voucherId`.
2. Der Beleg ist sofort über `GET /v1/vouchers/{voucherId}` lesbar, zunächst im Status **`blank`**: Die Texterkennung (OCR) läuft asynchron. `blank` ist nur lesbar und soll ignoriert werden.
3. Nach der OCR wechselt der Status auf **`unchecked`** („Zu prüfen“), dann feuert `voucher.created`. Danach können weitere `voucher.changed` durch Nachverarbeitung folgen.
4. Aus `unchecked` geht es per `PUT` mit vollständigen Daten auf **`open`**, also verbucht. Laut Änderungsprotokoll vom 14.07.2026: „Updating unchecked vouchers is restricted to status transitions to open.“ Ein `unchecked`-Beleg lässt sich also nicht halb korrigieren und als „Zu prüfen“ liegen lassen, nur vollständig finalisieren.
5. Weitere Statuswechsel (`paid`, `transferred`, `sepadebit` …) sind über die API nicht setzbar, sie entstehen durch Zahlungen bzw. Zuordnungen in Lexware.

Weitere Fakten:

- Doppelte Dateien erkennt Lexware an einer Prüfsumme und gibt die bestehende Datei- und Beleg-ID zurück.
- Pflichtfelder für `open`: `type`, `voucherNumber`, `voucherDate`, `totalGrossAmount`, `totalTaxAmount`, `taxType`, Kontakt (`contactId` oder `useCollectiveContact`), `voucherItems` (je `amount`, `taxAmount`, `taxRatePercent`, `categoryId`). Beträge werden nach der „Spaltenmethode“ validiert, Abweichungen ergeben Validierungsfehler.
- Belegtypen: `salesinvoice`, `salescreditnote`, `purchaseinvoice`, `purchasecreditnote`. Positionen sind nach Steuersatz gruppiert, nicht nach Artikeln.
- Netto-Belege im Status `unchecked` lassen sich nicht anlegen; Lösung: brutto übermitteln oder direkt `open`.
- Steuersätze: „Lexware unterstützt nur die Währung EUR sowie die Steuersätze 0%, 5%, 7%, 16% & 19%.“ ([Cookbook Buchhaltung](https://developers.lexware.io/cookbooks/bookkeeping/))
- Wer beim Update eine Datei-ID weglässt, löscht die Datei endgültig.
- Deeplinks für den Menschen: `https://app.lexware.de/permalink/vouchers/view/{id}` und `.../edit/{id}`, neue Uploads unter `.../permalink/files/view`.

## Änderbarkeit von Belegen

Das [Cookbook Buchhaltung](https://developers.lexware.io/cookbooks/bookkeeping/) sagt: „Unsere Public API bietet eine Möglichkeit zum Ändern von Belegen des Typs Einnahmen & Einnahmen-Minderungen an.“ Änderungen werden verhindert, wenn der Beleg

- als „Privat bezahlt“ markiert wurde,
- mit einer Banktransaktion verknüpft wurde,
- mit einer Kassenbuch-Buchung verknüpft wurde,
- festgeschrieben wurde.

Dann antwortet `PUT /v1/vouchers/{id}` mit HTTP 406 oder 409.

**Widerspruch, offen:** Die Referenz erlaubt den Übergang `unchecked` → `open` allgemein, das Cookbook nennt nur Einnahmen als änderbar. Ob wir hochgeladene Ausgabenbelege (`purchaseinvoice`) per API finalisieren können, muss ein Test mit echtem Schlüssel zeigen. Das ist die wichtigste offene Frage für den Harness, siehe [machbarkeit.md](machbarkeit.md).

## Was die API nicht kann

In der gesamten Referenz gibt es **keinen Endpunkt für Bankkonten, Kontoumsätze oder Zuordnungen** (Suche nach „transaction“, „bank“ ergibt nur die oben genannten Erwähnungen im Webhook `payment.changed`, im Payments-Endpunkt und in Statusbeschreibungen). Folgen:

- Kontoumsätze lassen sich nicht auslesen.
- Ein Umsatz lässt sich nicht per API einem Beleg oder einer Kategorie zuordnen, Zuordnungsvorschläge lassen sich weder lesen noch annehmen oder ablehnen.
- „Privat bezahlt“ lässt sich nach Lage der Doku nicht setzen.
- Sichtbar ist nur das Ergebnis einer Zuordnung: `payment.changed` und `GET /v1/payments/{voucherId}` mit `paymentItems`.

Außerdem keine Endpunkte für Kassenbuch, Festschreibung, Auswertungen (EÜR, UStVA) oder Steuerberater-Export.
