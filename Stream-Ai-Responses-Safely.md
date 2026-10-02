# Stream AI responses safely

Receive supported AI responses progressively while keeping provisional content separate from validated results.

## Steps

1. Open Settings → AI / Generation and enable Stream AI responses; the preference is global and remains off by default.
2. Start a normal AI action. Eligible OpenAI-compatible chat-completions endpoints are asked to stream; unsupported or ordinary-response endpoints fall back automatically.
3. Treat content labelled Provisional as readable progress only. Wait for Checking to finish and the job to reach Ready before applying, saving or developing it.
4. For Character Collaborator, prose can appear as it arrives. For AI Ideas, only complete safely parsed Idea objects appear provisionally.
5. Cancel normally when needed. CCF discards partial content rather than silently promoting it to a final result.
6. Open Generation Diagnostics when a provider rejects streaming, terminates early or retries; credentials and reasoning text are excluded.

## Good to know

- Streaming changes delivery, not prompts, schemas, Idea Source context or validation rules.
- A retry clears the failed attempt's provisional content; delayed chunks cannot enter the retry or another queued job.
- Structured card, AI Fill, Front Porch and review jobs use the same safe transport but keep their established final preview/apply screens as the authority.
- Provider compatibility varies. Enabling the preference does not imply that every custom endpoint supports SSE.

## Open in Character Card Forge

- **Open AI Generation Settings**

## Related pages

- [Set up AI providers](Set-Up-Ai-Providers)
- [Troubleshoot a problem](Troubleshoot-A-Problem)
- [Review and extend generated Ideas](Review-And-Extend-Generated-Ideas)
- [Develop a character with Character Collaborator](Develop-A-Character-With-Character-Collaborator)

---

Generated from the versioned offline Help catalog.
