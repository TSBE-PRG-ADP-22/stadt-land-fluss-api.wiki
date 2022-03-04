# Commit message
To have consistent commit messages throughout the whole project we use the following pattern:
```
<type>(<ticket>): <subject>
```

Commit messages are split up into three parts:
1. `<type>`: What kind of commit. (e.g. `fix`)
2. `<ticket>`: Ticket reference in brackets. (e.g. `(#420)`)
3. `<subject>`: Description of what changed in imperative, present tense. (e.g. `create button component`)

Examples:
```
fix(#123): add missing semicolon
feat(#777): create lobby page
refactor(#420): move icons into own component
```

See full [reference](https://gist.github.com/brianclements/841ea7bffdb01346392c) for more information.

# Branch names
Use the following pattern for branch names:
```
<type>/<ticket>-<title of ticket or something short that makes sense>
```

Examples:
```
fix/#123-ticket-title
feature/#123-ticket-title
refactor/#123-ticket-title
```