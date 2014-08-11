#### Handy Git Commands

Generate a diff between two snapshots of the Sharpened Java codebase:
```
git diff 1c248bd30da80d4af1048598b23a2b5782a551fb  ad3bd95ec9feef47cf1c483d3364a58f80b6f8f3 --diff-algorithm=minimal . > 1-0-0-diff.patch
```