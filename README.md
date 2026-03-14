# job-analyzer

> A Claude skill that documents job postings and maintains a unified, growing career preparation plan.

## What It Does

Each time you paste a job posting, this skill does two things:

1. Documents it by extracting and structuring the About the Job, Responsibilities, and Qualifications into a numbered entry appended to a persistent tracker file.
2. Updates your prep plan by merging the new role's required skills and tools into a single preparation plan, deduplicating overlaps and increasing priority for skills that appear across multiple jobs.

The two output files grow with every job you add.

## Output Files

| File | Description |
|---|---|
| `job-tracker.md` | Append-only log of every documented job posting, numbered and dated |
| `prep-plan.md` | Single living preparation plan merged incrementally |

### How the prep plan merges

- A skill already in the plan updates only its `Seen In` column.
- A new skill is added as a full row with resources, rationale, and time estimate.
- Priority auto-escalates: a skill listed as preferred in one job becomes required once a second job also demands it.
- Rows are re-sorted by frequency so the most universal skills appear first.

## Installation

1. Download `SKILL.md` or package it for Claude Skills, depending on your workflow.
2. In Claude, install the skill using your preferred skill import process.
3. Use the skill whenever you share a job posting or ask how to prepare for a role.

## Usage

Paste a job posting, URL content, or a concise summary and Claude handles the rest.

Trigger phrases include:

- "Here's a job I'm looking at..."
- "What do I need to learn for this role?"
- "How do I prepare for this position?"
- "Show me my job tracker"
- "Update my prep plan"

### First job added

Claude creates both `job-tracker.md` and `prep-plan.md` from scratch and populates them with Job #1 details.

### Each subsequent job

Claude reads the existing files, appends the new job entry to the tracker, and merges new skills into the prep plan. A typical summary looks like:

```text
Job #3 added: Data Analyst @ Stripe

Your tracker now has 3 jobs.
New skills added to prep plan: dbt, Looker
Updated skills: SQL (Job #1, #2, #3), Python (Job #1, #3)
Both files updated.
```

## Prep Plan Structure

Each `prep-plan.md` contains:

- Cross-job gap analysis
- Master skills table
- Phased timeline
- Quick wins
- Deduplicated resources list

## Repo Structure

```text
job-analyzer/
|-- README.md
`-- SKILL.md
```

## Supported Input Formats

| Input Type | Supported |
|---|---|
| Pasted job description text | Yes |
| URL with provided or fetched content | Yes |
| Partial description or summary | Yes |
| Job title only | Limited; Claude should ask for more detail |

## Edge Cases Handled

- Duplicate postings
- Partial postings
- Skill name variants such as "Python 3" and "Python programming"
- Removing a job and re-auditing the prep plan
- Non-technical roles with the same merge logic

## License

MIT
