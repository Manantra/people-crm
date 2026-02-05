---
name: people
description: Personal CRM - query and manage contacts (family, friends, colleagues). Use when user asks about people, relationships, or wants to add/update contact notes.
metadata: {"clawdbot":{"emoji":"👥"}}
---

# People Skill (Personal CRM)

Verwalte dein persönliches Kontaktnetzwerk: Familie, Freunde, Kollegen.

## Data Files

- **Kontakte:** `/home/clawd/clawd/data/people/contacts_light.json`
- **Geburtstage:** `/home/clawd/clawd/data/people/birthdays.json`

## When to use

Trigger-Phrasen:
- "Wer ist [Name]?"
- "Was weißt du über [Name]?"
- "Meine Familie" / "Meine Freunde" / "Meine Kollegen"
- "Wer sind meine Geschwister?"
- "[Name] ist mein Freund / Kollege"
- "Füge [Name] hinzu"
- "Notiz zu [Name]: ..."
- "Geburtstage im [Monat]"

## JSON Schema

```json
{
  "_schema": {
    "version": 2,
    "updated_at": "YYYY-MM-DD"
  },
  "people": {
    "max_mueller": {
      "display_name": "Max Müller",
      "aliases": ["Maxi", "Max"],
      "category": "friend",
      "relation_to_daniel": "friend",
      "context": "Kennengelernt auf Konferenz 2024",
      "links": {
        "introduced_by": "anna"
      },
      "notes": "Interessiert an Rust, arbeitet bei TechCorp",
      "birthday": {
        "day": 15,
        "month": 3,
        "year": 1992
      }
    }
  }
}
```

### Felder

| Feld | Pflicht | Beschreibung |
|------|---------|--------------|
| display_name | Ja | Anzeigename |
| aliases | Nein | Alternative Namen/Spitznamen |
| category | Ja | `family`, `friend`, `colleague`, `acquaintance` |
| relation_to_daniel | Ja | Beziehung (partner, mother, friend, colleague, etc.) |
| context | Nein | Wie/wo kennengelernt |
| links | Nein | Verbindungen zu anderen Personen |
| notes | Nein | Freitext-Notizen |
| birthday | Nein | Geburtstag (day, month, year optional) |

### Categories

- **family:** Verwandte (partner, mother, father, siblings, etc.)
- **friend:** Freunde
- **colleague:** Arbeitskollegen, geschäftliche Kontakte
- **acquaintance:** Bekannte, lose Kontakte

## Queries

### Person suchen

```
User: "Wer ist Max?"
```

1. Suche in `display_name` und `aliases`
2. Zeige alle Infos zur Person
3. Falls mehrere Treffer: Liste anbieten

**Antwort-Format:**

```
👤 Max Müller

📁 Kategorie: Freund
🔗 Beziehung: Freund
📝 Kennengelernt auf Konferenz 2024
💭 Interessiert an Rust, arbeitet bei TechCorp
🎂 Geburtstag: 15. März 1992
```

### Nach Kategorie listen

```
User: "Meine Freunde"
```

```bash
jq '.people | to_entries[] | select(.value.category == "friend") | .value.display_name' /home/clawd/clawd/data/people/contacts_light.json
```

**Antwort:**
```
👥 Deine Freunde (3)

• Max Müller
• Anna Schmidt
• Tom Weber
```

### Nach Beziehung filtern

```
User: "Wer sind meine Geschwister?"
```

Suche nach `relation_to_daniel` enthält "brother", "sister", "sibling", "half_brother", "half_sister".

### Geburtstage im Monat

```
User: "Geburtstage im Februar"
```

1. Lade contacts_light.json
2. Filtere nach `birthday.month == 2`
3. Sortiere nach Tag
4. Zeige mit Alter falls Jahr bekannt

**Antwort:**
```
🎂 Geburtstage im Februar

• 14.02. — Valentina (wird 26)
• 22.02. — Max Müller
```

## Mutationen

### Person hinzufügen

```
User: "Max Müller ist ein Freund, kennengelernt auf der RustConf"
```

