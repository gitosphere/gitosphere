# Gitosphere

Gitosphere is a permissioned Git collaboration platform built on
[AT Protocol](https://atproto.com). For now, you use it only through the `gsp`
command-line tool. `gsp` also includes a skill for coding agents.

Gitosphere is in an invitation-only beta. This repository holds the
documentation for invited users.

## What you can do in the beta

- Sign in with your AT Protocol account, such as a Bluesky account.
- Create public and private Git repositories, owned by your account or by an
  Organization, and use ordinary Git to clone, fetch, and push.
- Share repositories with other people by giving them a role: `reader`,
  `writer`, `admin`, or `owner`.
- Track work with Issues: comments, sub-issues, and blocking relations.
- Review changes with pull requests: review rounds, line comments, blocking
  findings, approvals, and merge.
- Let coding agents do the same through `gsp` and its Agent Skill, with JSON
  output and stable exit codes.

Issues, comments, and pull requests are stored as records in your own AT
Protocol data repository (your PDS). Records of private repositories are kept
in an Atproto Space, readable only by the people Gitosphere allows.

## Documentation

1. [Get started with an invitation](docs/getting-started.md): from an
   invitation code to your first private repository, Git push, and Issue.
2. [Concepts](docs/concepts.md): Organizations, repositories, roles, and where
   your data is stored.
3. [Issues, pull requests, and coding agents](docs/collaboration.md): the daily
   workflow.
4. [Reviewing a pull request](docs/reviewing-pull-requests.md): one pull
   request from opening to merge, with review rounds and blocking findings.
5. [Your data and beta limits](docs/data-and-limits.md): retention, deletion,
   limits, and what the beta does not promise.
6. [Move an existing Git repository](docs/migrating-a-repository.md): push
   the branches and tags of a repository you already have.
7. [Terms of Service](docs/terms.md) and [Privacy Policy](docs/privacy.md):
   what you agree to when you approve Gitosphere, and how your personal
   information is handled.

`gsp` itself is documented in [gitosphere/gsp](https://github.com/gitosphere/gsp):
installation, upgrades, shell completion, and the full command reference.

## Requirements

- A Mac with Apple Silicon running macOS 27 or later. `gsp` is currently
  released for macOS on arm64 only.
- An AT Protocol account on a PDS that supports Atproto Spaces, such as
  `bsky.social`.
- An invitation code.
- Git.

## Getting help

- Questions, problems with the service, and feedback: open an Issue in
  [this repository](https://github.com/gitosphere/gitosphere/issues).
- Bugs in the `gsp` command: open an Issue in
  [gitosphere/gsp](https://github.com/gitosphere/gsp/issues).

Include the exact error output and, if asked, the output of
`gsp --version --verbose`. Never post invitation codes, tokens, or session data.
