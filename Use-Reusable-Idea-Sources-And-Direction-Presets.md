# Use reusable Idea Sources and Direction Presets

Keep reusable generation rules separate from the specific Ideas they produce.

## Steps

1. Open Idea Generator → Idea Sources and choose New Source or Load Idea Source….
2. Describe the reusable premise, variables, rules, guardrails and diversity axes; an Idea Source is an instruction set, not a finished Idea.
3. Optionally add ordered Direction Presets. Selecting one later copies its exact text into the visible, editable Additional Direction field.
4. Choose Use in Idea Generator, set the normal count, request size and detail level, then generate.
5. Use Save Current Source for the internal Source Library or Export Idea Source… for a portable .ccfideasource.json file.
6. Use Generate Similar Ideas on an existing card when you want CCF to extract a temporary reusable scenario engine before generating new concepts.

## Good to know

- The stable id is required; title is optional. At least one premise, setup, prompt, rule, variable or custom section is required.
- Loading an external file is temporary until you explicitly save it to the Idea Source Library.
- Idea Sources remain separate from generated Ideas, .ccfideas.json Idea Packs and Workspace Generation Concepts.
- Direction Presets are convenience text, not hidden prompt layers. Only the text visible in Additional Direction is sent with the active source.

## Examples

### Portable Idea Source with one Direction Preset

Save as a UTF-8 .ccfideasource.json file. Optional fields may be omitted; stable IDs should remain unchanged when editing the same source.

```json
{
  "format": "character-card-forge-idea-source",
  "schema_version": 1,
  "id": "old-friend-returns",
  "title": "Old Friend Returns",
  "description": "Reusable reunion scenarios with unresolved history.",
  "core_premise": "Someone important from a character's past returns unexpectedly.",
  "setup": "Create standalone character-card concepts that begin near the reunion.",
  "core_variables": [
    "Why the person left",
    "Why they returned",
    "What remains unresolved"
  ],
  "generation_rules": [
    "Keep {{user}}'s prior relationship and choices open",
    "Make each Idea usable without knowledge of the others"
  ],
  "guardrails": [
    "Do not assume {{user}} previously agreed to romance"
  ],
  "diversity_axes": ["setting", "relationship history", "reason for return"],
  "tags": ["reunion", "past connection"],
  "direction_presets": [
    {
      "id": "workplace",
      "group": "Setting",
      "title": "Workplace reunion",
      "direction": "Set the reunion in or around the character's workplace."
    }
  ],
  "sections": [
    {"label": "Tone", "content": "Grounded, emotionally tense and open-ended."}
  ]
}
```


## Open in Character Card Forge

- **Open Idea Workflows…**

## Related pages

- [Idea Generator and Idea Library](Idea-Generator-And-Idea-Library)
- [Review and extend generated Ideas](Review-And-Extend-Generated-Ideas)
- [Portable JSON format examples](Portable-Json-Format-Examples)

---

Generated from the versioned offline Help catalog.
