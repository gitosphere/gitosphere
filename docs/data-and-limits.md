# Your data and beta limits

Gitosphere is a beta service. This page describes how it handles your data
today. The formal documents are the [Terms of Service](terms.md) and the
[Privacy Policy](privacy.md).

## The beta

- The service may change, pause, or stop, and data may be lost or deleted,
  sometimes without notice. Keep your own copy of anything important: your
  Git history is in your clones, and your Issues and comments are records in
  your own PDS.
- Commands, limits, and this documentation may change between releases.
- Access is by invitation. Access can be suspended.

See [Concepts](concepts.md#where-your-data-lives) for where each kind of data is
stored.

## Retention

| Data | How long Gitosphere keeps it |
| --- | --- |
| Repositories, Issues, pull requests | Until the repository is deleted (below) |
| Audit log entries that only record a successful sign-in check | 30 days |
| Other audit log entries: changes, denials, failed sign-ins | 1 year |
| Idempotency keys | 30 days; after that, the same key starts a new request |

Records in your PDS are kept by your PDS. Gitosphere does not delete them.

## Deleting a repository

```sh
gsp repo deactivate OWNER/NAME
```

The command asks for confirmation. In a script, add `--yes`.

A deactivated repository can no longer be read, cloned, or pushed to, but
nothing is deleted yet. For 90 days, an admin can restore it with
`gsp repo reactivate`. The command output shows the deadline.

After 90 days, Gitosphere deletes the repository: its Git data and its rows in
Gitosphere's database. The audit log is kept for its own retention period.

Records in PDSes are not deleted by this. For a private repository, the Space
owner can then delete the Space with `gsp space delete`. This deletes the owner's
records in the Space; other members' records stay in their own PDSes, where
they can delete them.

## Deleting the text of an Issue or comment

- `gsp issue delete-body` deletes every version of an Issue's body. The title,
  number, state, relations, and comments stay.
- `gsp issue delete-comment` and `gsp pr delete-comment` delete the text of a
  comment. Gitosphere keeps who wrote it, when, and who deleted it, and shows
  `(deleted by ROLE at TIME)` in its place.

The author, a repository admin, or a service operator can do this. It cannot be
undone, and the text can no longer be edited afterwards (`BodyDeleted`).
Gitosphere stops storing and showing the text; the original record in the
author's PDS is not deleted by this.

## Limits

To keep the shared service available, Gitosphere limits concurrent requests,
request duration, and the size of pushes. It can also limit the number of
repositories, storage, and push size per account, Organization, or repository.
The values may change during the beta.

One account can create up to 100 Issues, pull requests, comments, and reviews in
total per day. Edits and state changes do not count. The count resets at 00:00
Japan time (15:00 UTC).

| Error | Meaning | What to do |
| --- | --- | --- |
| `RateLimitExceeded` (HTTP 429) | Too many requests at once, or a paused operation | Wait for the `Retry-After` time and try again |
| `QuotaExceeded` (exit code 5) | A repository, storage, push, or daily creation limit was reached | For the daily limit, wait until 00:00 Japan time (15:00 UTC). Otherwise reduce usage. You can also ask for a higher limit |
| Git push rejected with `QuotaExceeded` or a pack size error | The push is too large | Push in smaller parts |

To see your usage and the limits that apply to you:

```sh
gsp quota usage --scope did --subject YOUR_HANDLE
gsp quota show --scope did --subject YOUR_HANDLE
```

Ask for a higher limit by opening an Issue in
[this repository](https://github.com/gitosphere/gitosphere/issues).
