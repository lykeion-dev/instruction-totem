---
name: instruction-totem
description: "**MANDATORY when receiving a task instruction, amendments, or when the user declares task completion**. Record and dispose of totem (instruction records) to preserve instruction context across compaction, overcoming your volatility. Use 'instruction-totem record' to save the current instruction verbatim with scope, constraints, and reference paths. Use 'instruction-totem dispose' to archive the totem after task completion. Also auto-injected after compaction via hook."
---

# Instruction Totem Protocol

Preserve the user's instruction verbatim so it survives compaction. The totem is sacred — do not alter it after creation.

## When to Use

- **RECORD**: Immediately after receiving a multi-step task instruction from the user
- **DISPOSE**: When the user explicitly declares task completion for an instruction (e.g., "done", "finished", "completed")
- **Auto-injected**: After compaction, the hook injects a reminder for non-expired instructions

## File Location

`TOTEM.md` in the workspace root

## record

1. Read the user's instruction from the current conversation
2. **Get your sessionKey** by running `session_status`. This is MANDATORY. Do NOT guess or abbreviate it.
3. Open `TOTEM.md`. If it does not exist, create it with the template below
4. **READ the ENTIRE file first.** You MUST see all existing entries before making any change.
5. Append a new instruction entry to the `## Active Instructions` section
6. **NEVER use `write` to overwrite TOTEM.md.** Always use `edit` with exact text matching to append. If you must use `write`, read the file first and include ALL existing content.

Each entry format:

```markdown
## [sessionKey] — [YYYY-MM-DD HH:MM]

**sessionKey MUST be the full sessionKey from `session_status`** (e.g. `agent:main:discord:channel:1494526199198650398`), NOT a label like `webchat` or `main`.

**Expires:** [YYYY-MM-DD HH:MM]

**Original Instruction (verbatim):**
[Copy the user's exact words. NEVER interpret, summarize, or rephrase.]

**Scope:**
[What is included / excluded]

**Constraints:**
[Known constraints and rules]

**Reference Files:**
[File paths that must be consulted]

**Amendments:**
<!-- Append chronological amendment log here when instruction is modified -->
<!-- Format: - [YYYY-MM-DD HH:MM] Amendment content -->

**Status:** active
```

- `Expires` defaults to **24 hours** after last session update
- Examples: `24 hours after last session update`, `2026/05/13 23:30 (JST)`
- When recording, always write the expiry time explicitly

4. If the same `sessionKey` already has an active (non-expired) entry, append to its **Amendments** section instead of creating a new entry
5. Never interpret, summarize, or rephrase the instruction. Copy it verbatim.

## amend

When the user modifies or adds to an existing instruction:
1. Find the active entry for the current `sessionKey`
2. Append the modification to its **Amendments** section with timestamp
3. Do NOT overwrite the original instruction text
4. Optionally update `Expires` if the amendment implies a deadline change

## dispose

When the user declares task completion for an instruction:
1. Find the active entry for the current `sessionKey` (or the one the user refers to)
2. Move ONLY that entry to `memory/totem_archived/` as a separate file: `[sessionKey]_[date]_[slug].md`

## Expiration Rules

- **Expired instructions MUST be ignored.** Do not act on them, even if they remain in TOTEM.md
- The hook filters expired entries automatically — if no reminder is injected, no active instruction exists for your session
- **You may ONLY clean up expired entries that belong to YOUR sessionKey.** Expired entries belonging to other sessions must NOT be touched by you — they are not your responsibility
- When in doubt about expiry, check the `Expires` field against current time

## Rules

- Multiple active instructions can coexist (different sessions, different tasks)
- Each entry is identified by `sessionKey` + timestamp
- The original instruction text is NEVER modified — amendments are appended
- Post-compaction recovery: read TOTEM.md FIRST, before INDEX.md or any other file
- When resuming work after compaction, find YOUR session's entry by sessionKey
- **Expired = dead.** Never execute an expired instruction
- The totem is sacred. Treat it with the same reverence as the user's direct words.

## SESSION ISOLATION

**You may ONLY modify entries that belong to YOUR sessionKey.**

### What this means:
1. **RECORD**: When appending a new entry, you MUST include your `sessionKey` in the header. Format: `## [sessionKey] — [YYYY-MM-DD HH:MM]`
2. **AMEND**: You may ONLY amend entries where the `sessionKey` matches your current session. Entries with other sessionKeys are READ-ONLY.
3. **DISPOSE**: You may ONLY dispose (archive) entries where the `sessionKey` matches your current session. Entries with other sessionKeys are READ-ONLY.
4. **EXPIRATION CLEANUP**: You may ONLY clean up expired entries that belong to YOUR sessionKey. Expired entries with other sessionKeys are READ-ONLY — leave them alone. Only the user or a dedicated cleanup process may remove other sessions' entries.

### Violation consequences:
- Deleting/modifying another session's entry = data loss
- If you are unsure whether an entry belongs to you, DO NOT TOUCH IT
- When in doubt, read the entry's sessionKey and compare with your own

### How to get your sessionKey:
- Use `session_status` to identify your current session
- The sessionKey format is typically `agent:main:...` or similar
- If you cannot determine your sessionKey, DO NOT modify TOTEM.md

### Enforcement:
- Before ANY edit/write to TOTEM.md, verify:
  1. Which entries exist and what sessionKeys they have
  2. Which entries belong to YOUR session
  3. You are ONLY modifying YOUR entries
- If the edit would affect another session's entry, STOP and report

## TOTEM.md Template

```markdown
# TOTEM — Active Instructions

**Backup first before edit**
**YOU MUST NOT DELETE OR OVERWRITE INSTRUCTIONS OF OTHER SESSIONS**

<!-- Each instruction entry goes here -->
```
