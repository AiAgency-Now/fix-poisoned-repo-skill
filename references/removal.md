# Removal - delete documents and strip references

## Delete whole documents
```bash
git rm --quiet -- "<path1>" "<path2>"
```

## Strip sentences from mixed documents
Use exact-match `sed` with a delimiter that does not appear in the text (`|`):
```bash
sed -i 's|Read \[Doc\.md\](Doc\.md) first\. ||' FILE
sed -i 's|<sentence to remove> ||' FILE
```
Rules:
- Replace with empty string; never leave "Read  first."
- After every sed, print the changed line and read it.
- Watch for `\.md` being clipped: `sed 's|foo\.md\.|foo.md.|'` typos are common. Verify links after.

## Repair dangling links
Any link pointing at a deleted path must be removed entirely, not left as a broken reference:
```bash
grep -rn "<deleted-filename>" --include=*.md . | grep -v QUARANTINE
```

## Prepend a dated "current" block instead of rewriting history
For stale-status documents, prepend a clearly dated CURRENT section and mark older status as
historical. History preserved, readers corrected:
```bash
{ printf '%s' "$NEWBLOCK"; cat FILE; } > FILE.new && mv FILE.new FILE
```

## Verify
```bash
git grep -n -i -E "<filename>|<heading>|<phrase1>|<phrase2>" HEAD -- . ; echo "(end)"
git ls-tree -r --name-only HEAD | grep -i "<name-fragment>" ; echo "(end)"
```
Both must be empty before committing.

## If the path is imported by code
Docs are safe to delete; source is not. Before removing anything under src/, worker/, lib/:
```bash
grep -rn "<basename-without-extension>" --include=*.mjs --include=*.js --include=*.ts . | head
```
A dangling import is a build break, not a cleanup.
