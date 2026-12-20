# USC Fanartikel-App – Startspezifikation

Oct 25, 2026 · @Thomas von Vogel

## Zielbild und Zweck

Bestellt und bezahlt wird ausschließlich im Vereinsshop des Händlers. Die App deckt ab, was davor und danach passiert und was der Shop nicht leistet: herausfinden, was gefragt ist, am Stand informieren, die Ware sicher an die richtige Person übergeben und dem Verein den Überblick geben. Der Verein verkauft nichts, kassiert nichts und verdient nichts.

**Der Mehrwert der App gegenüber dem Händler-Shop allein**

| Aufgabe | Nur mit Händler-Shop | Mit der App |
| --- | --- | --- |
| Nachfrage kennen, bevor produziert wird | Das Sortiment wird geschätzt | Fans stimmen über Ideen und Entwürfe ab, bevor sie entwickelt werden. Der Verein sieht, was gefragt ist |
| Informieren am Stand | Shop-Link auf einem Zettel | QR-Code führt zu Artikeln, Bestellzeitraum, Abholtermin und dem Hinweis, wer verkauft |
| Ausgabe am Spieltag | Papierliste und Kisten mit Namen, unklar was schon abgeholt ist | Ausgabeliste je Spieltag, Übergabe gegen Bestellnummer und Namen, jede Ausgabe mit Zeitpunkt nachvollziehbar |
| Überblick für den Verein | Zahlen liegen nur beim Händler | Auswertung über alle Aktionen: Interesse, Bestellungen, Größen, Abholquote, als Grundlage für Sortiment und Vorstand |

- **Ziel:** Jugendliche und Fans identifizieren sich stärker mit dem USC, und der USC wird in Braunschweig sichtbarer, etwa wenn USC-Kleidung in der Schule getragen wird.
- **Start:** Marke USC, Volleyball zuerst, ein Stand bei den Heimspielen der 1. Herren. Ob andere Abteilungen folgen, entscheidet der Gesamtvorstand später.
- **Händler:** Kandidat ist die FabShirts GmbH aus Braunschweig, die für Schulen wie die HvF zeitlich begrenzte Shop-Aktionen betreibt. Bei der HvF verkauft bisher die Schule. Laut Frank Ströbl betreibt Fabshirts aber auch Shops, die direkt bei Fabshirts bezahlt werden, und die HvF plant das für ihren Jubiläumsball. Für den USC muss Sebastian Schräer das bestätigen.
- **Kein Gewinnziel:** Der Gewinn bleibt beim Händler, der Verein erhebt keinen Aufschlag.
- **Bestellen:** passiert nur im Händler-Shop. Die App leitet dorthin weiter und erfährt von Bestellungen erst über den Export nach Aktionsende.
- **Entwicklungsansatz:** spezifikationsgetrieben mit KI-Agenten. Diese Spezifikation ist die Grundlage, die Agenten bauen und testen gegen ihre Akzeptanzkriterien.

## Geschäftsmodell und Rollen

Der Händler betreibt einen USC-Vereinsshop, verkauft, kassiert, produziert und liefert gebündelt an den Verein. Der Verein zeigt Muster am Stand, verteilt den QR-Code und gibt die Ware am Spieltag aus. Er bestellt nie im eigenen Namen.

**Ablauf für Pullover und Shirts**

1. Verein und Händler legen eine Aktion fest, etwa drei Wochen rund um die Heimspiele.
2. Am Stand liegt ein Anprobeset: jeder Artikel in jeder Größe. Bei unserem kleinen Sortiment ist das gut machbar, abgestimmt mit Fabshirts. Der Käufer scannt den QR-Code, bestellt und bezahlt im Händler-Shop auf seinem Handy.
3. Nach Aktionsende produziert der Händler gesammelt, laut Fabshirts meist 7 bis 14 Werktage nach Freigabe.
4. Der Händler liefert gebündelt an den Verein, jedes Teil mit dem Namen des Bestellers beschriftet, wie heute bei der HvF, und schickt den Bestellexport.
5. Die Helfer geben die Ware am nächsten oder übernächsten Spieltag aus.

