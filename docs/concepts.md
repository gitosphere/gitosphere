# Concepts

## Accounts and profiles

You sign in to Gitosphere with an AT Protocol account. Your account's DID
(`did:plc:...`) identifies you in roles, Issues, and pull requests; `gsp` shows
handles next to DIDs where it can.

A `gsp` profile remembers which account and service a command uses. If you use
one account, you never need to name a profile: the first account you sign in
with becomes the default.

To use several accounts, for example your own and one for a coding agent, sign
in to each under its own profile name:

```sh
gsp --profile agent auth login AGENT_HANDLE
```

Commands then use the default profile unless you pass `--profile NAME`. To
change the default:

```sh
gsp auth use agent
```

A clone made with `gsp repo clone` remembers the profile it was cloned with.
Inside it, commands that find the repository from the clone work only with that
profile; with another profile they stop with `RepositoryContextMismatch`. Use
the clone's profile there, or name the repository with `--repo OWNER/NAME`.

Scripts and agents should pass `--profile` explicitly, so that changing the
default does not change which account they act as.

## Organizations and repositories

- A **repository** is a Git repository with its Issues and pull requests. It is
  owned either by your account or by an Organization.
- An **Organization** groups repositories and people. Whoever creates it becomes
  its `owner`:

  ```sh
  gsp org create --name my-org
  gsp repo create my-org/my-repo --private
  ```

Repositories are addressed as `OWNER/NAME`, where `OWNER` is an Organization
name or, for a personal repository, the account's DID or handle. Output always
shows the DID.

## Roles

Access is decided by Gitosphere from roles. Nothing is allowed unless a role
allows it.

| Role | Can |
| --- | --- |
| `reader` | Read the repository, clone and fetch, read Issues and pull requests |
| `writer` | Everything a reader can, plus push, create and edit Issues and pull requests, comment, review, and merge where the branch rules allow |
| `admin` | Everything a writer can, plus manage members and branch rules, and deactivate or restore the repository |
| `owner` | Everything an admin can; Organization owners also register the Organization's Space syncer |

Roles can be given on an Organization, where they apply to its repositories, or
on a single repository:

```sh
gsp member add --repo OWNER/NAME --account alice.example.com --role writer
gsp member add --organization my-org --account alice.example.com --role reader
```

`--account` takes a DID or a handle. `member remove` asks for confirmation; see
[automation](collaboration.md#coding-agents) for scripts.

Branch rules can restrict pushes further. For example, a rule can require a
pull request with approvals before `main` changes. When a push is rejected,
`gsp ruleset check` explains which rule applied.

Approving a pull request never counts the author's own review.

## Public and private repositories

| | Public (`--public`) | Private (`--private`) |
| --- | --- | --- |
| Who can read | Anyone with access to the service; listed by `gsp repo search` | Only people with a role |
| Where records are stored | Ordinary records in each author's PDS, readable by anyone | Records in an Atproto Space in each author's PDS |

The visibility is chosen when the repository is created.

During the invitation-only beta, even public repositories can be read only by
accounts that have redeemed an invitation.

## Where your data lives

| Data | Stored in |
| --- | --- |
| Git objects and branches | Gitosphere's servers |
| Repository records, Issues, comments, pull requests, reviews | Records in the PDS of the person who wrote them |
| A copy of those records, used for lists and search | Gitosphere's database |
| Organizations, roles, branch rules | Gitosphere's database |
| An audit log of access decisions and changes | Gitosphere's database (see [retention](data-and-limits.md#retention)) |

Because records live in each author's PDS, your Issues and comments stay in your
own data repository. Gitosphere decides who can read the records of private
repositories: the PDS that hosts a Space asks Gitosphere, and Gitosphere answers
from the current roles.

For a private repository, the Space belongs to the account that created the
repository (the Space owner). Each member's records are stored in their own
PDS, inside that Space.
