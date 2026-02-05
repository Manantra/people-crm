# People CRM

Ein OpenClaw-Skill für persönliches Kontaktmanagement: Familie, Freunde, Kollegen.

## Features

- **Kontakte abfragen**: "Wer ist Valentina?", "Wie heißt Daniels Mutter?"
- **Beziehungen verstehen**: Partner, Eltern, Geschwister, Freunde
- **Kategorien**: family, friend, colleague, acquaintance
- **Aliase**: Alternative Namen für Personen
- **Geburtstage**: Inline-Speicherung mit Alter-Berechnung
- **Notizen**: Freie Notizen pro Person

## Installation

1. Skill-Ordner in OpenClaw Skills kopieren:
   ```bash
   cp -r people-crm ~/.openclaw/skills/people/
   ```

2. Daten-Datei anlegen:
   ```bash
   mkdir -p ~/.openclaw/data/people
   cp contacts_example.json ~/.openclaw/data/people/contacts_light.json
   ```

## Verwendung

**Trigger-Phrasen:**
- "Wer ist [Name]?"
- "Wie heißt [Relation]?"
- "Familie von [Name]"
- "Zeig mir [Kategorie]" (z.B. "Zeig mir Familie")

**Kontakt hinzufügen:**
- "[Name] ist mein [Relation]"
- "Füge [Name] als [Kategorie] hinzu"

## Datenformat

Siehe `contacts_example.json` für das Schema:

```json
{
  "_schema": {
    "version": 2,
    "updated_at": "2026-02-05"
  },
  "people": {
    "person_key": {
      "display_name": "Anzeigename",
      "aliases": ["Alternative", "Namen"],
      "category": "family|friend|colleague|acquaintance",
      "relation_to_daniel": "partner|mother|friend|...",
      "links": {
        "partner": ["other_key"],
        "parent": "parent_key"
      },
      "birthday": {
        "day": 14,
        "month": 2,
        "year": 2000
      },
      "notes": "Freie Notizen"
    }
  }
}
```

## Dateipfade (anpassen!)

- Kontakte: `~/.openclaw/data/people/contacts_light.json`
- Geburtstage: `~/.openclaw/data/people/birthdays.json` (optional, für Morning Dashboard)

## License

MIT
