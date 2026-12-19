# Reviewing a pull request: an example

This page follows one pull request from opening to merge. Alice writes the
change, and Bob, a `writer` in the same repository, reviews it. Both run the
commands inside their own clone of the repository (see
[Get started](getting-started.md)), so the examples need no `--repo`.

Commands that take a body, such as `pr comment` and `pr review`, open your
editor when you leave out `--body`; see
[Writing in your editor](collaboration.md#writing-in-your-editor).

## Rounds

A pull request is reviewed in rounds. Opening it starts round 0. Every push
that changes the branch starts the next round. Comments and reviews belong to
the round they were written in, and only reviews of the current round count
toward a merge. When the base branch moves on without changing where the
branches split, the round stays the same.

## 1. Alice opens the pull request

```sh
git switch -c add-login
git commit -am "Add login"
git push -u origin add-login

gsp pr create
```

`pr create` opens Alice's editor for the title and description. Writing
`Closes #12` in the description closes Issue 12 when the pull request is
merged.

## 2. Bob reads the change

```sh
gsp pr view 1
gsp pr diff 1
```

`pr diff` shows the diff of the current round; `--round N` shows an earlier
one.

## 3. Bob comments on lines

A comment can point at lines of the diff with `--at PATH:LINE` or
`--at PATH:START-END`. Lines removed by the change are on the base side:
`--at base:PATH:LINE`. Without `--at`, the comment is about the whole pull
request.

```sh
gsp pr comment 1 --at src/login.swift:18 --severity low
gsp pr comment 1 --at src/login.swift:42 --severity high --blocking
```

Each command opens Bob's editor for the text. The first comment is a remark:
it does not stop the merge. The second is a blocking finding: it starts a
thread that stops the merge until it is resolved. `--severity` takes `info`,
`low`, `medium`, `high`, or `critical`.

## 4. Bob records a decision

```sh
gsp pr review 1 --request-changes
```

A review is one of `--approve`, `--request-changes`, or `--comment`. Only each
reviewer's latest review of the current round counts. A request for changes
stops the merge until Bob approves, or until a push starts a new round.

## 5. Alice answers and pushes a fix

Alice reads the comments and the reviews:

```sh
gsp pr comments 1
gsp pr reviews 1
```

She can answer a comment in its thread. `pr comments --json` gives each
comment's `uri`:

```sh
gsp pr comment 1 --reply-to COMMENT_URI
```

Then she fixes the code and pushes. The push starts round 1:

```sh
git commit -am "Check the token before use"
git push
```

Bob's request for changes belonged to round 0, so it no longer stops the
merge. His blocking thread stays open. Because Alice changed the lines it
points at, it is now waiting for a re-check. A blocking thread on lines that
did not change stays unresolved in the new round.

## 6. Alice proposes that the finding is addressed

`pr threads` lists the blocking threads, where they stand, and where the lines
are in the current round:

```sh
gsp pr threads 1
```

Each thread shows its state (`unresolved`, `pendingRecheck`, or `resolved`),
the round and place it was raised, the URI of its first comment, and the code
it points at.

As the author of the pull request, Alice cannot close Bob's finding herself.
She proposes a verdict with the thread's URI:

```sh
gsp pr resolve 1 --thread THREAD_URI --verdict addressed \
  --reason "The token is checked before use."
```

The verdict is `addressed` or `no-longer-applies`. The proposal changes
nothing yet; `pr threads` shows it as `Proposed:` until Bob answers.

## 7. Bob checks the fix and decides

Bob reads the new round's diff and the thread:

```sh
gsp pr diff 1
gsp pr threads 1
```

If the fix is right, he gives the same verdict, and the thread is resolved:

```sh
gsp pr resolve 1 --thread THREAD_URI --verdict addressed \
  --reason "Confirmed in round 1."
```

If the problem remains, he answers `--verdict still-applies` instead. The
thread stays open, and Alice pushes another fix before proposing again.

A thread is decided by the person who started it, or by an owner or admin of
the repository. Once resolved, it stays resolved; a new problem is a new
finding.

## 8. Bob approves

```sh
gsp pr review 1 --approve
```

If Bob leaves the editor empty, `gsp` asks before sending an approval without
a body. The author's own approval never counts.

## 9. Merge

`pr status` shows whether the pull request can be merged:

```sh
gsp pr status 1
```

```text
Pull request #1
Review: approved
Approvals: 1/1
Approvers: bob.example.com (did:plc:...)
Blocking findings: 0
Mergeable: yes
Reasons: none
```

`Approvals` shows the approvals of the current round and the number the branch
rules require. `Reasons` lists what stops the merge, if anything.

Merge the commit that was reviewed. Pass its full SHA, so that a push after the
review cannot slip into the merge, and try a dry run first:

```sh
gsp pr merge 1 --match-head-commit FULL_HEAD_SHA --dry-run
gsp pr merge 1 --match-head-commit FULL_HEAD_SHA
```

By default, merging into `main` needs an owner or admin of the repository, and
merging into other branches needs the `writer` role. The branch rules can
change this, and can require approvals; with none required, `Approvals` shows
`/0`.

## What stops a merge

| Reason | How it clears |
| --- | --- |
| A request for changes in the current round | The reviewer approves, or a push starts a new round |
| A blocking thread that is unresolved or waiting for a re-check | The thread's author, or an owner or admin, resolves it |
| Fewer approvals than the branch rules require | Reviewers other than the author approve the current round |
| The branch moved since the reviewed commit | Review the new round, then merge its head |
