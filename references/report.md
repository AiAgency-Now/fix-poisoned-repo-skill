# Report template

Deliver five separate lists. Never blend them into one claim.

1. **Removed from the tree** - file, why, and the verifying readback (404 response or empty grep).
2. **Stripped in place** - file, the sentences and links removed, a before/after excerpt.
3. **Retained deliberately** - engineering proof, runbooks, mandates; one line each on why.
4. **Historical only** - commit and blob SHAs still resolvable by SHA, with their quarantine status.
5. **Not verified** - anything needing credentials, dashboard access, or a human identity.

Also state:

- The branch used, its head SHA, and the commit count on that branch.
- The exact search terms run, and the zero-result evidence for each.
- What you did NOT do (force-push, history rewrite, repo deletion) and the reason.

## Honesty rules

- Never say "history purged" after a branch delete or a force-push. The objects remain fetchable by SHA.
- Never state as fact that a document is malicious. Report the owner's assertion as an assertion, and
  describe what the document actually contains.
- Never claim a critic or second agent reviewed the work unless one actually did.
- Never report a count you did not measure in this session.
