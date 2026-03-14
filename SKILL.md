---
name: job-analyzer
description: Analyze job postings and maintain a persistent, growing career tracker. Use this skill whenever a user shares, pastes, or describes a job posting, job listing, or job description, including prompts such as "look at this job", "what do I need to learn for this role", "how do I prepare for this position", "show me my job tracker", or "update my prep plan". The skill documents each job posting into a persistent Markdown file named `job-tracker.md` and maintains a single unified preparation plan named `prep-plan.md` that merges common skills, tools, and frameworks across all tracked jobs.
---

# Job Analyzer

Manage two persistent files that grow with every new job posting:

| File | Purpose |
|---|---|
| `job-tracker.md` | Accumulated log of all documented job postings |
| `prep-plan.md` | Unified preparation plan that is merged and updated over time |

For every new job posting:

1. Read existing files if they already exist.
2. Parse and document the new posting in `job-tracker.md`.
3. Extract skills, tools, and frameworks and merge them into `prep-plan.md`.
4. Return both updated files to the user.

## File Locations

Read and write these files at:

- `/mnt/user-data/outputs/job-tracker.md`
- `/mnt/user-data/outputs/prep-plan.md`

If the files do not exist, create them. If they exist, read them fully before updating.

## Step 0: Check Existing Files

Run:

```bash
ls /mnt/user-data/outputs/job-tracker.md 2>/dev/null && echo "TRACKER_EXISTS" || echo "TRACKER_NEW"
ls /mnt/user-data/outputs/prep-plan.md 2>/dev/null && echo "PLAN_EXISTS" || echo "PLAN_NEW"
```

If files exist, read their full contents to determine:

- Which jobs are already tracked
- The next `Job #N`
- Which skills and tools are already present in the prep plan

## Step 1: Extract and Document the New Job Posting

Parse the user's input, whether it is pasted text, URL content, or a summary. Extract:

- Job title
- Company
- Location or work type
- About the job or company description
- Responsibilities
- Minimum qualifications
- Preferred qualifications

If a section is missing, write `Not specified`.

### `job-tracker.md` header for first run

```markdown
# Job Posting Tracker
> Auto-maintained by the Job Analyzer skill. Each new job posting is appended below.

**Total Jobs Tracked:** 1
**Last Updated:** YYYY-MM-DD

---
```

On later runs, update `Total Jobs Tracked` and `Last Updated`.

### Entry format

Append each job using:

```markdown
## Job #[N] - [Job Title] @ [Company]
**Date Added:** YYYY-MM-DD
**Location / Type:** [Remote / Hybrid / On-site, city]
**Source:** [URL if provided, otherwise "Pasted by user"]

### About the Job
[2-4 sentence summary of the company and role purpose.]

### Responsibilities
- [Action-led bullet]
- ...

### Qualifications

**Minimum (Required):**
- ...

**Preferred (Nice-to-Have):**
- ...

---
```

## Step 2: Merge and Update the Unified Preparation Plan

Do not regenerate `prep-plan.md` from scratch. Merge incrementally.

### Merge rules

1. Read the existing `prep-plan.md` in full.
2. Extract all skills, tools, and frameworks from the new job posting.
3. For each extracted item:
   - If it already exists, update only its `Seen In` field.
   - If it is new, add a full row with rationale, learning resources, and time estimate.
4. Re-sort rows within each category by the number of jobs listed in `Seen In`, highest first.
5. Recalculate priority:
   - `High` if it appears in two or more jobs or is listed as required
   - `Medium` if it appears in one job as preferred
   - `Nice-to-have` otherwise
6. Update the cross-job gap analysis.
7. Update quick wins.
8. Update the timeline if needed.
9. Update the header with job count, last updated date, and job list.

### Skill name normalization

Normalize variants to a single common name:

- `Python 3`, `Python (3.x)`, `Python programming` -> `Python`
- `MS Excel`, `Microsoft Excel`, `Excel` -> `Excel`
- `Node.js`, `NodeJS`, `Node` -> `Node.js`

Apply the same principle to all tools.

### `prep-plan.md` structure

```markdown
# Unified Career Preparation Plan
> Covers [N] tracked job(s). Last updated: YYYY-MM-DD
> Jobs: Job #1 - [Title @ Company] · Job #2 - [Title @ Company]

---

## Cross-Job Gap Analysis
[2-4 sentence summary of what a strong candidate looks like across all tracked roles.]

**Most In-Demand Skills Across All Jobs:**
- [Skill] - [N] of [Total] jobs
- ...

---

## Master Skills and Knowledge Plan

### Core Technical Skills
| Skill / Tool | Priority | Seen In | Why It Matters | How to Learn It | Est. Time |
|---|---|---|---|---|---|
| SQL | High | Job #1, Job #2 | Central to data work across both roles | SQLZoo, LeetCode SQL 50, Mode Analytics Tutorial | 2-3 weeks |

### Platforms and Software
| Skill / Tool | Priority | Seen In | Why It Matters | How to Learn It | Est. Time |
|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... |

### Domain Knowledge and Soft Skills
| Skill / Tool | Priority | Seen In | Why It Matters | How to Learn It | Est. Time |
|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... |

---

## Suggested Timeline
[Phased plan based on high-priority skills first, then medium-priority skills.]

**Phase 1 - Foundations**
- [ ] [Highest-priority skill shared by most jobs]

**Phase 2 - Core Skills**
- [ ] ...

**Phase 3 - Advanced and Specialization**
- [ ] ...

**Phase 4 - Interview Prep**
- [ ] Research each tracked company
- [ ] Prepare role-specific talking points
- [ ] Practice behavioral answers using STAR
- [ ] Build 1-2 portfolio pieces demonstrating priority skills

---

## Quick Wins
Rank by jobs unlocked multiplied by speed to learn.

1. **[Skill]** - appears in [N] jobs; [how to start now]
2. ...

---

## Master Resources List
Deduplicate all recommended resources across tracked jobs.
```

## Step 3: Write Files and Report Back

1. Write the updated content to `/mnt/user-data/outputs/job-tracker.md`.
2. Write the updated content to `/mnt/user-data/outputs/prep-plan.md`.
3. Present both files to the user.
4. Return a brief summary in this format:

```text
Job #[N] added: [Title] @ [Company]

Your tracker now has [N] job(s).
New skills added to prep plan: [comma-separated list]
Updated skills: [comma-separated list]
Both files updated.
```

## Guidance

- Always read before writing.
- Never overwrite the prep plan blindly.
- Deduplicate strictly: one row per skill or tool.
- Keep category names consistent across updates.
- Adjust priority dynamically as skills recur across jobs.
- Recommend concrete resources, not vague advice.
- Calibrate recommendations to the role seniority.

## Edge Cases

- Duplicate job posting: if title and company already exist, ask whether to update the existing entry instead of adding a duplicate.
- Partial job post: document what is available and note missing sections.
- View tracker request: summarize tracked jobs and present `job-tracker.md`.
- View prep plan request: present `prep-plan.md` as-is.
- Remove a job: delete it from `job-tracker.md`, then downgrade or remove skills that were unique to that job.
- Non-technical roles: adapt categories to the domain while preserving the same merge logic.
