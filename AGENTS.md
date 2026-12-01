# Project instructions

## MITRE project rules

- Do not publish CUI, sensitive information, or secrets through
  `gitlab.mitre.org` Pages. Check the project content and existing
  classification guidance. If eligibility remains unclear, ask the user to
  confirm it before using `mitre-gitlab-pages`. These instructions do not
  authorize publication or audience changes.
- Bundle dependencies and assets locally rather than loading runtime CDN links.
- Use `tls-ssl-troubleshoot` for MITRE certificate errors; keep TLS verification
  enabled.
- Work within the project and explicitly supplied resources.
- Immediately report any failed MITRE resource access and its impact. Do not
  claim verification or substitute assumptions, cached content, snippets, or
  user summaries without explicit fallback authorization.

## Code and writing conventions

- Make surgical changes. Prefer built-in language or framework features and
  existing project code. Avoid new dependencies and single-use abstractions.
- Use common terms and short sentences. Keep one idea per sentence. State each
  fact once. Link to existing guidance instead of repeating it.
- Describe verified results directly. Omit filler, rhetorical teasers, and em
  dashes.
- Document required dependencies and build/preview commands.
- Put explanatory comments above code. Limit docstrings and docblocks to four
  content lines. Limit other comment blocks to two content lines. Do not count
  delimiters or blank lines.

## Git conventions

- Use native Git for repository transport. Use `glab` for GitLab resources when
  available. If the project uses `codex-gitlab-identity`, follow its transport
  and API helper instructions.
- Use Conventional Commits. Give each commit one reviewable purpose and no more
  than four body sentences. Include relevant tests and documentation.
- Use feature branches and merge requests into the default branch. `gitlab-cli`
  defines the one-time exception for initializing a verified-empty remote.
- Commit only the intended changes, preserving unrelated staged and working
  files.
- Fetch and reconcile remote changes before pushing. Never force-push the
  default branch; use `--force-with-lease` for an authorized feature-branch
  rewrite.
- Enable squash by default for merge requests. Describe the branch's cumulative
  outcome in the merge request. Run relevant checks and update documentation
  before requesting review.
