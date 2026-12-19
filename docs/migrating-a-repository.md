# Move an existing Git repository to Gitosphere

This page moves a repository you already have, for example one hosted on
GitHub, to Gitosphere. It assumes you have signed in and redeemed your
invitation ([Get started](getting-started.md), steps 0 to 2).

Only the Git history moves: branches, tags, and their commits. Issues, pull
requests, releases, wikis, and CI settings stay where they are.

## Before you start

- **The default branch must be `main`.** Gitosphere's default branch is
  `main`. If your repository uses another name, such as `master`, push it as
  `main` (below). Otherwise a clone checks out an empty `main`.
- **Git LFS is not supported.** A push that includes LFS files fails with
  `batch response: Repository or object not found`. Keep those files somewhere
  else, or convert them to ordinary files before you move the repository.
- **Only branches and tags can be pushed.** Other refs, such as
  `refs/notes/*` or remote-tracking refs, are rejected. Because a push is
  accepted or rejected as a whole, `git push --mirror` fails. Push branches and
  tags separately, as shown below.
- **Size limits apply.** See
  [Your data and beta limits](data-and-limits.md#limits). If a push is too
  large, push the history in parts.

## 1. Create the repository

```sh
gsp repo create NAME --private
```

Use the `OWNER/NAME` the command prints in the next steps. To create the
repository in an Organization, write `ORG/NAME`.

## 2. Add Gitosphere as a remote

Run this inside your existing clone. It adds a remote named `gitosphere` and
sets up Git access for it:

```sh
gsp repo remote set OWNER/NAME --remote gitosphere
```

## 3. Push branches and tags

If your default branch is `main`:

```sh
git push gitosphere --all
git push gitosphere --tags
```

If it has another name, such as `master`, push it as `main`, then the other
branches and the tags:

```sh
git push gitosphere master:main
git push gitosphere --all
git push gitosphere --tags
git push gitosphere --delete master
```

`--all` also pushes `master` under its own name; the last command removes
that copy from Gitosphere. Your local branch keeps its name until you rename
it with `git branch -m master main`.

## 4. Check the result

Clone the repository into a new directory and look at its branches and tags:

```sh
gsp repo clone OWNER/NAME moved-check
git -C moved-check status --short --branch
git -C moved-check branch -a
git -C moved-check tag
```

The first line of `status` should be `## main...origin/main`.

## 5. Make Gitosphere your main remote (optional)

To keep the old host as a second remote and use Gitosphere as `origin`:

```sh
git remote rename origin old
git remote rename gitosphere origin
git branch -u origin/main main
```

## Next steps

- Add members and set up who can push to `main`: [Concepts](concepts.md).
- Start using Issues and pull requests:
  [Issues, pull requests, and coding agents](collaboration.md).
