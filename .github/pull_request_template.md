# Pull Request: [Funktion, z. B. F4 Bestellexport importieren]

## Vom Agenten auszufüllen

**Funktion und Kriterien:** F_ / AK _._ bis AK _._

**Zusammenfassung in einfachem Deutsch:**
Was wurde geändert, und warum? Höchstens fünf Sätze, ohne Fachjargon.

**Nachweis je Akzeptanzkriterium:**

| Kriterium | Test | Ergebnis |
| --- | --- | --- |
| AK _._ | `test_AK_…` | grün |

**Gegenprobe für kritische Kriterien** (Datenschutz, Anmeldung, Löschung):
Welcher Code-Teil wurde testweise entfernt, und welcher Test wurde dadurch rot?

**Loops bis grün:** _ (Dauer: _ Minuten)

**Geänderte Datenbankstruktur:** SQL der Änderung oder „keine“

**Neue Pakete oder externe Dienste:** Liste oder „keine“ (Leitplanke A4)

**Risiken und nicht Getestetes:**

---

## Von Thomas zu prüfen

- [ ] **Umfang:** Nur diese eine Funktion geändert, nichts außerhalb des Auftrags. Spezifikation unverändert (A6).
- [ ] **Tests:** Zu jedem Kriterium gibt es einen Test, und er prüft, was im Kriterium steht. Kein Test gelöscht oder abgeschwächt.
- [ ] **Automatische Prüfung:** GitHub Actions ist grün.
- [ ] **Gegenprobe:** Für kritische Kriterien nachvollziehbar belegt.
- [ ] **Daten per SQL:** Keine Felder für Anschrift oder Zahlung. Stimmen ohne Personendaten. Löschung wirkt, falls betroffen. Keine echten Personendaten in Testdaten (A3).
- [ ] **Sicherheit:** Keine Zugangsdaten im Code (A5). Interne Seiten nur mit Anmeldung erreichbar.
- [ ] **Selbst durchgespielt:** Auf der Test-Subdomain mit dem Handy, bei F5 auch im Flugmodus.
- [ ] **Gutachter-Agent:** Befunde gelesen, jeder erledigt oder begründet verworfen.
- [ ] **Kennzahlen:** Loops, Durchlaufzeit und im Review gefundene Fehler im Loop-Protokoll eingetragen.

## Entscheidung

- [ ] Merge
- [ ] Nachbesserung mit konkretem Hinweis an den Agenten
- [ ] Spezifikation präzisieren, dann neuer Auftrag
