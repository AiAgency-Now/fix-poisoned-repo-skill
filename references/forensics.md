# Forensics - find every occurrence before deleting

Work repository-wide, not file-by-file. Four search dimensions; run all four.

## 1. Exact identifiers
```bash
git rev-list --all --objects | grep -i "<filename-fragment>"     # every blob ever
git log --all --oneline -- "<path>"                              # commits touching the path
```

## 2. Phrase search (catches records that never name the file)
```bash
git log --all --format='%h %s' -S"<distinctive phrase 1>" | head -20
git log --all --format='%h %s' -S"<distinctive phrase 2>" | head -20
```
Use 3-5 phrases: the heading, a quoted error string, a unique sentence, an internal codename.

## 3. Live-tree references
```bash
git grep -n -E "<filename>|<heading>|<phrase>" HEAD -- '*.md' '*.json' '*.yml'
grep -rn "<deleted-path>" --include=*.md .        # dangling links to a deleted file
```

## 4. Ref and branch coverage
```bash
git for-each-ref --format='%(refname:short)' refs/remotes/origin
for b in $(git for-each-ref --format='%(refname:short)' refs/remotes/origin); do
  git cat-file -e "$b:<path>" 2>/dev/null && echo "present on $b"
done
```

## Output
A table: path | blob SHA | introducing commit | referencing commits | referencing files | branches.
That table is the deliverable and the basis for the quarantine SHA list.

## Pitfall
Searching only by filename is the #1 miss. Phrase search finds the same incident recorded under
different filenames by different agents.

## 5. Commit messages (missed by `-S`)
`-S` searches diffs, not messages. A removal commit titled "delete the blocker record" keeps the
term in `git log` forever:
```bash
git log --all --oneline --grep="<phrase>" | head -20
```
Prefer neutral removal messages ("Remove superseded governance record") so the term does not spread.
