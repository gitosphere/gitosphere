# Issues, pull requests, and coding agents

Run the examples inside a clone made with `gsp repo clone` (see
[Get started](getting-started.md)). There, `gsp` finds the repository from the
clone. Elsewhere, or for another repository, add `--repo OWNER/NAME`.

## Writing in your editor

Issues, pull requests, comments, and reviews are written in your editor, as
with `git commit`: when you run a command in a terminal without giving the
text, `gsp` opens your editor. It opens the first editor set in `GITOSPHERE_EDITOR`,
`GIT_EDITOR`, `VISUAL`, or `EDITOR`, and `vi` when none is set. `gsp` does not
read Git's `core.editor` setting; if you set your editor only there, set one of
these variables too. To use a different editor for `gsp` only:

```sh
export GITOSPHERE_EDITOR="code --wait"
```

The editor must stay open until you finish; for a graphical editor, use its
wait option. Save and close the editor to send the text. For a title and body,
the first line is the title and the rest is the body.

To skip the editor, give the text on the command line, such as
`--title "Fix the login" --body "Steps to reproduce..."`, or read longer
Markdown from a file with `--body-file PATH`. Without a terminal, as in a
script, `gsp` never opens an editor, and the text options are required.

## Issues

```sh
gsp issue create
gsp issue list
gsp issue view 1
gsp issue comment 1
gsp issue close 1
```

`issue create` and `issue comment` open your editor. To change an Issue's
title or body later, run `gsp issue edit 1`; your editor opens with the current
text.

Issues can be connected: `issue edit` adds or removes one relation at a time,
such as `--parent`, `--add-related`, or `--add-blocking`, and `issue list` can
filter by them.

## Pull requests

Push a branch with Git, then open a pull request from it:

```sh
git switch -c add-login
git commit -am "Add login"
git push -u origin add-login

gsp pr create
```

`pr create` opens your editor for the title and description, and opens a pull
request from the current branch into the repository's default branch. Use
`--head BRANCH` and `--base BRANCH` to choose other branches. `gsp pr edit 1` changes the title or
description later.

Each push to the branch starts a new review round. Reviewers read the diff,
comment on lines, and record a decision:

```sh
gsp pr diff 1
gsp pr comment 1 --at src/login.swift:42 --severity medium --blocking \
  --body "Check the token before using it."
gsp pr review 1 --approve
```

Without `--body`, `pr comment` and `pr review` open your editor. An approval
left empty is sent only after you confirm it.

A blocking finding stays open until someone gives it a verdict with
`pr resolve`; [Reviewing a pull request](reviewing-pull-requests.md) walks
through a full review. `pr status` shows the approvals, the open findings, and whether
the pull request can be merged. Merge the exact head that was reviewed, after a
dry run:

```sh
gsp pr status 1
gsp pr merge 1 --match-head-commit FULL_HEAD_SHA --dry-run
gsp pr merge 1 --match-head-commit FULL_HEAD_SHA
```

`Closes #N` in the pull request body closes Issue N when the pull request is
merged.

## Mentions and notifications

Write `@handle` in an Issue, a pull request, or a comment to mention someone:

```markdown
@alice.example.com could you check the token handling?
```

Gitosphere links the mention to the account when the text is saved. A handle
that does not resolve to an account stops the save, and the error names it. To
write `@handle` without mentioning anyone, write `\@handle`.

The mentioned person is notified when they can read the repository. Mentioning
yourself notifies no one, and editing a text notifies only people newly
mentioned.

Read your notifications with `gsp`:

```sh
gsp notifications list
gsp notifications show ID
gsp notifications read --all
```

`list` shows unread notifications, newest first; add `--all` to include read
ones. `show` opens the Issue or pull request and marks the notification read.

To be told elsewhere, add a destination:

```sh
gsp notify email set you@example.com
gsp notify email verify CODE
gsp notify status
gsp notify test
```

`notify email set` mails a six-digit code to confirm the address. A
notification says who mentioned you, where, and the command to open it; it does
not include the text. An [ntfy](https://ntfy.sh) topic also works as a
destination: `printf '%s' 'https://ntfy.sh/YOUR_TOPIC' | gsp notify webhook set --url-file -`.
The URL is read from standard input so that it does not appear in your shell
history; keep the topic name hard to guess.

### When a notification cannot be sent

When a destination does not answer, Gitosphere sends again for up to 24 hours
and then gives up. When it refuses, as a webhook URL that does not exist or a
rejected email address does, Gitosphere gives up at once. Your notifications stay in
`gsp notifications list` either way. When it gives up:

- You, the mentioned person, see one line after your next `gsp` command, at
  most once an hour:

  ```text
  Warning: 1 unread notification could not be delivered to your notification destinations. See: gsp notify status
  ```

  `gsp notify status` shows each recent send and why it failed. Fix or replace
  the destination, then check it with `gsp notify test`. Reading the
  notifications stops the line.
- You, the writer, get a notification when a mention reached none of the
  person's destinations:

  ```text
  Could not notify @bob.example of your mention in OWNER/NAME#12
  ```

  `gsp notifications show ID` lists everyone it did not reach. The reason stays
  with the mentioned person. Mention them again in a new comment, or reach them
  another way.
- If many sends fail at once, for example while email is down, Gitosphere's
  operators are alerted and send them again once it is fixed.

## Following activity

`gsp events watch` prints new Issue and pull request events as JSON lines, for
scripts and agents that wait for a review or a merge.

## Coding agents

Agents use the same `gsp` commands and the same roles as people. Give an agent
its own AT Protocol account and profile when you want its actions to be
attributed to it, and give that account only the role it needs.

The `gsp` release includes an Agent Skill that teaches agents these commands.
Copy the whole `skills/gsp` directory into the skill location of your agent;
see the [gsp README](https://github.com/gitosphere/gsp#agent-skill).

Conventions that keep automation safe:

- Pass `--profile` and `--repo` explicitly, so that the account and the
  repository do not depend on the default profile or the current directory.
- Use `--json` for output and `--non-interactive` so that no prompt blocks.
- Every create or change takes an optional `--idempotency-key`; `gsp`
  generates one when you leave it out. Repeating a request with the same key
  returns the first result instead of doing it twice. When a script may retry,
  choose the key yourself and pass it. When a write fails and its result is
  unclear, the JSON error carries the generated key in `error.idempotencyKey`;
  retry with that key.
- Commands that remove or stop something, such as `repo deactivate`,
  `member remove`, and the `delete` commands, ask for confirmation. Without a
  prompt (with `--json`, `--non-interactive`, or no terminal), they need
  `--yes`; otherwise they change nothing and exit `64`.
- Use `--dry-run` before merges and other changes when it is available.
- Pass multi-line Markdown with `--body-file PATH` (or `--body-file -` for
  standard input) rather than an escaped `--body` string, and read the result
  back to check it.
- Act on the exit code:

| Exit | Meaning |
| --- | --- |
| 0 | Success |
| 1 | Unexpected failure; for a write, check the result before repeating it |
| 2 | Cancelled |
| 3 | The service rejected the request; read the error code |
| 4 | Authentication or session problem |
| 5 | Access denied |
| 6 | Event cursor expired |
| 64 | Invalid usage, or input rejected before sending; nothing was sent |
| 75 | Temporary failure; retry. For a write, retry with the same idempotency key |
