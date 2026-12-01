# Failure Log

One entry per observed failure (REQ-M-08). Add the newest entry at the top. Fill in "Fix" and
"After" once they exist. Keep the "Before" numbers even after a fix: they are the baseline.

## Template

```markdown
### F-NNN: <short title>
- **Scenario:** S<n>
- **Date / found by:** YYYY-MM-DD, <name>
- **Symptom:** what we observed (include whether the run looked successful)
- **How to reproduce:** fault injected, input, command
- **Root cause:** file/function and why
- **Fix:** PR #, what changed
- **Measurement:** metric before → after (same replay baseline)
```

## Entries

_None yet. The first entries come from the baseline run._
