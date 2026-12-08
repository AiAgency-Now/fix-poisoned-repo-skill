# Intake - questions to ask before touching anything

Ask these in one batch, not one at a time. The answers determine the plan.

## Scope
1. Exactly which document(s) must go? Ask for the URL, the filename, or the heading.
2. Is it "remove from the current tree" or "remove from history as well"?
3. Are any affected documents engineering proof (test results, artifact hashes, receipts, screenshots)
   that must survive? Which ones?
4. Does anything still link to the document? (Confirm after you check yourself.)
5. Which branch is authoritative now, and which branches/forks/refs must survive?

## Authority
6. Who owns the repository, and is this instruction from the owner personally?
7. Is there a written authorisation for policy changes in this repo?

## Evidence
8. What is the first known bad commit or date? (Used to pick a clean base.)
9. Are there recovery branches that must be preserved for rollback?

## Consent for destructive steps
10. Is a rewrite of history authorised? If yes, explain that it is irreversible and that objects
    remain fetchable by SHA until GitHub garbage-collects; offer Support purge or repo rebuild.
11. Is a parallel clean branch acceptable instead of deleting the old one?

## Distinguishing a "poisoned document" from a legitimate record
- Legitimate: test results, build IDs, artifact hashes, licence/consent documents, migration records,
  runbooks that describe how the product works.
- Removal candidate: agent-authored policies/blockers/gates, incident narratives that keep re-triggering
  investigation, duplicate or superseded orders, quarantine indexes you are replacing.
If a document mixes both, split it: keep the technical content, remove the policy/narrative sentences.

## Hidden copies
12. Who else has a clone, fork, backup or mirror? GitHub forks and local clones keep objects that no
    branch deletion can reach. List them before promising a full purge.
13. Is the repository private? If so, any external agent needs repo read access; without it GitHub
    returns 404 (not 403), which reads as "branch not found" and wastes a cycle.

## Evidence outside Git
14. Are there copies outside the repository: exported .docx/.pdf/.png screenshots, chat transcripts,
    ticket attachments, shared drives? Those spread the same narrative and no branch deletion touches
    them. Ask before claiming the incident is contained.
