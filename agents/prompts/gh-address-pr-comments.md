# Address PR Comments

Resolve actionable review comments for a PR, one-by-one.

## Steps

1. Fetch PR data + comments
```bash
gh pr view {PR_NUMBER} --json title,body,state,author,headRefName,baseRefName,url,reviews
gh api repos/{OWNER}/{REPO}/pulls/{PR_NUMBER}/comments
gh api repos/{OWNER}/{REPO}/issues/{PR_NUMBER}/comments
```

2. Checkout PR
```bash
gh pr checkout {PR}
```

3. Collect comments (review + issue comments)
```bash
gh pr view {PR_NUMBER} --json title -q .title
gh api repos/{OWNER}/{REPO}/pulls/{PR_NUMBER}/comments
gh api repos/{OWNER}/{REPO}/issues/{PR_NUMBER}/comments
```

4. Identify actionable comments in the requested scope. Ask only about conflicting or unclear requirements.

5. For each in-scope item
- Show relevant code context
- Make the smallest correct change
- Add or update tests when needed and run the relevant checks. Report any unverified items.

6. Summary
```bash
git status --short
git diff --stat
```
