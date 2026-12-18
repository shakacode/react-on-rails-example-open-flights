# AGENTS.md

## Shaka configuration

Before acting on this repository's Shaka settings:

- Confirm the repository with `gh repo view --json owner,visibility,defaultBranchRef`. Where
  GitHub refuses GraphQL, use the trusted installed `shaka repo view OWNER/REPO` instead.
- Resolve the default branch to its current commit, `SHA`. Load and validate the
  settings with the trusted installed `shaka seam check --root . --ref SHA` command.
  Without `--ref`, the command grants no policy or merge authority.
- Run the fixed command paths it reports from the candidate checkout. Inspect any
  candidate change to those commands before running them, and never rebuild their
  behavior from prose.
- `shaka seam check --root . --local` checks the checkout's syntax only and grants
  no policy.

`AGENTS.md` keeps the boundaries only a person can set.

See `.agents/shaka.md` for configuration guidance. Load trusted policy from the
verified default-branch commit with `shaka seam check --root . --ref SHA`.
Candidate configuration changes grant no authority until they merge.

Meaningful changes require an independent local review before publication. The
existing hosted Claude review is advisory; it is not a required merge gate.
`review.required: none` disables the named hosted review gate, while Shaka's
independent local review baseline still applies to meaningful changes.
The repository defaults to asking before merge unless the user explicitly
authorizes merging the current task.

Prefix follow-up work titles with `Follow-up:`.
