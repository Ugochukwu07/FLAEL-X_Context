---
type: standard
status: living
updated: 2026-12-25
---

# Writing rules for these notes

1. **Say how it is now.** When something changes, rewrite the sentence. Do not append a paragraph that contradicts an earlier one.
2. **One topic, one note.** Link with `[[Note name]]` rather than repeating. Note names are unique, so links work from any folder.
3. **Put it in the right folder** (see [[MEMORY]]) and add it to the map there.
4. **Say who decided.** "Ugochukwu asked" and "chosen while building" are different: the second is open to change.
5. **Keep the exact names**: files, tables, endpoints, migrations, commits, env variables.
6. **Say what is unproven.** "Built" is not "live", and "live" is not "tested against the real service". Open items also go in [[Open Questions]].
7. **No secrets.** No passwords, keys, tokens or `.env` contents.
8. **Plain language**, short sentences, dates as `YYYY-MM-DD`.

## Frontmatter

```yaml
---
type: feature | engineering | operations | standard | decision | plan | product | journal
status: live | partly built | plan | living | record
updated: YYYY-MM-DD
---
```

## Feature note shape

```markdown
# Name

One sentence: what it is. Related: [[Note]].

**Status:** live / partly built, since when.

## What people see
## Rules
## Data
## API
## Not built
```
