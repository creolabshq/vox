# Issue tracker

Issues and specs live in [creolabshq/vox on GitHub](https://github.com/creolabshq/vox/issues). The repository is public. Keep secrets, private transcripts and machine identifiers out of published material.

Use native T3 Code tools when available. Link each issue you file or take on with `link_issue`. For unsupported issue operations or outside T3 Code, use `gh` with `--repo creolabshq/vox` after verifying the target with `gh repo view`.

- Publish with `gh issue create`. Supply Markdown via `--body-file -`.
- Find and read with `gh issue list` and `gh issue view --comments`.
- Update with `gh issue edit`, discuss with `gh issue comment` and resolve with `gh issue close`.

Keep pull requests out of the issue triage queue.

## Wayfinding operations

The current map is [Vox · Piloter plusieurs threads T3 Code à la voix depuis son téléphone](https://github.com/creolabshq/vox/issues/1). Use it for this effort.

- Create a single map issue with `wayfinder:map`. Create each decision as a sub-issue with `--parent` or attach it with `gh issue edit <child> --parent <map>`.
- Give each child exactly one label from `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling` or `wayfinder:task`. Keep triage labels off maps and decisions.
- Once all issues exist, use `gh issue edit <child> --add-blocked-by <blocker>` for each dependency. Refer to issues by linked title in prose.
- Read the map with `gh issue view <map> --json body,subIssues`. In map order, check each open child with `gh issue view <child> --json state,assignees,blockedBy`. The frontier contains unassigned open children with no open blockers.
- Recheck the chosen child and claim it with `gh issue edit <child> --add-assignee @me` before working.
- Post the answer as a comment, close the child, then refresh the map and append a linked title and one-line finding under `## Decisions so far`. Preserve concurrent edits.