**Parsing:**
- Name: Max Müller
- Key: `max_mueller` (slugified)
- Category: friend
- Context: "Kennengelernt auf der RustConf"

**Action:**
1. Prüfe ob Person schon existiert (Name oder Alias)
2. Falls ja: Frage ob aktualisieren
3. Falls nein: Neuen Eintrag erstellen

```bash
# Beispiel mit jq (oder direkt JSON bearbeiten)
jq '.people.max_mueller = {
  "display_name": "Max Müller",
  "aliases": ["Max"],
  "category": "friend",
  "relation_to_daniel": "friend",
  "context": "Kennengelernt auf der RustConf"
}' /home/clawd/clawd/data/people/contacts_light.json > /tmp/contacts.json && \
mv /tmp/contacts.json /home/clawd/clawd/data/people/contacts_light.json
```

**Bestätigung:**
```
✅ Max Müller als Freund hinzugefügt
📝 Kontext: Kennengelernt auf der RustConf
```

### Notiz aktualisieren

```
User: "Notiz zu Max: Hat neuen Job bei StartupXYZ"
```

1. Finde Person
2. Append oder replace `notes`
3. Update `_schema.updated_at`

### Geburtstag hinzufügen

```
User: "Max hat am 15.03.1992 Geburtstag"
```

1. Finde Person
2. Setze `birthday: {day: 15, month: 3, year: 1992}`
3. **Sync zu birthdays.json** für Morning Dashboard Kompatibilität:

```bash
# birthdays.json aktualisieren
jq '.["Max Müller"] = {"day": 15, "month": 3, "year": 1992}' \
  /home/clawd/clawd/data/people/birthdays.json > /tmp/bdays.json && \
mv /tmp/bdays.json /home/clawd/clawd/data/people/birthdays.json
```

## Natural Language Patterns

### Hinzufügen

- "[Name] ist mein Freund/Kollege/Bekannter"
- "Füge [Name] als Kollege hinzu"
- "Neuer Kontakt: [Name], [Kategorie]"
- "[Name], kennengelernt bei [Event/Ort]"

### Abfragen

- "Wer ist [Name]?"
- "Was weißt du über [Name]?"
- "Erzähl mir von [Name]"
- "Zeig mir [Name]"

### Listen

- "Meine Familie/Freunde/Kollegen"
- "Alle Kontakte"
- "Wer hat im [Monat] Geburtstag?"

### Updates

- "Notiz zu [Name]: [Text]"
- "[Name] hat am [Datum] Geburtstag"
- "[Name] arbeitet jetzt bei [Firma]"

## Beziehungs-Vokabular

### Familie (category: family)
- partner, wife, husband, girlfriend, boyfriend
- mother, father, mom, dad, mama, papa
- brother, sister, sibling
- half_brother, half_sister, stepbrother, stepsister
- stepmother, stepfather
- uncle, aunt, cousin
- grandmother, grandfather, grandparent
- nephew, niece
- son, daughter, child

### Freunde (category: friend)
- friend, best_friend, close_friend
- old_friend, childhood_friend

### Kollegen (category: colleague)
- colleague, coworker, teammate
- boss, manager, supervisor
- mentor, mentee
- client, customer
- business_partner

### Bekannte (category: acquaintance)
- acquaintance, contact
- neighbor
- classmate

## Example Interactions

**Query:**
```
User: Wer ist Sara?

Agent: 👤 Sara

📁 Kategorie: Familie
🔗 Beziehung: Halbschwester (gleicher Vater Martin, andere Mutter Silke)
🐕 Hat seit Dezember 2025 einen Hund
```

**Add:**
```
User: Tom ist ein Kollege aus dem DevOps Team

Agent: ✅ Tom als Kollege hinzugefügt
📝 Kontext: DevOps Team

Soll ich noch weitere Details ergänzen?
```

**List:**
```
User: Meine Kollegen

Agent: 👥 Deine Kollegen (2)

• Tom (DevOps Team)
• Lisa (Product)
```
