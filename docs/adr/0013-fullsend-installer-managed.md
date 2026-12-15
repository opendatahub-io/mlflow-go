# ADR-0013: Trial the Recommended Fullsend Setup for Red Hat AI Repositories

**Status**: Accepted

**Date**: 2026-12-07

**Supersedes**: [ADR-0012](0012-fullsend-automation.md)

**Authors**: @jwm4

## Context

Red Hat AI is settling on one recommended way to set up Fullsend with Jira,
so that every repository gets the same setup from the Fullsend installer and
can be upgraded the same way. The recommendation covers how issues are
selected, who may start agents, which credentials are used, where inference
runs, and how a public repository is protected when its Jira project is not
public.

Before the recommendation is rolled out to more repositories, it needs to be
proven end to end on a real one: installed by the installer with no hand
edits, and exercised from a Jira issue through to a pull request.

mlflow-go is a good place to do that. It already uses Fullsend
([ADR-0012](0012-fullsend-automation.md)), its work is tracked in the RHAI
Jira project, and it is quiet enough that a trial will not disrupt other
work. Its current Fullsend setup was written by hand before the installer
could configure Jira, and it has since stopped working (see Notes), so
replacing it costs nothing.

## Decision

Use mlflow-go as the first repository on the recommended setup, installed and
managed by the Fullsend installer. What is learned here feeds back into the
recommendation before other repositories adopt it.

The recommended practices being trialled:

1. **One file, managed by the installer.** `repos.yaml` at the repository
   root is the only Fullsend file edited by hand. The installer renders
   `.fullsend/config.yaml` and the workflows `fullsend.yaml`,
   `fullsend-fork-pr.yaml`, `fullsend-poll-jira.yml` and `prioritize.yml`
   under `.github/workflows/` from it. To change a setting or upgrade, edit
   `repos.yaml` and run the installer again (see Notes).
   `repos.yaml` carries no hand-written comments: whenever the installer
   has something to record in the file, it rewrites the whole file and does
   not keep them. This ADR is where the settings are explained.
2. **Issues are selected by the Jira "URL" field.** An RHAI issue belongs to
   this repository when its "URL" field is
   `https://github.com/opendatahub-io/mlflow-go`. In RHAI that field is set
   only on issues someone wants Fullsend to work on, so setting it is the
   opt-in.
3. **A broad, existing Jira group may start agents.** Members of
   `jira-software-users-redhat` can start agents from a matching issue.
   Nothing has to be maintained per repository and no individuals are
   listed in a public file. Starting an agent is not merging: a run produces
   a pull request that this repository's reviewers and CI still decide on.
   Looking up group membership requires the service account to hold Jira's
   "Browse users and groups" global permission. Without it nobody is
   authorized and no agent starts.
4. **Triage and code both start from Jira.** Triage runs when a group member
   opens a matching issue, edits its summary or description, or adds the
   `ready-for-triage` label; it comments on and labels the Jira issue. The
   code agent runs when a group member adds the `ready-to-code` label. To
   ask again, remove the label and add it back. Labels added by anyone
   outside the group are ignored (`labels: allowlist`). Review and fix run
   on the resulting pull requests. Retro and prioritize are off. RHAI is
   listed under `connections.jira.allowed_targets` because triage cannot
   change labels on an issue without it. The entry also lets agents create
   issues, change an issue's status and change components in RHAI.
5. **A shared service account, not a personal token.** Jira access uses the
   Red Hat AI Jira service account with OAuth client credentials, stored by
   the installer as repository secrets.
6. **Shared inference with no stored key.** Agents run on Vertex AI in the
   shared Red Hat AI GCP project through workload identity federation, with
   the same models as other Red Hat AI repositories. The `wif_provider`
   path in `repos.yaml` was created by `fullsend inference provision` and
   is not a secret.
7. **Privacy settings for a public repository, plus a rule.** For runs
   started from Jira, the agent conversation is kept out of the run artifact
   and agent output out of the job log. The settings do not cover everything
   (see Consequences), so the rule is: **whoever points an issue's "URL"
   field at this repository, or adds `ready-to-code`, vouches that the
   issue's text and comments are safe to act on and safe to publish.**
   Issues with customer, embargoed or otherwise confidential content are not
   used.

To make this possible, the hand-written setup from ADR-0012 is removed: the
dispatcher, the custom Jira poll and dispatch workflows, and everything
under `.fullsend/`.

Fullsend is pinned to a release, which also fixes the built-in agents to the
matching agents release. The trial started on a commit from Fullsend's main
branch, because no release included the installer's Jira support yet. v0.59.0
is the first release that does.

## Alternatives Considered

### Alternative 1: Trial on a new or personal test repository

Rejected: the installer has already been shown to work on a test
repository. What is unproven is a real Red Hat AI repository with the shared
service account, the shared inference project and a team's actual Jira
issues.

### Alternative 2: A team group or named accounts instead of the broad group

