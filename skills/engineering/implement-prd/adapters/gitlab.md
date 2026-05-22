# GitLab adapter for /implement-prd

Uses the `glab` CLI for read/write operations. `glab` must be installed and authenticated. Fall back to `glab api` for endpoints `glab` does not wrap natively.

## fetchParent(argument)

`argument` is a GitLab issue URL (e.g. `https://gitlab.myorg.com/group/project/-/issues/123`) or a bare `#<iid>` when invoked from inside a repo with a GitLab `origin`.

- For a URL: parse the project path and iid from the URL.
- For `#<iid>`: resolve the project from `git remote get-url origin`.

Command: `glab issue view <iid> --repo <project-path> --output json`. Return: `{ id: <iid>, title, body }`.

## listChildren(parentId)

**Primary discovery — linked items API.**

```
glab api /projects/<URL-encoded-project-path>/issues/<iid>/links
```

Filter to children — issues linked via `relates_to`, `is_part_of`, or sub-issue when the project uses those. For each linked iid, fetch the issue body with `glab issue view <iid> --output json`.

**Fallback — body parse.** If the linked-items query returns zero edges, search the project for issues whose body contains `Parent PRD: #<iid>`:

```
glab api "/projects/<encoded-project-path>/issues?search=Parent+PRD:+#<iid>&in=description"
```

Warn the user that link backfill is needed and continue.

Return ordered list of `{ id: <iid>, title, body }`.

## fetchChildBody(childId)

`glab issue view <iid> --output json`, extract `description`.

## Dep edges

Two sources, merge them:

1. **Tracker-native** — the child's linked-items endpoint, filtered to `is_blocked_by` relations:
   ```
   glab api /projects/<encoded-project-path>/issues/<child-iid>/links
   ```
2. **Body parse** — the child's `## Blocked by` section.

## postComment(issueId, body)

```
glab issue note <iid> --repo <project-path> --message "<body>"
```

For multi-line bodies use a HEREDOC to preserve formatting.

## markStatus(issueId, statusName)

GitLab uses labels for w5's state vocabulary:

- Apply `implemented` (and `to-validate` on the parent only) via `--label`.
- Remove `ready-for-agent` if present via `--unlabel`.

Commands:

```
glab issue update <iid> --repo <project-path> --label implemented --unlabel ready-for-agent
# parent only:
glab issue update <parent-iid> --repo <project-path> --label implemented --label to-validate --unlabel ready-for-agent
```

GitLab auto-creates labels on first apply, so no pre-flight label-creation step is needed.

Do NOT close the parent — leave it open. The user closes it after validating.
