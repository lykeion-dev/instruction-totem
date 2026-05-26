# instruction-totem

An [OpenClaw](https://github.com/openclaw/openclaw) skill that preserves user instructions verbatim across compaction events. AI agents are volatile — they forget context when conversations are compressed. Instruction Totem solves this by recording instructions as immutable "totems" that survive compaction, ensuring the agent always knows exactly what was asked.

## The Problem

When an OpenClaw session undergoes compaction (context compression), the agent loses its conversation history. If the user gave a multi-step instruction before compaction, the agent has no memory of it — leading to incomplete work, repeated questions, or abandoned tasks.

## The Solution

Instruction Totem acts as a persistent instruction ledger:

1. **Record** — When the user gives a task instruction, the agent immediately records it verbatim in `TOTEM.md`
2. **Amend** — If the user modifies the instruction, the change is appended (original preserved)
3. **Dispose** — When the task is complete, the instruction is archived

After compaction, a hook reminds the agent to check TOTEM.md — restoring the full instruction context in seconds.

## Installation

Copy the `skills/instruction-totem/` directory into your OpenClaw workspace:

```bash
cp -r instruction-totem ~/.openclaw/workspace/skills/
```

## Usage

The skill is triggered automatically by the agent when:

- The user gives a multi-step task instruction → **record**
- The user modifies an existing instruction → **amend**
- The user declares task completion → **dispose**
- After compaction → **auto-reminder** (via hook)

### Manual Commands

If you want to explicitly control the totem:

```
instruction-totem record    # Record current instruction
instruction-totem amend     # Append amendment to current instruction
instruction-totem dispose   # Archive completed instruction
```

## How It Works

### TOTEM.md Structure

See [`TOTEM.example.md`](TOTEM.example.md) for a complete, realistic example showing multiple active entries, amendments, and status tracking.

Key elements of each entry:

| Field | Purpose |
|---|---|
| `sessionKey` | Identifies which agent session owns this instruction |
| `Expires` | When this instruction becomes stale (default: 24h) |
| `Original Instruction` | Verbatim user text — never modified |
| `Scope` | What's included/excluded |
| `Constraints` | Known rules and limits |
| `Reference Files` | Files the agent must consult |
| `Amendments` | Chronological log of modifications (original preserved) |
| `Status` | `active` or `✅ Complete` |

### Session Isolation

Each instruction entry is tagged with the sessionKey of the agent session that created it. This prevents:

- One agent session accidentally modifying another session's instructions
- Data loss from concurrent multi-agent operations
- Confusion about which instruction belongs to which task

### Expiration

Instructions expire after 24 hours by default (configurable). Expired instructions are ignored — the agent should not act on stale tasks.

### Post-Compaction Recovery

After compaction, the hook injects a reminder. The agent's recovery procedure:

1. Read `TOTEM.md` FIRST (before INDEX.md or any other file)
2. Find your session's entry by sessionKey
3. Resume work from the recorded instruction

## Configuration

### Expiry Duration

Default: 24 hours. To change, edit the `Expires` field when recording.

### Archive Location

Completed instructions are archived to `memory/totem_archived/` by default.

## Design Principles

- **Verbatim only** — Instructions are never interpreted, summarized, or rephrased
- **Append-only** — Original instructions are never modified; amendments are appended
- **Session-scoped** — Each agent session only modifies its own entries
- **Expiry-enforced** — Stale instructions are automatically ignored

## License

MIT
