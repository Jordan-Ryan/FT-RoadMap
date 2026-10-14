# Agent notes

Read [docs/STATE.md](docs/STATE.md) and list the git tree before editing:

```bash
git ls-tree -r HEAD --name-only
```

The repository name is `FT-RoadMap`. No file defines an expansion of that name, a product, or a stack.

## Docs edits

Keep docs-only edits to markdown files. Record setup and run commands in `README.md` only when a manifest, script, or config file in this repository defines the command. Update `docs/STATE.md` when the file inventory changes.

## Checks

Match every setup and run step to a file that exists in the tree. When a document cannot be checked that way, say so in the pull request body and leave the file in place.