Rejected as the default: a list needs an edit for every joiner and publishes
individuals in a public file, and a team group has to be created and
maintained. The costs of the broad group are that anyone in it can spend
this repository's inference budget and can cause a pull request the
maintainers then review or close. A repository where that happens in
practice should move to a team group. Watching for it here is part of the
trial.

### Alternative 3: Do not connect a private Jira project to a public repository

Fullsend's guidance prefers a private repository for a private Jira project.
Many Red Hat AI repositories are public and tracked in RHAI, so the
recommendation has to work for that case to be useful.
The privacy settings plus the vouching rule are the answer being trialled.

### Alternative 4: Code from Jira only, with triage on GitHub only

A more cautious setup, where every Jira-started run begins with a
deliberate label. Rejected as the default: because issues are selected by
the "URL" field, triage only sees issues someone has already pointed at
this repository, and repositories that track work in Jira would otherwise
get no triage at all.

## Consequences

### Positive

- The recommended setup is tested on a real repository before others adopt
  it, and problems are found here first.
- One file to maintain, and an upgrade is a pin change plus an installer
  run.
- No personal credential and no stored model key.
- The same setup as other Red Hat AI repositories, so guidance carries over
  in both directions.

### Negative

- This repository carries the risk of being first. Practices may change as
  a result of the trial, which means further changes to `repos.yaml` here.
- Pull requests, commits and branch names written by agents are public and
  may quote text from RHAI issues. The job log still shows the issue key,
  URL, type and labels and the Jira account ID of the person who asked. The
  Jira poll also uploads a one-day workflow artifact that holds
  the text (up to 4096 characters) of any comment that started a run, such
  as a `/fs-code` comment.
- Triage comments on and relabels Jira issues that point at this
  repository.
- The `allowed_targets` entry covers the whole RHAI project, because
  Fullsend has no narrower setting. An agent run here is therefore
  permitted to create or change RHAI issues that do not point at this
  repository.
- Triage starts on its own only for an issue created in the 24 hours
  before the Jira poll first sees it. Pointing an older issue at this
  repository does not start triage. For an older issue, a group member
  edits its summary or description, adds the `ready-for-triage` label, or
  comments `/fs-triage`.
- The AISDLC epic skill and its epic-with-children handling are removed. The
  built-in code agent treats each Jira issue on its own.
- Between merging the removal and merging the installer's pull request,
  Fullsend is off in this repository.

### Neutral

- SDK runtime behavior and public APIs are unchanged.
- The Fullsend GitHub Apps and the hosted token mint are unchanged.
- The trial is complete when a Jira issue has gone from label to pull
  request on the installed setup. That test happens after the installer's
  pull request merges.

## Notes

### Changing a setting or upgrading

1. Edit `repos.yaml`. To upgrade, set `github.fullsend_ref` to a released
   tag of `fullsend-ai/fullsend`. Use a full commit SHA only when you need a
   change that is not in a release yet: the built-in agents then come from
   the main branch of `fullsend-ai/agents` and can change between runs.
2. Use a `fullsend` CLI built from that same ref. For a release, download
   it from the
   [Fullsend releases page](https://github.com/fullsend-ai/fullsend/releases).
   For a commit, check it out and run `make go-build`.
3. As someone with write access to this repository, run
   `fullsend repos install -f repos.yaml opendatahub-io/mlflow-go --dry-run`,
   then the same command without `--dry-run`. The first install also takes
   `--jira-client-id` and `--jira-client-secret` (the Jira service
   account's OAuth credential) and stores them as repository secrets. Later
   runs reuse the stored secrets. Do not type the secret on the command
   line: pass it from an environment variable or a secret store so it stays
   out of shell history.
4. Merge the pull request the installer opens, and commit what the
   installer changed in `repos.yaml`.

When the installer has something to record in `repos.yaml` (the first
install, or a signing key rotation), it rewrites the whole file in its own
layout, with a dated two-line header of its own. On the first install it
adds a `trace_context` block, which identifies
this installation and holds the public half of the key that signs its run
traces. That block is not secret (the private half is a repository secret)
and is not edited by hand.

### Why the previous setup could be replaced

The setup recorded in ADR-0012 no longer runs, which is why replacing it
loses nothing. Its Jira poll has failed with `401 Unauthorized` since
2026-11-16 because it uses a personal API token that is no longer valid,
and the `FULLSEND_OPENAI_API_KEY` secret its agents ran on is no longer
present. No agent has run since 2026-11-02. It pinned a Fullsend commit
(`af8cd475`) from before the installer could configure Jira, so it could
not be brought up to date by changing a pin. It also targeted AISDLC epics
because the personal token could not read project roles in RHAI; the
service account and group-based authorization remove that constraint.

## References

- [ADR-0012](0012-fullsend-automation.md), which this supersedes
- [Fullsend `repos` command](https://github.com/fullsend-ai/fullsend/blob/main/docs/cli/repos.md)
- [Fullsend Jira guide](https://github.com/fullsend-ai/fullsend/blob/main/docs/guides/user/jira-integration.md)
