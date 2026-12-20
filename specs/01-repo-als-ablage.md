# Spec 01 – USC-Dokumente und Fanshop-App im GitHub-Repo

Version 1.0 · 20.12.2026 · Status: abgestimmt (Thomas, 20.12.), umgesetzt 20.12.2026 (PR 1 gemerged, Hinweis in den Claude Docs gesetzt), Projektanweisung ergänzt 20.12.; Kopie im Leitstand-Repo gemerged (thomasvonvogel/leitstand#3). Abgeschlossen

## Ziel
Spec, Vorlagen und später der Code der Fanshop-App liegen versioniert in einem privaten GitHub-Repo von Thomas. Jede Änderung ist nachvollziehbar (wer, wann, was). Inhaltliche Änderungen gibt Thomas mit einem Merge frei. Muster ist Leitstand-Spec 09.

## Ausgangslage (geprüft 20.12.)
- Der Projektordner enthält nur UPGRADE-NOTES.md. Es gibt keine Specs, Prompts oder Vorlagen als Datei.
- Die Spec der Fanshop-App liegt als Claude Doc „USC Fanartikel-App – Startspezifikation“ (Revision 34, letzte Änderung am 27.10.2026): https://claude.ai/artifact/UMDcTxvMVZPyu7Q8WkqL51
- Die Vorlage für Kami liegt als Claude Doc „USC-Fanartikel über einen Händler – Vorschlag“: https://claude.ai/artifact/1MX864wHvB2PGU3iLkNTMM
- Die Datei pull_request_template.md gibt es nur als Anhang im Original-Chat „USC Fanshop-App Projekt“ (Nachricht 61).
- Code der App gibt es noch nicht, auch nicht in den Repos leitstand, agent-lab und my-agentclinic.
- In diesem Projekt laufen keine geplanten Aufgaben und keine Mac-Aufgaben. Kein Lauf liest zur Laufzeit aus dem Projektordner.

## Entscheidungen Thomas (20.12.)
- E1 Das Repo gehört Thomas (Konto thomasvonvogel), nicht einer Vereins-Organisation.
- E2 Der Nachweis für die Bewerbung (Loop-Protokoll, Kennzahlen) darf ins Repo.
- E3 Das Repo ist maßgeblich, auch für die Spec der Fanshop-App.
- E4 Ausgefüllte Vorlagen werden versioniert.
- E5 Das Startsignal für den Bau (Zusage von Fabshirts, Freigabe durch Kami) wird später geklärt. Das Repo wird unabhängig davon angelegt.
- E6 Beträge aus der Vereinskasse werden in Vorlagen im Repo durch „[Betrag]“ ersetzt. Die echten Werte bleiben nur im jeweiligen Claude Doc.
- E7 Die Claude Docs bekommen nach dem Export oben den Hinweis nach R5.
- E8 Außer der Vorlage für Kami kommen keine weiteren ausgefüllten Vorlagen ins Repo.
- E9 Die Kürzungen nach R9 und der Inhalt der Spec sind so in Ordnung.
- E10 Der Strategietext „Mission Possible – 2030“ kommt später als Markdown dazu (R3).

## Anforderungen
- R1 Repo: thomasvonvogel/usc-braunschweig, privat, ohne weitere Mitglieder, Standard-Branch main.
- R2 Inhalt beim Start:
  - README.md mit Zweck, Ablauf und dem Hinweis, dass es keinen Spiegel gibt (R8)
  - protokoll.md mit Entscheidungen mit Datum, neueste oben
  - specs/01-repo-als-ablage.md (diese Datei)
  - specs/02-fanshop-app.md als Markdown-Export des Claude Docs, inhaltlich unverändert bis auf die Kürzungen nach R9
  - vorlagen/ für ausgefüllte Vorlagen als Markdown, Dateiname JJJJ-MM-kurzname.md, zum Start vorlagen/2026-10-kami-fanartikel-haendler.md
  - .github/pull_request_template.md aus dem Original-Chat
- R3 Inhalt später: mit dem Start des Baus CLAUDE.md (Leitplanken für den Agenten), app/, tests/, .github/workflows/ und nachweis/ (Loop-Protokoll und Kennzahlen). Unabhängig davon strategie/mission-2030.md als reiner Text (ohne Deck, Beträge als „[Betrag]“), per eigenem PR.
- R4 Nicht ins Repo:
  - Workshop-Decks und PDFs (Mission Possible – 2030, Prüfung Vereinsticket)
  - WhatsApp-Texte und Mailentwürfe
  - Memory, das Sheet Leitstand und die Belegeingang-Ablageliste
  - Mitglieder- und Spielerdaten, Ticketing- und Vereinsticket-Abrechnungen, Sponsorenzahlen
  - Zugangsdaten zu Webhoster (KAS), Atlassian und GitHub, auch nicht als Bild oder Hinweis auf eine Mail
  - echte Bestellexporte von Fabshirts mit Namen. Testdaten sind immer erfunden.
- R5 Maßgeblich für Text und Struktur ist der Branch main. Echte Beträge stehen nur im Claude Doc (E6). Nach dem Export bekommen die beiden Claude Docs oben einen Hinweis: „Text maßgeblich in GitHub thomasvonvogel/usc-braunschweig. Hier nur echte Beträge pflegen.“ (E7)
- R6 Änderungsablauf: je Vorhaben ein Branch. Für Specs und Vorlagen heißt er spec/NN-kurzname, für die App feat/kurzname. Der Pull Request enthält die Änderung, einen Protokolleintrag und bei der App die Testergebnisse. Thomas merged, der Merge ist die Freigabe. Claude merged nie selbst.
- R7 Ohne PR direkt auf main dürfen nur Kleinigkeiten: Protokoll-Nachträge, Statuszeilen und Tippfehler.
- R8 Spiegel: keiner, weil kein Lauf aus dem Projektordner liest. Kommt später ein geplanter Lauf dazu, der Dateien braucht, wird der Spiegel nach Leitstand-Spec 09 R5 nachgezogen. Threads ohne Repo-Zugriff hängen das Repo bei Bedarf selbst an.
- R9 Datenschutz vor jedem Commit:
  - Suche nach D1: `grep -rnIiE 'passwort|kennwort|\bpin\b|\btan\b|DE[0-9]{2}( ?[0-9]{4}){4} ?[0-9]{2}|[0-9]{9,}' <ordner>`. Jeder Treffer wird angesehen, gekürzt oder entfernt und im PR genannt.
  - Mailadressen Dritter werden entfernt.
  - Personen, die nicht im Vorstand oder im Orga-Team sind, werden nur mit ihrer Rolle genannt.
  - Beträge aus der Vereinskasse in Vorlagen werden durch „[Betrag]“ ersetzt (E6).
  - Vorprüfung vom 20.12. für die Spec der Fanshop-App: keine Treffer nach D1. Gekürzt werden die Mailadresse des Ansprechpartners bei Fabshirts (wird „Ansprechpartner Fabshirts“), der Name des Vermittlers (wird „Empfehlung aus einem Schulshop“) und die Details zur Schule (werden „Referenzshop einer Schule“). Dasselbe gilt für die Vorlage für Kami. Die Namen aus dem Vorstand bleiben.
- R10 Secrets der App (Deploy-Zugang auf die Subdomain, Datenbank) liegen nur als GitHub Secrets vor, nie in Dateien. Der Zugang ist auf die Subdomain beschränkt.
- R11 Projektanweisung: Thomas fügt einen Baustein „Ablage im Repo“ selbst ein. Die Kopie der Anweisung im Leitstand-Repo (projektanweisungen/08-usc-braunschweig.md) wird per PR dort nachgezogen.
- R12 Der Projektordner wird beim Umzug weder gelöscht noch überschrieben. Der Entwurfsordner usc-repo/ wird nach dem Umzug nur mit Thomas' Okay entfernt.

## Umzug (Reihenfolge)
1. Diese Spec abstimmen, Entscheidungen ins Protokoll. Erledigt am 20.12.
2. Erledigt am 20.12.: Thomas legt das Repo leer und privat an (github.com/new, ohne README), gibt der Claude-GitHub-App das Repo frei und bindet es in den Projekteinstellungen ein. Ein Thread hängt es an.
3. Direkt vorher die beiden Claude Docs, den Projektordner und die PR-Vorlage aus dem Original-Chat neu einlesen.
4. Datenschutz-Prüfung nach R9.
5. Erledigt am 20.12.: Erster Commit auf main: README.md, protokoll.md, .github/pull_request_template.md, dazu specs/02-fanshop-app.md und die Vorlage für Kami als unveränderter Export mit Kürzungen nach D1. Die Commit-Nachricht nennt Quelle, Revision und Uhrzeit.
6. Erster PR: diese Spec (v1.0), die Kürzungen nach R9 (Namen, Mailadressen) und der Protokolleintrag. Thomas merged.
7. Hinweis nach R5 in die Claude Docs setzen (E7).
8. Baustein für die Projektanweisung liefern, PR im Leitstand-Repo für projektanweisungen/08, Memory-Notiz anpassen.
9. Meldung an den Leitstand: „Repo thomasvonvogel/usc-braunschweig eingerichtet“.

## Akzeptanzkriterien
- [ ] Das Repo thomasvonvogel/usc-braunschweig existiert, ist privat und hat keine weiteren Mitglieder.
- [ ] Alle Dateien aus R2 liegen auf main.
- [ ] specs/02-fanshop-app.md hat dieselben Abschnitte und Akzeptanzkriterien wie das Claude Doc (Revision im Commit genannt), abgesehen von den Kürzungen nach R9.
- [ ] Keine Datei und kein Inhalt aus R4 im Repo.
- [ ] Die Datenschutz-Prüfung ist im PR dokumentiert, nach D1 ist kein Treffer offen.
- [ ] Der erste PR (Spec 01 v1.0, Kürzungen, Protokoll) ist von Thomas gemerged.
- [ ] Die Claude Docs tragen den Hinweis nach R5.
- [ ] Der Baustein für die Projektanweisung ist geliefert und von Thomas eingefügt.

## Risiken
- Übergabe: Geht die App oder ihr Betrieb später an den Verein, hängen Code, Deployment und Secrets an Thomas' privatem Konto, und der Bewerbungsnachweis liegt im selben Repo. Vor einer Übergabe müssen app/ und nachweis/ getrennt werden, oder der Verein bekommt Zugriff auf das ganze Repo. Ein späteres Trennen mit Versionsgeschichte ist machbar, aber aufwendig.
- Zwei Fassungen der Spec: Wer das Claude Doc nach dem Umzug weiter bearbeitet, erzeugt einen abweichenden Stand. Der Hinweis nach R5 soll das verhindern.
- GitHub ist ein weiterer Dienst, der Namen aus dem Vorstand speichert. Löschen aus der Git-Geschichte ist später aufwendig.

## Ursprüngliche Fragen (alle entschieden am 20.12.)
- F1 Beträge in Vorlagen: E6.
- F2 Hinweis in den Claude Docs: E7.
- F3 Weitere ausgefüllte Vorlagen: E8.
- F4 Kürzungen nach R9: E9.
- F5 Strategietext 2030: E10.
