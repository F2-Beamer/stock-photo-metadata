## v1.0.2

### Änderungen

- Keyword-Limits festgelegt: Adobe Stock max. 49, Shutterstock max. 50 pro Bild. Die Grenze wird ausgeschöpft, die wichtigsten Keywords kommen zuerst.
- Die Editorial-Ausnahme ist entfernt (seit v1.0.1). Bilder mit erkennbarer Anlage oder Eigentum ohne Freigabe werden als `abgelehnt/` einsortiert und nicht als Editorial eingereicht.
- `platform-rules.md`: Shutterstock-Keyword-Limit ist als vom Nutzer bestätigt markiert.

### Stand

- Nicht verifiziert: Shutterstock-Beschreibungslimit (200 Zeichen angenommen), Adobe-Kategorienummern (Stand Trainingswissen).
- Abgelehnte Shutterstock-Keywords sind noch nicht gesammelt.

---

## Erste Version: stock-photo-metadata v1.0.0

Claude-Code-Skill für die Vorbereitung von Stockfotos bei **Adobe Stock** und **Shutterstock**.

### Funktionen

- Englische Metadaten pro Bild: Titel, Beschreibung, Kategorie und Keywords
- Hinweise auf mögliche Releases (Personen, Marken/Logos, Privatgebäude, Kunstwerke, KI-Anteile)
- CSV-Dateien für den Bulk-Upload:
  - `adobe-stock-upload.csv`
  - `shutterstock-metadaten.csv`
- Vorsortierung von Bildern in `angenommen/` und `abgelehnt/` mit einer Begründung pro Bild. Dateien werden verschoben, nicht überschrieben.
- Plattformwerte getrennt in `platform-rules.md`, damit sie bei Änderungen an einer Stelle gepflegt werden können

### Stand

- Die CSV-Formate beider Plattformen sind durch erfolgreiche Uploads bestätigt.
- Nicht verifiziert: Shutterstock-Beschreibungslimit (200 Zeichen angenommen), Adobe-Kategorienummern (Stand Trainingswissen).
- Abgelehnte Shutterstock-Keywords sind noch nicht gesammelt.

### Installation

```bash
git clone https://github.com/F2-Beamer/stock-photo-metadata.git ~/.claude/skills/stock-photo-metadata
```
