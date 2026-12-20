# USC Braunschweig

Specs, ausgefüllte Vorlagen und später der Code der Fanshop-App aus dem Claude-Projekt „USC Braunschweig“ von Thomas von Vogel. Arbeitsweise: Spec-Driven Development. Grundlage ist Spec 01 (specs/01-repo-als-ablage.md).

## Inhalt
- `protokoll.md`: Entscheidungen mit Datum, neueste oben
- `specs/NN-name.md`: je Vorhaben Ziel, Anforderungen, Akzeptanzkriterien, offene Fragen. `specs/02-fanshop-app.md` ist die Spec der Fanshop-App.
- `vorlagen/JJJJ-MM-kurzname.md`: ausgefüllte Vorlagen. Beträge aus der Vereinskasse stehen hier als „[Betrag]“, die echten Werte nur im Claude Doc.
- `.github/pull_request_template.md`: Review-Checkliste für Pull Requests der App
- später: `CLAUDE.md`, `app/`, `tests/`, `.github/workflows/`, `nachweis/`, `strategie/`

## Ablauf
- `main` ist maßgeblich für Text und Struktur.
- Inhaltliche Änderungen: Branch `spec/NN-kurzname` (Specs, Vorlagen) oder `feat/kurzname` (App), Pull Request mit Änderung und Protokolleintrag. Thomas merged, der Merge ist die Freigabe. Claude merged nie selbst.
- Kleinigkeiten (Protokoll-Nachträge, Statuszeilen, Tippfehler) gehen direkt auf `main`.
- Vor jedem Commit: Prüfung auf Zugangsdaten und vollständige Nummern; Mailadressen Dritter entfernen. Zugänge für das Deployment nur als GitHub Secrets.

## Spiegel
Es gibt keinen Spiegel im Projektordner, weil kein geplanter Lauf von dort liest. Threads ohne Repo-Zugriff hängen das Repo bei Bedarf selbst an.