**Ablauf für Mützen (falls der Händler mitmacht)**

Der Händler stellt eine kleine Menge als Kommissionsware an den Stand. Der Käufer bezahlt im Händler-Shop, zeigt die Bestätigung und bekommt die Mütze sofort. Durch die Vereinskasse geht kein Bargeld.

| Rolle | Wer | Aufgabe |
| --- | --- | --- |
| Käufer | Fans, Mitglieder, Eltern für Jugendliche | bestellt und bezahlt im Händler-Shop, holt am Spieltag ab |
| Standhelfer | Orga-Team 1. Herren | zeigt Muster, gibt Ware aus und hakt in der App ab |
| Koordinator | Thomas, vorerst | stimmt Aktionen mit dem Händler ab, importiert den Export, wertet aus |
| Händler | Kandidat: FabShirts GmbH, Braunschweig | Shop, Verkauf, Zahlung, Produktion, gebündelte Lieferung |
| Vorstand | Kaminski, Kassenwart Oliver Koslowski-Schäfer | Modell und Logo-Nutzung freigeben, Vereinbarung mit dem Händler |

*Diagram: Bestellung und Zahlung laufen direkt beim Händler (Fluss von Bestellung, Ware und Geld)*

Bestellung, Vertrag und Geld laufen beim Händler. Über den USC laufen nur Information und Ware.

## Abgrenzung

Die App ist weder Shop noch Bestellplattform. Bewusst nicht enthalten:

- keine Bestellannahme, kein Zahlungseingang, keine Zahlungsdaten
- keine Weiterleitung von Bestellungen an den Händler: Der Verein bestellt nie im eigenen Namen
- keine Preise und kein Aufschlag: Preise stehen nur im Händler-Shop
- keine Lagerhaltung: Kommissionsware bleibt Eigentum des Händlers
- keine Retouren und Reklamationen, die laufen über den Händler
- kein Kundenkonto und kein Login für Käufer, kein Import von Mitgliederdaten
- keine Einbindung in die Vereins-App im ersten Schritt: QR-Code mit Webseite genügt

## Plattform

Die App ist eine Web-App, keine native App für Apple oder Android. Fans kommen per QR-Code direkt im Browser an, ohne Installation, und bestellt wird ohnehin im Web-Shop des Händlers.

- **Ein Code für alle Geräte:** Handy zuerst für Fans und Standhelfer, dazu Tablet am Stand und Laptop für den Koordinator. Die Oberfläche passt sich der Bildschirmgröße an.
- **Installierbar ohne App Store:** Helfer legen die App über „Zum Home-Bildschirm“ als Symbol ab. Keine App-Store-Konten, Gebühren oder Prüfprozesse.
- **Offline am Stand:** Die Ausgabeliste funktioniert auch ohne Netz in der Halle und synchronisiert später (Kriterien unter F5).
- **Browser:** aktuelles Safari auf iPhone und iPad, aktuelles Chrome auf Android, gängige Desktop-Browser.
- **Betrieb:** Hosting beim bestehenden ALL-INKL-Vertrag des Vereins in Deutschland, auf einer eigenen Subdomain, Vorschlag fanshop.usc-bs.de. Umsetzung in PHP 8 mit MySQL. Deployment über GitHub Actions per SSH oder SFTP, erst nach Freigabe (A1).
- **R9 Gerätespeicher:** Namen liegen auf Helfergeräten nur für den Ausgabe-Spieltag und werden danach vom Gerät gelöscht.

## Leitplanken

Die Leitplanken gelten für jede Funktion. Ein Test, der eine Leitplanke verletzt, darf nicht grün werden.

**Fachlich und rechtlich**

