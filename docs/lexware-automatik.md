# Die eingebaute Automatik von Lexware Office

Stand: 2026-12-08. Quellen sind die Artikel im Lexware-Hilfe-Center, jeweils verlinkt. Zitate wörtlich.

Lexware Office automatisiert an zwei Stellen: beim **Erfassen eines Belegs** (Upload, Texterkennung, Vorschläge für Kontakt und Kategorie) und beim **Eintreffen von Bankumsätzen** (Zuordnungsvorschläge und automatisierte Verbuchung). An keiner Stelle lassen sich eigene Regeln hinterlegen.

## 1. Belegerfassung

[Belege richtig erfassen](https://help.lexware.de/de-form/articles/548136-belege-richtig-erfassen):

- Beim Upload wird „automatisch der entsprechende Kunde oder Lieferant als Kontakt ausgewählt bzw. zur Neuanlage vorgeschlagen“.
- Lernen nur über Kontakte: „Durch konsistentes Buchen von hochgeladenen Belegen auf die dazugehörigen gespeicherten Kontakte lernt das System und schlägt zukünftig automatisch die passenden Kontakte vor.“
- Kategorie per Stichwortsuche („Aral“, „Benzin“, Kontonummer). Wie die Kategorie aus dem Belegtext vorbelegt wird, beschreibt die Hilfe nicht.
- Der Steuersatz ist „durch die Art der Ausgabe oder Einnahme vorbelegt“.
- Unvollständige Belege bleiben im Status „Zu prüfen“.

[Intelligente Kontaktvorschläge in der Belegerfassung](https://help.lexware.de/de-form/articles/548041-intelligente-kontaktvorschlage-in-der-belegerfassung): Zeichenketten auf dem Beleg werden mit gespeicherten Kontakten verglichen (Name, USt-ID, IBAN). „Je vollständiger deine hinterlegten Kontaktinformationen, desto präziser funktioniert das Matching.“ Bei Eingangsbelegen nur Lieferanten, bei Ausgangsbelegen nur Kunden.

[Zuordnungsvorschläge in der Belegerfassung](https://help.lexware.de/de-form/articles/10559395-zuordnungsvorschlage-in-der-belegerfassung): Schon im Belegformular schlägt Lexware einen passenden Bankumsatz vor. „Wenn der Bankumsatz passt, dann kannst du die Zuordnung einfach mit Speichern des Beleges übernehmen.“ Kriterien nennt der Artikel nicht.

In der API heißt diese Phase: Status `blank` während der Texterkennung, danach `unchecked` (siehe [lexware-public-api.md](lexware-public-api.md#lebenszyklus-eines-hochgeladenen-belegs)).

## 2. Zuordnungsvorschläge für Bankumsätze

[Zuordnungsvorschläge für deine Bankumsätze](https://help.lexware.de/de-form/articles/548900-zuordnungsvorschlage-fur-deine-bankumsatze): Für neue Umsätze schlägt Lexware einen Beleg oder eine Kategorie vor. Erst „ANNEHMEN“ verbucht.

Kriterien für einen **Belegvorschlag**:

- Zahlart des Belegs „Noch nicht bezahlt“ oder „Wird abgebucht“,
- offener Betrag gleich Umsatzbetrag (auch mit Skonto),
- „Das Belegdatum liegt höchstens 90 Tage vor und höchstens 30 Tage nach dem Datum des Bankumsatzes.“ Stimmt nur der Betrag, gilt ein Fenster von 180 Tagen vorher bis 90 Tage nachher, „Dafür muss der Betrag einzigartig sein“,
- hilfreich: Belegnummer genau im Verwendungszweck („Auch Angaben aus der Notiz des Belegs erkennt Lexware Office im Verwendungszweck.“), gleicher Kontaktname, gleiche Kundennummer.

Weitere Fakten:

- „Zuordnungsvorschläge kannst du nicht ausschalten.“
- Abgelehnte Vorschläge kommen nicht wieder, der Umsatz landet in „Umsätze zuordnen“.
- „ALLE ANNEHMEN“ verbucht höchstens 1.000 Vorschläge auf einmal, die ältesten zuerst.
- Keine Vorschläge für Konten, die als privat markiert sind.

## 3. Personalisierte Zuordnungsvorschläge (das Lernen)

[Personalisierte Zuordnungsvorschläge](https://help.lexware.de/de-form/articles/548927-personalisierte-zuordnungsvorschlage):

- „Lexware Office merkt sich, welcher Kategorie du bestimmte Bankumsätze zuordnest, z. B. die monatliche Kreditrate der Kategorie Darlehen.“
- „Je häufiger du ähnliche Bankumsätze auf dieselbe Weise zuordnest, desto sicherer erkennt Lexware Office das Muster.“
- „Auch aus abgelehnten Vorschlägen lernt Lexware Office“.
- Wirkt nur für neue Umsätze, frühestens ab der nächsten Kontoaktualisierung.
- Personalisierte Vorschläge tragen ein Personen-Symbol neben den drei Sternen, allgemeine Vorschläge (nur Sterne) stammen „aus allen Zuordnungen im System“.
- **„Eigene Regeln für Zuordnungsvorschläge legst du nicht an, auch nicht anhand des Verwendungszwecks.“**
- **„Kein Muster erkennbar: Nicht bei allen Bankumsätzen erkennt Lexware Office ein Muster, z. B. wenn du ähnliche Bankumsätze unterschiedlichen Kategorien zuordnest.“**

Welche Merkmale („ähnlich“) das Lernen nutzt, etwa ob der Betrag eine Rolle spielt, verrät die Hilfe nicht.

## 4. Automatisierte Verbuchung (ohne Bestätigung)

[Automatisierte Verbuchung: alle Optionen im Überblick](https://help.lexware.de/de-form/articles/548086-automatisierte-verbuchung-alle-optionen-im-uberblick). Vier Optionen, einzeln schaltbar unter Finanzen → ⋮ → Finanzen-Einstellungen → Automatisierte Verbuchung:

1. **Geldtransit** zwischen zwei geschäftlichen Girokonten (erkennt keine Umbuchungen zu PayPal oder anderen Zahlungsdienstleistern).
2. **Überweisungen aus Belegen**, nur für das Lexware Geschäftskonto.
3. **Belegvorschläge mit hoher Übereinstimmung** ([Details](https://help.lexware.de/de-form/articles/901848-automatisierte-verbuchung-belegvorschlage-mit-hoher-ubereinstimmung)): nur für in Lexware geschriebene Rechnungen, Belegnummer im Verwendungszweck, Kontakt passt, „Der Betrag muss exakt passen.“ Ausdrücklich nicht: „Eingangsrechnungen und hochgeladene Belege verbucht Lexware Office über diese Option derzeit nicht automatisch.“
4. **Belege aus Partner-Schnittstellen** (ohne Schalter).

Korrektur: „Einen falsch verbuchten Bankumsatz korrigierst du, indem du die Zuordnung auflöst.“ (Finanzen → Umsätze → „Zuordnungen auflösen“).

## Warum das für Johannes nicht reicht

Johannes' Beispiel lässt sich direkt mit der Hilfe erklären:

- **Tankstelle:** 100 € Tanken (Betrieb) und 15 € Kaffee und Brötchen (privat) sind für Lexware „ähnliche Bankumsätze“, die unterschiedlichen Kategorien zugeordnet werden. Laut Hilfe gibt es dann kein Muster, oder das gelernte Muster kippt mit jeder abweichenden Zuordnung. Eine Regel wie „Tankstelle unter 30 € ist privat“ lässt sich nicht anlegen.
- **Telefonanbieter, Steuerberater:** Das Muster „immer dieselbe Kategorie“ lernt Lexware, aber ohne Plausibilitätsprüfung. Eine ungewöhnlich hohe Rechnung des Telefonanbieters bekommt denselben Vorschlag wie die üblichen kleinen, und die Sonderregel „sehr große Steuerberater-Rechnung = Jahresabschluss“ lässt sich nicht ausdrücken.
- **Keine Warnungen:** Die Automatik meldet keine Ausreißer, sie schlägt vor oder schweigt.
- **Kein Einblick:** Welche Merkmale gelernt werden, ist nicht dokumentiert, also auch nicht korrigierbar außer durch weiteres Annehmen und Ablehnen.

Daraus folgt der Ansatz von lex-harness: explizite, lesbare Regeln, Plausibilitätsprüfung gegen die eigene Buchungshistorie, Rückfrage bei Zweifel. Wie viel davon die API zulässt, steht in [machbarkeit.md](machbarkeit.md).
