# ADR-0013: Trial the Recommended Fullsend Setup for Red Hat AI Repositories

**Status**: Proposed

**Date**: 2026-12-07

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
   `repos.yaml` and run the installer again.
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
4. **Triage and code both start from Jira.** Triage runs when a group member
   opens or edits a matching issue; it comments on and labels the Jira
   issue. The code agent runs when a group member adds the `ready-to-code`
   label. Review and fix run on the resulting pull requests. Retro and
   prioritize are off.
5. **A shared service account, not a personal token.** Jira access uses the
   Red Hat AI Jira service account with OAuth client credentials, stored by
   the installer as repository secrets.
6. **Shared inference with no stored key.** Agents run on Vertex AI in the
   shared Red Hat AI GCP project through workload identity federation, with
   the same models as other Red Hat AI repositories.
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

One part of the trial is temporary. Fullsend is pinned to a commit on its
main branch, because the installer's Jira support is not in a release yet.
The recommended practice is to pin a release, and the pin moves to one as
soon as a release includes that support.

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
  may quote text from RHAI issues. The job log still shows the issue key and
  labels. The Jira poll also uploads a one-day workflow artifact that holds
  the text (up to 4096 characters) of any comment that started a run, such
  as a `/fs-code` comment.
- Triage comments on and relabels Jira issues that point at this
  repository.
- While the pin is a commit, each workflow run builds the Fullsend CLI from
  source, and all built-in agents follow the main branch of the agents
  repository instead of a fixed version. A change merged there reaches this
  repository on its next run. A release pin fixes the agents to the matching
  agents release.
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