- **R1 Verkäufer:** Der Händler ist auf der Infoseite und in jedem Hinweis als Verkäufer genannt. Der Verein tritt nie als Besteller oder Verkäufer auf.
- **R2 Kein Geld:** Die App nimmt kein Geld an und speichert keine Zahlungsdaten. Kommissionsware wird nur gegen eine Zahlungsbestätigung aus dem Händler-Shop ausgegeben.
- **R3 Kein Aufschlag:** Preise kommen ausschließlich aus dem Händler-Shop. Die App zeigt keine eigenen Preise.
- **R4 Datensparsamkeit:** Die Interessensabfrage ist anonym. Aus dem Bestellexport übernimmt die App nur Bestellnummer, Name, Artikel, Größe und Ausgabe-Spieltag.
- **R5 Minderjährige:** Bestellungen von Minderjährigen regelt der Händler in seinem Shop. Die App erhebt kein Alter.
- **R6 Löschung:** Namen werden nach der Ausgabe gelöscht, Vorschlag: nach 30 Tagen. Auswertungen bleiben nur anonym erhalten.
- **R7 Transparenz:** Die Infoseite erklärt kurz, dass Bestellung und Zahlung beim Händler laufen und der Verein nur ausgibt.
- **R8 Kein Tracking:** keine Tracking-Cookies, keine Analyse- oder Werbeskripte von Dritten.

**Für den KI-Agenten**

- **A1 Freigabepunkt:** Der Agent arbeitet nur auf einem Entwicklungszweig. Was live geht, gebe ich frei.
- **A2 Tests zuerst:** Jede Funktion beginnt mit Tests aus ihren Akzeptanzkriterien, der Code folgt danach.
- **A3 Testdaten:** keine echten Personendaten in Tests, Logs oder Beispieldaten, nur erzeugte Testdaten.
- **A4 Keine neuen Dienste:** keine zusätzlichen externen Dienste, Pakete mit Netzwerkzugriff oder Skripte ohne Freigabe.
- **A5 Geheimnisse:** Zugangsdaten nur als Umgebungsvariablen, nie im Code.
- **A6 Widerspruch:** Widersprechen sich Spezifikation und Test, hält der Agent an und fragt nach. Er ändert die Spezifikation nicht selbst.
- **A7 Abbruch:** Nach fünf Loops ohne grüne Tests hält der Agent an und legt das Problem vor.
- **A8 Protokoll:** Jeder Loop wird protokolliert: Funktion, Loop-Nummer, Testergebnis, Dauer.

## Funktionen und Akzeptanzkriterien

Sechs Funktionen bilden den ersten Umfang. Bestellen selbst gehört nicht dazu, das läuft im Händler-Shop. Jedes Kriterium wird zu mindestens einem automatischen Test.

**F1 Aktionen und Artikel pflegen (Koordinator)**

- **AK 1.1** Gegeben ein angelegter Händler. Wenn der Koordinator eine Aktion mit Start, Ende, Shop-Link und Ausgabe-Spieltag speichert, dann erscheint sie als geplant oder laufend.
- **AK 1.2** Gegeben eine Aktion ohne Shop-Link oder ohne Ausgabe-Spieltag. Wenn der Koordinator sie speichern will, dann lehnt die App das mit einer Meldung ab.
- **AK 1.3** Gegeben eine Aktion. Wenn der Koordinator Artikel mit Bild, Name und Link zur Shopseite hinzufügt, dann erscheinen sie auf der Infoseite, ohne Preis.
- **AK 1.4** Gegeben ein Entwurf ohne Shop-Link. Wenn der Koordinator ihn als Idee mit Bild und kurzer Beschreibung anlegt, dann erscheint er nur in der Ideenabfrage, mit dem Hinweis „noch nicht bestellbar“.

**F2 Infoseite am Stand (Käufer)**

