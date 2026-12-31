# hr-interview-cycle (Claude Code plugin)

Bundles four skills into one installable unit so a recruiter's whole HR-interview
cycle — pre-interview prep and post-interview wrap-up — runs as one connected flow
instead of four separate skill invocations.

## What's inside

| Skill | Role |
|---|---|
| `hr-interview-cycle-agent` | Orchestrator. Triggers on "prep me for X's HR interview" (before) or a transcript upload / "summarize and fill the scorecard" (after). Chains the other three. |
| `hr-interview-deep-questions` | Generates the deep-question set from the JD + any red flags surfaced so far. |
| `hr-interview-transcript-summary` | Produces the bilingual (Hebrew/English) post-interview summary from an uploaded transcript `.docx`. |
| `greenhouse-scorecard-filler` | Fills the Key Take-Aways + Overall Recommendation fields on a Greenhouse scorecard in the browser, with mandatory per-instance confirmation before submitting. |

## Requirements for anyone installing this

- **Claude for Chrome** connected — the "before" step reads prior-stage scorecards
  off an open Greenhouse tab, and the "after" step (if confirmed) fills the
  scorecard in the browser. Without it, the agent will ask for information manually
  instead of pulling it automatically.
- **Access to a Greenhouse ATS instance** with the standard stage/scorecard
  structure (Key Take-Aways, Overall Recommendation). The skills assume Greenhouse
  specifically — they won't map cleanly onto a different ATS without editing.
- These skills were written for one company's specific Greenhouse setup and
  interview-stage naming. Anyone reusing this outside that org should expect to
  tweak field names, stage names, and the transcript-upload workaround (in
  `hr-interview-transcript-summary`) to match their own environment.

## Install locally (to test before sharing)

```bash
# from inside this plugin's parent directory
/plugin marketplace add ./hr-interview-cycle-plugin   # or wherever you place it
/plugin install hr-interview-cycle@local
```

## Share it with others

1. Push this folder to a git repo (e.g. GitHub).
2. Add a `.claude-plugin/marketplace.json` at the **repo root** (see
   `marketplace.example.json` in this folder for a starting point) that points
   `source` at this plugin's path in the repo.
3. Whoever wants it runs:
   ```
   /plugin marketplace add your-org/your-repo
   /plugin install hr-interview-cycle@your-marketplace-name
   ```

No scripts or external assets are bundled — each skill is a single `SKILL.md`
file, so there's nothing else to wire up.
