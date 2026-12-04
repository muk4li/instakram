# Verbindlicher Entwicklungsablauf

- Vor Änderungen `git status` und `git fetch origin main` ausführen, den
  Ausgangscommit festhalten und bestehende Nutzeränderungen erhalten. Vorhandenen
  Code und Tests lesen, bevor neue Mechanismen gebaut werden.
- Auf einem Feature-Branch in kleinen, vollständigen Arbeitspaketen arbeiten.
  PR gegen main; kein Force-Push, Merge nur bei grüner CI.
- Ausschließlich synthetische Testdaten. Echte Instagram-Exporte, ZIP/JSON/CSV,
  SQLite-Datenbanken, private Namen/IDs und Secrets niemals committen. Vor jedem
  Commit gestagte Dateiliste und Inhalte prüfen.
- Local-first: Server nur an Loopback (127.0.0.1) binden, keine Cloud-Dienste
  für Exportinhalte, Instagram-Embeds nur nach ausdrücklicher Zustimmung.
- Keine neuen Pflichtabhängigkeiten; Laufzeit bleibt Python-Standardbibliothek.
- Bestehende Datenbanken transaktional und ohne Datenverlust migrieren;
  Ordner-Zuordnungen, Reviews und Feedback erhalten.
- Vor jedem Commit `python -m unittest discover -s tests -v` ausführen und für
  wesentliche Änderungen Regressionstests ergänzen.
- Nichts als fertig, getestet oder plattformkompatibel behaupten, was nicht
  tatsächlich verifiziert ist. Blockierte Schritte offen benennen.
- Statuskopf und relevante TASKS-Einträge lesen, historische Details nur bei Bedarf. Nach Verhaltensänderungen Kopf von `aktuellerStand.md` ersetzen, eine Protokollzeile und betroffene Tasks im selben PR pflegen; README nur bei geänderten Aussagen. Keine Doppelkopien oder zentrale Pflege lokaler Änderungen. Bericht: Ausgangscommit, Änderung, Tests, PR/CI, offene Punkte.

# Übergreifende Architektur

- [Centrality](https://github.com/muk4li/centrality) besitzt die Gesamtarchitektur
  und die Verträge zwischen den Repositories. Bei repoübergreifenden Änderungen
  (z. B. Hub-Anbindung, Auth, Netzwerkbindung, Packaging) die [Centrality-Leseweiche](https://github.com/muk4li/centrality/blob/main/docs/START-HERE.md) nutzen und betroffene Entscheidungen/Verträge lesen; bei Risiko/Widerspruch Kontext erweitern. Lokale Aufgaben brauchen keinen zentralen Vollscan. Für instakram
  selbst bleiben Code, Tests und diese Datei maßgeblich.
- Ist Centrality nicht erreichbar, die Lücke melden und keine grenzverändernden
  Entscheidungen treffen. Keine privaten Centrality-Inhalte hierher kopieren.
