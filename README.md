# analiza-rfp

`analiza-rfp` is a Codex skill for analyzing commercial RFP, RFI, RFQ, and tender documents. It helps sales and presales teams turn a proposal request into an executive briefing with bid/no-bid guidance, compliance coverage, process risk, legal alerts, Oracle positioning, opportunity scoring, and a concrete action plan.

The skill is designed for commercial users, so it emphasizes plain-language judgment over technical-only summaries.

## What It Does

- Confirms the working language before starting.
- Reads the RFP/RFI document before asking context questions.
- Checks whether prior account context should be incorporated.
- Asks missing business-context questions one at a time.
- Separates requirements into formal admissibility, minimum technical eligibility, and service requirements.
- Produces either an EXPRESS analysis or a COMPLETE 12-section briefing.
- Highlights deadlines, legal risks, competitor bias, budget signals, technical feasibility, gaps, and next actions.
- Offers a Word-exportable structure for complete analyses.

## When To Use

Use this skill when the user uploads or mentions:

- RFPs
- RFIs
- RFQs
- Public tenders
- Private bid invitations
- Proposal request documents
- Commercial qualification documents

## Output Modes

### EXPRESS

Short executive answer with:

- Verdict
- One-line opportunity summary
- Three most important facts
- Immediate next step

### COMPLETE

Full briefing with 12 sections:

1. Executive summary
2. Process data
3. Timeline and deliverables
4. Compliance matrix and key requirements
5. Technical information and feasibility
6. Evaluation criteria
7. Process risk analysis
8. Legal and contractual alerts
9. Oracle coverage map
10. Opportunity scoring
11. Key client questions
12. Action plan

## Installation Guide

### 1. Clone The Skill

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/giulianoaversano/skill-rfp-analyzer.git ~/.codex/skills/analiza-rfp
```

The final path should look like this:

```text
~/.codex/skills/analiza-rfp/SKILL.md
```

### 2. Reload Codex

Restart or reload Codex so the skill metadata can be discovered.

### 3. Use The Skill

Start a new Codex conversation and upload or mention an RFP, RFI, RFQ, tender, or proposal request. The skill should trigger automatically when the request matches its description.

Example:

```text
Tengo un RFP para analizar. Quiero saber si vale la pena participar y que riesgos tiene.
```

The skill will first ask for the working language, then read the document, gather missing context, ask for EXPRESS or COMPLETE mode, and only then generate the analysis.

### 4. Update The Skill

To pull the latest version:

```bash
cd ~/.codex/skills/analiza-rfp
git pull
```

Then restart or reload Codex again.

### Troubleshooting

- Make sure `SKILL.md` is directly inside `~/.codex/skills/analiza-rfp/`.
- Make sure the skill folder is not nested one level too deep, such as `~/.codex/skills/analiza-rfp/skill-rfp-analyzer/SKILL.md`.
- Restart Codex after installing or updating the skill.

## Repository Structure

```text
analiza-rfp/
|-- SKILL.md    # Required Codex skill instructions
|-- README.md   # Repository documentation
`-- .gitignore  # Local files excluded from Git
```

## Git Upload Checklist

Before publishing this skill repository:

- Confirm `SKILL.md` contains the final skill instructions.
- Do not commit customer RFPs, confidential files, or generated analysis outputs.
- Do not commit local system files such as `.DS_Store`.
- Run `git status --short` and review every file before committing.
- Confirm the remote repository is `https://github.com/giulianoaversano/skill-rfp-analyzer.git`.

Suggested first commit:

```bash
git init
git add SKILL.md README.md .gitignore
git commit -m "Add analiza-rfp skill"
```