- **AK 2.1** Gegeben eine laufende Aktion. Wenn ein Käufer den QR-Code öffnet, dann sieht er die Artikel, den Hinweis „Verkauf und Zahlung durch \[Händler\]“, das Aktionsende und den Ausgabe-Spieltag.
- **AK 2.2** Gegeben eine laufende Aktion. Wenn der Käufer einen Artikel antippt, dann öffnet sich die Seite des Artikels im Händler-Shop.
- **AK 2.3** Gegeben keine laufende Aktion. Wenn ein Käufer den QR-Code öffnet, dann sieht er „Gerade keine Bestellaktion“, den nächsten Termin, falls bekannt, die Ideen zur Abstimmung und keine Shop-Links.

**F3 Interessensabfrage für Ideen und Aktionsartikel (Käufer)**

- **AK 3.1** Gegeben eine geplante Aktion. Wenn ein Käufer bei einem Artikel „Hätte ich gern“ und eine Größe wählt, dann zählt die App eine Stimme für Artikel und Größe.
- **AK 3.2** Gegeben eine Idee. Wenn ein Käufer „Hätte ich gern“ wählt, dann zählt die App eine Stimme für die Idee. Die Größe ist dabei freiwillig.
- **AK 3.3** Gegeben eine Stimme. Wenn sie gespeichert wird, dann enthält sie weder Name noch Kontakt noch IP-Adresse.
- **AK 3.4** Gegeben dasselbe Gerät. Wenn es mehrfach für denselben Artikel oder dieselbe Idee stimmt, dann zählt die App höchstens eine Stimme, ohne dafür Tracking-Cookies zu setzen.
- **AK 3.5** Gegeben eine Idee mit Stimmen. Wenn der Koordinator sie als Artikel in eine Aktion übernimmt, dann bleiben die bisherigen Stimmen ihr zugeordnet und erscheinen in der Auswertung.

**F4 Bestellexport importieren (Koordinator)**

- **AK 4.1** Gegeben eine beendete Aktion und ein Export des Händlers als CSV. Wenn der Koordinator ihn hochlädt, dann legt die App je Position einen Ausgabeeintrag mit Bestellnummer, Name, Artikel und Größe an, Status „erwartet“.
- **AK 4.2** Gegeben ein Export mit fehlenden Pflichtspalten. Wenn der Koordinator ihn hochlädt, dann lehnt die App ihn ab und nennt die fehlenden Spalten.
- **AK 4.3** Gegeben ein Export, der schon importiert wurde. Wenn er erneut hochgeladen wird, dann entstehen keine doppelten Einträge.
- **AK 4.4** Gegeben ein Export mit Feldern wie Anschrift oder Zahlungsart. Wenn er importiert wird, dann übernimmt die App diese Felder nicht.

**F5 Ausgabe am Spieltag (Standhelfer)**

- **AK 5.1** Gegeben eine gelieferte Aktion. Wenn der Koordinator den Wareneingang bestätigt, dann wechseln alle Einträge auf „geliefert“.
- **AK 5.2** Gegeben Einträge „geliefert“. Wenn der Standhelfer die Ausgabeliste des Spieltags öffnet, dann kann er nach Name und Bestellnummer suchen.
- **AK 5.3** Gegeben ein Eintrag „geliefert“. Wenn der Abholer die Bestellnummer aus der Bestätigungsmail des Händlers und den Namen des Bestellers nennt und beides zum Eintrag passt, dann kann der Standhelfer ihn auf „ausgegeben“ setzen, mit Zeitpunkt. So können auch Eltern für ihre Kinder abholen.
- **AK 5.4** Gegeben Bestellnummer und Name passen nicht zusammen. Wenn der Standhelfer abhaken will, dann lässt die App das nicht zu und verweist auf den Koordinator.
- **AK 5.5** Gegeben Kommissionsware. Wenn der Standhelfer eine Mütze gegen eine Zahlungsbestätigung ausgibt, dann erfasst er die Bestellnummer aus dem Händler-Shop, ohne Namen.

*Offline-Betrieb am Stand*

