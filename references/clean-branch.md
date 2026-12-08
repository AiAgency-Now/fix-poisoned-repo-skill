# Clean lineage - a branch with no inherited history

## Choose the base
The commit immediately before the poisoned record was introduced:
```bash
BASE=$(git rev-parse <bad-commit>^)
git log -1 --format='%h %s' "$BASE"
git ls-tree -r --name-only "$BASE" | grep -i "<poisoned-name>"   # must be empty
git grep -l -i "<phrase>" "$BASE" -- '*.md'                      # must be empty
```

## Create the orphan branch
```bash
git checkout --orphan <clean-branch-name> "$BASE"
# add the mandate / sanitised docs here
git add -A
git commit -m "Clean branch: project records at <base>, single root commit, no inherited history"
git rev-list --count HEAD            # expect 1
git rev-list --max-parents=0 HEAD    # equals HEAD, no parents
git push -u origin <clean-branch-name>
```

## Verify remotely
```bash
gh api repos/<org>/<repo>/branches/<clean-branch-name> --jq '{sha:.commit.sha}'
gh api "repos/<org>/<repo>/commits?sha=<clean-branch-name>&per_page=100" --jq 'length'   # 1
gh api "repos/<org>/<repo>/git/trees/<clean-branch-name>?recursive=1" --jq '[.tree[]|select(.type=="blob")]|length'
```

## Recover documents that only exist on the old branch
```bash
git show origin/<old-branch>:<path> > /tmp/src.md      # read it once, then rebuild sanitised
```
Rebuild rather than copy when the document mixes policy with specification.

## Deleting the old branch (only with explicit consent)
```bash
gh api -X DELETE repos/<org>/<repo>/git/refs/heads/<old-branch>
```
State the truth: commit and blob objects remain fetchable by SHA until GitHub GC; only Support purge
or repo recreation removes them.

## Before any destructive step
```bash
git bundle create "$TMPDIR/pre-clean-$(date -u +%Y%m%dT%H%M%SZ).bundle" --all
sha256sum "$TMPDIR"/pre-clean-*.bundle
```
A bundle is the only fast restore path if a rewrite goes wrong. Record its hash in the report.

## Prove nothing was lost
```bash
git diff --stat origin/<old-branch> HEAD      # only the intended deletions should appear
git diff --name-status origin/<old-branch> HEAD | grep -v '^D'   # anything else needs an explanation
```
A count of files is not proof. The diff is.

## Check what still points at the quarantined commits
```bash
for r in $(git for-each-ref --format='%(refname:short)' refs/remotes/origin); do
  for sha in <quarantined-shas>; do
    git merge-base --is-ancestor "$sha" "$r" 2>/dev/null && echo "$r contains $sha"
  done
done
```
Recovery branches and other refs keep poisoned commits reachable. List them before claiming a purge.
