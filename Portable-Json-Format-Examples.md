# Portable JSON format examples

Recognise the supported authoring JSON formats and start from minimal valid examples.

## Steps

1. Choose the format that matches the job: .ccfchar for one authoring source, .ccfideasource.json for reusable generator instructions, .ccfideas.json for generated Idea outputs, or Series JSON for a reusable local continuity definition.
2. Keep the documented format identity, version field and required stable IDs exactly as shown.
3. Omit optional properties you do not know instead of inventing filler; preserve {{user}} and {{char}} placeholders literally.
4. Use the format's matching in-app action: Workspace's Character menu for .ccfchar, Idea Generator or Idea Library for Idea Sources and Idea Packs, and Series Manager for Series JSON.
5. CCF validates every imported document. Review the import preview when that workflow provides one; Series Manager validates and saves a valid Series import directly.
6. Prefer CCF's Export action when editing an existing record because exports preserve supported future fields and provenance.

## Good to know

- These are intentionally small examples, not every optional field. The linked feature pages explain the complete behavior.
- Idea Sources are reusable inputs; Idea Packs contain finished Ideas. Changing the format label does not convert one into the other.
- Do not manually edit application settings, the internal Idea Library database or project storage as if they were portable interchange formats.

## Examples

### Concept-only .ccfchar

Imports one editable Generation Concept without inventing completed card fields.

```json
{
  "format": "character_card_forge_character_source",
  "format_version": 1,
  "metadata": {
    "name": "Mika",
    "tags": ["racing", "university"]
  },
  "concept": {
    "prompt": "A competitive racing fan pulls {{user}} into a local track rivalry.",
    "notes": "Keep {{user}}'s history and decisions open."
  }
}
```

### Minimal .ccfideasource.json

A reusable generator input. See Use reusable Idea Sources and Direction Presets for a fuller example.

```json
{
  "format": "character-card-forge-idea-source",
  "schema_version": 1,
  "id": "unexpected-reunion",
  "title": "Unexpected Reunion",
  "core_premise": "Someone important from the character's past returns unexpectedly.",
  "generation_rules": ["Keep {{user}}'s past choices open"],
  "diversity_axes": ["setting", "reason for return"]
}
```

### Minimal .ccfideas.json Idea Pack

A portable output pack containing one completed seed Idea.

```json
{
  "format": "character-card-forge-ideas",
  "schema_version": 1,
  "pack": {
    "id": "reunion-pack-01",
    "title": "Unexpected Reunion Ideas",
    "description": "Reviewed scenario seeds",
    "source_version": "1.0"
  },
  "entries": [
    {
      "id": "reunion-at-closing-time",
      "kind": "seed",
      "title": "Closing Time",
      "summary": "A former friend appears just as the character closes the shop.",
      "setup": "The return is unexpected and their reason is initially unclear.",
      "generation_rules": ["Leave {{user}}'s prior relationship undefined"],
      "guardrails": ["Do not force reconciliation"],
      "tags": ["reunion", "workplace"]
    }
  ]
}
```

### Series definition JSON

A reusable continuity definition stored separately from projects that reference its stable series_id.

```json
{
  "format_version": 1,
  "series_id": "astral-courier-guild",
  "name": "Astral Courier Guild",
  "aliases": ["ACG"],
  "description": "Couriers cross unstable star roads.",
  "setting_guidance": "Travel uses ritual gates maintained by guild navigators.",
  "canon_notes": "The Obsidian Route has been closed for twelve years.",
  "generation_rules": "Keep guild ranks and route rules consistent.",
  "default_tags": ["science fantasy", "courier"]
}
```


## Related pages

- [Use reusable Idea Sources and Direction Presets](Use-Reusable-Idea-Sources-And-Direction-Presets)
- [Idea Generator and Idea Library](Idea-Generator-And-Idea-Library)
- [Export and import project packages](Export-And-Import-Project-Packages)
- [Import an existing character](Import-An-Existing-Character)

---

Generated from the versioned offline Help catalog.
