# Database

A small document database sits behind the dashboard. The agents and the dashboard both read and write it. The owner has write access and viewers can only read.

## Collections

| Collection | Key | Fields | Written by |
|---|---|---|---|
| `agents` | agent id | `name`, `status` (idle / queued / working / waiting / done), `task`, `skill`, `schedule`, `fired` | producer, specialists, me (rename / fire / rehire) |
| `proposals` | id | `page`, `title`, `pitch`, `format`, `skill`, `why` (data behind it), `state` (new / approved / changed / trashed), `note` | strategist, me |
| `jobs` | id | `agent`, `skill`, `text`, `status`, `rush`, `waitingFor` (e.g. `vo-approval`), `script`, `resultPath` | producer, specialists |
| `runs` | id | `agent`, `skill`, `title`, `at` (ISO), `resultPath`, `source` (proposal / plan / job / chat) | every specialist, after it finishes |
| `plan` | date | per page: items for today, post times, keep / watch / stop verdicts | strategist |
| `backlog` | page | approved ideas not scheduled yet | strategist, me |
| `posted` | date | per page: posted yes / no | me (checkbox), evening nudge reads it |
| `feed` | id | human-readable activity lines for the dashboard | all agents |

## Job states

```mermaid
stateDiagram-v2
  [*] --> needs_ok: proposal approved for today
  needs_ok --> approved: I confirm
  approved --> working: producer picks it up (rush first, max 5 per run)
  working --> waiting_on_voice: script ready
  waiting_on_voice --> working: I approve script, voice API returns the MP3
  working --> done: render checked, saved to queue, run logged
  done --> [*]
```

## Rules that keep it clean

- **One job per piece.** An early version created a duplicate job when a voiceover was handed back. Now the hand-off updates the same job.
- **Nothing runs off-plan.** The producer only picks up jobs that are on today's plan or that I started myself, so I never find surprise work.
- **Every finished piece writes a `runs` document, wherever it ran** (scheduled job or ad-hoc chat). Otherwise the usage view would undercount and I'd retire the wrong agent.
- **Blockers on me are data, not notifications.** A job in `waiting_on_voice` shows on the dashboard with the script ready to approve, and the flag clears itself once it moves.
