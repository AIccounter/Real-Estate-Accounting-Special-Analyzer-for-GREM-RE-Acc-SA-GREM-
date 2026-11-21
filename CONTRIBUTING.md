# Mitwirken

Beiträge zur besseren Analyse realwirtschaftlicher Buchungen sind willkommen.

## Schnell starten

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pytest
python src/main.py
```

Der Beispielbericht wird unter `reports/report.txt` erzeugt.

## Gute erste Beiträge

- Fehlende oder irreführende Eingabemeldungen verbessern
- Weitere CSV/XLSX-Validierungen ergänzen
- Währungs-, Budget- oder Cost-Center-Auswertungen hinzufügen
- Testfälle für Excel-Importe und Buchungsvarianten ergänzen
- README und Beispiele in weitere Sprachen übersetzen
- Das Beispielreport-Format verständlicher gestalten

## Pull Requests

1. Repository forken und einen eigenen Branch erstellen.
2. Eine kleine, abgegrenzte Änderung umsetzen.
3. Reproduzierbare Tests oder Beispieldaten ergänzen.
4. `python -m pytest` erfolgreich ausführen.
5. Einen Pull Request mit Problem, Lösung und Testnachweis erstellen.

## Datenschutz

Keine echten Mieterdaten, Rechnungen, Bankdaten oder vertraulichen Exportinformationen veröffentlichen. Synthetische und anonymisierte Daten verwenden.
