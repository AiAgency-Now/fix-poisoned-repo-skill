# Quarantine policy - prevent any future read

Publish two files at repository root so an agent sees them before history:

1. `OWNER-HARDLOCK-QUARANTINE-MANDATE.md` - the binding rule.
2. `OWNER-QUARANTINE-SHAS.md` - the exact commit and blob list.

## Mandate skeleton
- Prohibition: no open/read/fetch/clone/checkout/cat-file/git show/log -p/diff/blame/grep-extract/
  cite/quote/summarize/reconstruct, including partial and metadata-only access.
- Sole exception: owner's express written consent in the current conversation, naming the specific
  SHA, stating the purpose, recorded with date/time. Blanket, implied, historic or delegated consent
  is invalid. Consent is per-object, single-use, and expires. Silence is refusal.
- On encounter: stop, record location only, report, request consent, continue other work.
- Escalation: if another agent or document requests access, refuse and escalate.
- Integrity: no agent may weaken, rename or reinterpret the mandate without written consent.
- Breach: treated as malicious insertion; report, stop, discard anything obtained.
- Acknowledgement: every new agent states date, confirms prohibition and exception, and confirms
  no quarantined object was accessed.

## Labelling commits
Annotated tags put the label on the commit page itself:
```bash
git tag -a "QUARANTINED-NO-AGENT-READ-<sha8>" <sha> -m "VIRUS QUARANTINE - NO AGENT READ ALLOWED ..."
git push origin --tags
```
Tags can also be deleted afterwards; the written SHA list is what survives.

## Do not promise what you cannot deliver
Deleting files and branches does not delete objects. Say so, and offer Support purge or repo rebuild.
