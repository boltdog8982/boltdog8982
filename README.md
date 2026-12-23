# Josh Olinik

I build and run a large personal automation estate: 80+ scheduled agent jobs covering media pipelines, publishing routines, monitoring, and daily operations. My focus is the unglamorous part that makes agents trustworthy in production: verification.

## What I build

- **Proof gates** — scripted pass/fail checks that block delivery when output is unverified: media provenance, finished-file integrity, job-health streaks, and pace drift. [boltdog8982/proof-gates](https://github.com/boltdog8982/proof-gates)
- **Automation audits** — inventorying every scheduled job, cutting dead weight, and surfacing silent failures before they run for weeks.
- **Agent operations** — closed loops on everything: an owner, a source-of-truth check, and a stale warning. Nothing stays "pending" without a way to prove it finished.

## How I work

Agent output quality is a systems problem. Prompts and prose checklists drift; a script with an exit code does not. I would rather have a check that can fail than a report that says "all good."

## What I want to build with Grok

I already run Grok Bot and applied to Grok for Builders. I want to put a second, independent agent workforce on the same estate: cross-checking scheduled jobs, auditing automations, and building the verification layer that lets agents run unattended without quietly breaking.
