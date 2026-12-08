# GitHub FIX POISONED Repo Skill

A procedure for expunging unwanted documents and records from a repository, rebuilding a clean
lineage, and installing a binding quarantine so no agent revives them.

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | Workflow entry point, rules and failure modes |
| `references/intake.md` | Questions to ask before deleting anything |
| `references/forensics.md` | Four-dimension search that finds every occurrence |
| `references/removal.md` | Deletion plus sentence and link stripping, with verification |
| `references/clean-branch.md` | Orphan branch rebuild and remote verification |
| `references/quarantine-policy.md` | The no-read mandate and SHA labelling |
| `references/report.md` | The five-list report format |

## Install

Copy this folder to `~/.agents/skills/fix-poisoned-repo/` so every agent on the machine can load it.

## Use

Say "this repo is poisoned" or "remove this document and every reference" and the skill takes over:
it asks the intake questions, builds the inventory, removes and verifies, rebuilds a clean branch,
then issues the quarantine mandate and reports in five lists.

## Origin

Distilled from a live incident: an unwanted governance record caused repeated agent re-investigation.
The record was removed from the tree, its references and dangling links stripped, a clean
single-root-commit branch rebuilt, and a per-object quarantine mandate issued. Every command in these
documents was executed and verified during that work.
