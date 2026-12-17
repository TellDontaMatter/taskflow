# Local Git Hooks

To enable the pre-commit hook that validates project JSON files:

```bash
git config core.hooksPath .githooks
chmod +x .githooks/pre-commit
```

This is optional. The GitHub Action provides the same check on every push/PR.