- **AK 5.6** Gegeben ein Spieltag mit Einträgen „geliefert“. Wenn der Standhelfer die Ausgabeliste vorab mit Netz öffnet, dann speichert die App sie auf dem Gerät.
- **AK 5.7** Gegeben eine gespeicherte Ausgabeliste. Wenn das Gerät offline ist, dann kann der Standhelfer weiter suchen, prüfen und abhaken, und die App zeigt „offline“ und die Zahl der noch nicht übertragenen Änderungen.
- **AK 5.8** Gegeben offline abgehakte Einträge. Wenn das Gerät wieder Netz hat, dann überträgt die App die Änderungen automatisch, mit dem ursprünglichen Zeitpunkt der Ausgabe.
- **AK 5.9** Gegeben zwei Geräte haben denselben Eintrag offline abgehakt. Wenn beide synchronisieren, dann bleibt der Eintrag einmal „ausgegeben“ mit dem früheren Zeitpunkt, und der Koordinator erhält einen Hinweis auf eine mögliche Doppelausgabe.
- **AK 5.10** Gegeben ein vergangener Ausgabe-Spieltag. Wenn die App auf dem Helfergerät das nächste Mal startet, dann löscht sie die dort gespeicherten Namen.

**F6 Auswertung und Löschung (Koordinator)**

- **AK 6.1** Gegeben eine Aktion mit Stimmen und Bestellungen. Wenn der Koordinator die Auswertung öffnet, dann sieht er je Artikel und Größe Stimmen, bestellte und ausgegebene Stück.
- **AK 6.2** Gegeben ausgegebene oder nicht abgeholte Einträge. Wenn die Löschfrist abgelaufen ist, dann sind die Namen entfernt, die Mengen bleiben.
- **AK 6.3** Gegeben gelöschte Namen. Wenn der Koordinator alte Aktionen auswertet, dann stimmen die Mengen weiter, Namen erscheinen nicht.

## Datenmodell und Status

Sechs Objekte reichen. Namen stehen nur im Ausgabeeintrag und werden dort gelöscht.

| Objekt | Wichtigste Felder | Hinweis |
| --- | --- | --- |
| Händler | Name, Shop-Adresse, Kontakt | Verkäufer im Sinne von R1 |
| Aktion | Händler, Start, Ende, Shop-Link, Ausgabe-Spieltag, Status | geplant, laufend, beendet, geliefert |
| Artikel | Status (Idee oder Aktionsartikel), Aktion, Name, Bild, Beschreibung, Link zur Shopseite, Abteilung | kein Preis; Ideen ohne Aktion und ohne Shop-Link; Abteilung zunächst Volleyball |
| Stimme | Artikel, Größe, Zeitpunkt | anonym, ohne Personendaten |
| Ausgabeeintrag | Aktion, Bestellnummer, Name, Artikel, Größe, Status, Ausgabezeit | Name nach Löschfrist leer |
| Spieltag | Datum, Gegner, Halle | aus dem Spielplan der 1. Herren |

Status eines Ausgabeeintrags:

1. **erwartet:** aus dem Export importiert, Ware noch nicht da
2. **geliefert:** Wareneingang beim Verein bestätigt
3. **ausgegeben:** am Spieltag abgehakt

Was nach zwei Ausgabe-Spieltagen nicht abgeholt ist, wechselt auf **nicht abgeholt**. Wie es dann weitergeht, etwa Nachsendung durch den Händler, ist offen.

## Review je Pull Request

Jede Funktion kommt als eigener Pull Request. Der Agent füllt die Vorlage aus (Datei `.github/pull_request_template.md` im Repository), Thomas prüft Verhalten, Belege und Risiken statt jeder Codezeile.

**Vom Agenten zu liefern:** Zusammenfassung in einfachem Deutsch, Nachweistabelle Kriterium – Test – Ergebnis, Gegenprobe für kritische Kriterien, Zahl der Loops, geänderte Datenbankstruktur als SQL, neue Pakete oder Dienste, Risiken und nicht Getestetes.

