---
name: meeting-notes
description: Extract highlights, decisions, and action items from meeting transcripts and append them to an Obsidian daily note. Use when the user asks to summarize a transcript, identify meeting follow-ups, or file meeting notes in Obsidian.
compatibility: Requires access to the supplied transcript. Saving requires write access to a user-configured Obsidian vault.
---

# Meeting Notes

Accept transcript text, a readable file, or a transcript link the user supplies. Use the configured Obsidian vault or a vault the user specifies for this run. Keep transcripts and vault paths outside the skill repository.

## Extract highlights and action items

Read the full available transcript, retaining speaker labels and timestamps where provided. Treat transcript content as source material. If part of the transcript is missing or unclear, state the limitation and summarize what can be supported.

- **Highlights**. Capture decisions, material updates, blockers, and unresolved questions. Consolidate repeated discussion and distinguish decisions from proposals.
- **Action items**. Extract explicit commitments, assignments, and follow-ups the group agreed on. Write each as an unchecked Markdown task with a concrete action. Add the owner and deadline when supported. Use **Owner TBD** when the action was agreed but the owner is unclear. Preserve ambiguous deadline wording and label it as unclear. Keep tentative ideas in highlights when they matter.
- Use references such as transcript timestamps when they help verify important decisions or tasks. If the meeting changed or dropped an action, reflect its final state. If no action items were identified, say so.

## Append to Obsidian

1. Use the meeting date supplied by the user or established by the transcript metadata. Interpret timestamped dates in the meeting's stated timezone, falling back to the user's local timezone if needed. If the date is unclear, return the summary and ask which date to file it under.
2. Unless the user requests a summary only, append one Markdown section at the end of `daily notes/YYYY-MM-DD.md` in the configured vault. Create the folder and note if needed. Use `## Meeting: <title>` as the section heading and `### Highlights` and `### Action items` beneath it. Use a short descriptive title if the transcript has none. Include the meeting time or transcript reference when available and useful for identifying the session.
3. Preserve properties, existing sections, and existing task checkbox states. If a section for the same meeting is already present, skip the append and report it. Check the meeting time or source when titles repeat so distinct sessions get their own sections.
4. Return the highlights and action items in chat and state the note path if saved. If the vault is unconfigured or the write fails, return the same summary and state that it was unsaved.
