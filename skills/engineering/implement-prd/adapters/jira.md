# Jira adapter for /implement-prd

Uses the Atlassian MCP tools (already in the toolbelt as `mcp__claude_ai_Atlassian__*`). No external CLI required.

Before the first call, resolve the Atlassian site via `mcp__claude_ai_Atlassian__getAccessibleAtlassianResources` and remember the `cloudId` for the rest of the run.

## fetchParent(argument)

`argument` is either an Atlassian URL (e.g. `https://acme.atlassian.net/browse/PROJ-123`) or a bare Jira key matching `^[A-Z][A-Z0-9]+-\d+$`.

- For a URL: extract the issue key from the `/browse/` path segment.
- For a bare key: use it as-is.

Call `mcp__claude_ai_Atlassian__getJiraIssue` with the cloudId + issue key. Return: `{ id: <key>, title: summary, body: description }`.

If the description is in ADF (Atlassian Document Format) JSON, flatten to plain text / markdown for parsing.

## listChildren(parentId)

**Primary discovery — JQL on the parent field.** Jira's native sub-task and Epic-Story relationships both expose a `parent` field.

```
mcp__claude_ai_Atlassian__searchJiraIssuesUsingJql with jql: "parent = <parent-key> ORDER BY created ASC"
```

If that returns zero rows (older Jira projects with Epic Link but no parent field), try the Epic Link custom field:

```
jql: "'Epic Link' = <parent-key> ORDER BY rank ASC"
```

**Fallback — body parse.** If both return zero rows, search for issues whose description contains the parent key:

```
jql: "text ~ \"Parent PRD: <parent-key>\""
```

Warn the user that link backfill is needed and continue.

Return ordered list of `{ id: <key>, title, body }`.

## fetchChildBody(childId)

`mcp__claude_ai_Atlassian__getJiraIssue` with the child key. Flatten ADF if needed.

## Dep edges

Two sources, merge them:

1. **Tracker-native — issue links.** `getJiraIssue` returns `issuelinks`. Filter to link type `is blocked by` (or whatever the project uses — check via `getIssueLinkTypes`).
2. **Body parse** — the child's `## Blocked by` section.

## postComment(issueId, body)

`mcp__claude_ai_Atlassian__addCommentToJiraIssue` with the issue key and the body. Use ADF or wiki markup as the project's comment format expects; plain markdown is usually accepted as ADF text.

## markStatus(issueId, statusName)

Jira has both **transitions** (workflow-managed status changes) and **labels** (free-form tags). The mapping is project-specific. Recommended default:

1. Add labels — straightforward and project-agnostic:
   ```
   mcp__claude_ai_Atlassian__editJiraIssue with cloudId, issueIdOrKey: <key>, fields: { labels: [<existing labels...>, "implemented"] }
   ```
   - On parent: add both `implemented` and `to-validate`.
   - On children: add `implemented`.
   - Remove `ready-for-agent` if present (read current labels first, filter it out, write back).
2. Transition (optional, project-dependent):
   - Get available transitions via `mcp__claude_ai_Atlassian__getTransitionsForJiraIssue`.
   - If a transition named `In Review` / `Ready for Review` / `Done` exists and the project workflow expects it at this point, apply via `mcp__claude_ai_Atlassian__transitionJiraIssue`.
   - **Do NOT transition to a terminal "Done" state on the parent PRD** — it stays open for human validation.
   - If no clearly-named transition is available, skip the transition step and rely on labels alone. Surface this to the user in the close-out summary.

Always read the current label set before writing — `editJiraIssue` replaces the labels array; never blindly overwrite.

Do NOT transition the parent to Done — the user owns final validation.