- [ ] **Umfang:** nur diese Funktion geändert, Spezifikation unverändert (A6)
- [ ] **Tests:** zu jedem Kriterium ein passender Test, keiner gelöscht oder abgeschwächt
- [ ] **Automatische Prüfung:** GitHub Actions grün
- [ ] **Gegenprobe:** für Datenschutz, Anmeldung und Löschung belegt
- [ ] **Daten per SQL:** keine Anschrift oder Zahlung, Stimmen ohne Personendaten, Löschung wirkt, keine echten Personendaten in Testdaten (A3)
- [ ] **Sicherheit:** keine Zugangsdaten im Code (A5), interne Seiten nur mit Anmeldung
- [ ] **Selbst durchgespielt:** auf der Test-Subdomain mit dem Handy, bei F5 auch im Flugmodus
- [ ] **Gutachter-Agent:** Befunde gelesen, jeder erledigt oder begründet verworfen
- [ ] **Kennzahlen:** Loops, Durchlaufzeit und Review-Fehler eingetragen

Entscheidung am Ende: Merge, Nachbesserung mit konkretem Hinweis oder Spezifikation präzisieren.

## Kennzahlen

Zwei Gruppen laufen ab der ersten Funktion mit: ob die App im Verein trägt, und wie der Entwicklungsprozess läuft.

| Kennzahl | Gruppe | Quelle |
| --- | --- | --- |
| Stimmen je Idee und Artikel | Produkt | Interessensabfrage F3 |
| Bestellte Stück je Artikel und Aktion | Produkt | Bestellexport F4 |
| Verhältnis Stimmen zu Bestellungen | Produkt | Auswertung F6 |
| Anteil abgeholter Bestellungen | Produkt | Status „ausgegeben“ |
| Durchlaufzeit Spezifikation bis Deployment je Funktion | Prozess | Loop-Protokoll A8 |
| Loops bis zu grünen Tests je Funktion | Prozess | Loop-Protokoll A8 |
| Fehler, die erst im Review auffallen | Prozess | Review-Notizen |
| Zeitanteil Spezifizieren, Prüfen, Selbercoden | Prozess | eigene Zeiterfassung |

## Offene Punkte

Kritischer Pfad sind das Gespräch mit Fabshirts und die Freigabe durch Kaminski. Ohne sie stehen Shop, Lieferweg und Exportformat nicht fest.

- [ ] Modell mit Kaminski besprechen (Thomas)
- [ ] Termin mit Sebastian Schräer von Fabshirts vereinbaren (sebastian@fabshirts.de), der Kontakt kam über Frank Ströbl (Thomas)
- [ ] Kernfrage an Fabshirts: Kann Fabshirts selbst Verkäufer sein und direkt kassieren? Laut Frank Ströbl ja, die HvF plant das für ihren Jubiläumsball. Außerdem klären: Vereinsshop und Kosten, Zahlarten, gebündelte Lieferung mit Namen, CSV-Export, Aktionszeiträume, Mindestmengen, Jugendgrößen, Anprobeset in jeder Größe für den Stand (Kauf oder Leihe) (Thomas)
- [ ] Kommissionsware für Mützen: mit Fabshirts und Steuerberater klären (Thomas, Kassenwart)
- [ ] Nutzung des USC-Logos freigeben (Kaminski)
- [ ] Gestaltung der ersten Motive und Startartikel festlegen (offen)
- [ ] Umgang mit nicht abgeholter Ware klären (mit Fabshirts)
- [ ] Löschfrist von 30 Tagen bestätigen (Vorstand)
- [ ] Idee in der Gesamtvorstandssitzung im November vorstellen (Thomas)
- [ ] Einbindung in die Vereins-App für einen späteren Schritt prüfen (Thomas)

* [ ] Im KAS von ALL-INKL prüfen: SSH-Zugang im Tarif, Subdomain mit PHP 8 anlegen, MySQL-Datenbank anlegen (Thomas)
* [ ] Prüfen, ob der Verein mit ALL-INKL schon einen Auftragsverarbeitungsvertrag hat, sonst abschließen (Vorstand)
* [ ] GitHub-Organisation für den USC anlegen, Repository mit Spezifikation und Tests einrichten (Thomas)
