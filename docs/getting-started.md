# Get started with an invitation

This guide takes you from an invitation code to your first private repository,
Git push, and Issue.

## 0. Install gsp

Install `gsp` with Homebrew on a Mac with Apple Silicon running macOS 27 or
later:

```sh
brew install --cask gitosphere/tap/gsp
gsp --version
```

For manual installation, upgrades, shell completion, and removal, see
[Installation and operation](https://github.com/gitosphere/gsp/blob/main/docs/installation.md)
in the `gsp` repository.

## 1. Sign in

Sign in with the handle of the AT Protocol account you want to use with
Gitosphere:

```sh
gsp auth login YOUR_HANDLE
gsp auth status
```

`auth login` opens your PDS's authorization page in a browser. Review the
permissions Gitosphere asks for and approve them. The page links to the
[Terms of Service](terms.md) and the [Privacy Policy](privacy.md); by approving,
you agree to them.

Back in the terminal, `gsp` then offers to send you an email when someone
mentions you:

```text
Also get mention notifications by email? [y]es / [l]ater / [n]ever:
```

- `y`: enter your address. Gitosphere mails a six-digit code to it; enter the
  code to confirm the address. To confirm later, press Enter and run
  `gsp notify email verify CODE` within 15 minutes.
- `l`: skip for now; `gsp` asks again at your next sign-in.
- `n`: never ask again.

You can add an address any time with `gsp notify email set ADDRESS`. Even
without email, `gsp notifications list` shows your mentions; see
[Mentions and notifications](collaboration.md#mentions-and-notifications).
Gitosphere may also use the address for notices about the service, such as
changes to the Terms; see the [Privacy Policy](privacy.md#how-we-use-it).

Check that the status shows the intended account. The first account you sign in
with becomes the default, so later commands need no `--profile`. To use more
than one account, see [Accounts and profiles](concepts.md#accounts-and-profiles).

`gsp` stores the session in Keychain. Sign in separately on each Mac you use.

Signing in identifies your account; an invitation is still required to use the
service.

## 2. Redeem your invitation

Redeem the code you received:

```sh
gsp invite redeem
```

`gsp` prompts for the code without echoing it. Do not put the code in a command
argument, shell history, Issue, or log.

If the request fails and its result is unclear, such as after a timeout, `gsp`
prints an idempotency key with the error:

```text
Idempotency key: KEY
Retry with --idempotency-key KEY to apply it at most once
```

Run the same command again with `--idempotency-key KEY`, so the code is redeemed
at most once.

Confirm that your access is active:

```sh
gsp access status
```

If the code is rejected, ask the person who invited you for a new one. Do not
post the code when asking for help.

## 3. Create a private personal repository

```sh
gsp repo create my-first-repo --private
```

A name without an `ORG/` prefix creates a repository owned by your account. The
command prints the repository as `OWNER/NAME` and its Git URL. For a personal
repository, `OWNER` is your DID (`did:plc:...`). Use the printed `OWNER/NAME` in
the next commands. You can also write your handle as the owner, as in
`YOUR_HANDLE/my-first-repo`; `gsp` resolves it to your DID.

## 4. Make your first commit

Clone the empty repository, create its first branch and commit, and push it:

```sh
gsp repo clone OWNER/NAME my-first-repo
cd my-first-repo
git switch --orphan main
printf '# My first repository\n' > README.md
git add README.md
git commit -m "Initial commit"
git push -u origin main
```

`gsp repo clone` sets up Git access for this repository, so ordinary Git
commands work from then on. A private repository is visible only to you until
you add members (see [Concepts](concepts.md)).

## 5. Create your first Issue

Run these commands inside the clone from step 4. `gsp` finds the repository
from the clone, so they need no `--repo`:

```sh
gsp issue create
```

`gsp` opens your editor. Write a title on the first line and a description
below it, then save and close the editor; see
[Writing in your editor](collaboration.md#writing-in-your-editor). List the
Issues:

```sh
gsp issue list
```

The Issue is stored as a record in your own PDS. Outside the clone, add
`--repo OWNER/NAME`.

## Invite others

Once you have confirmed an email address, you can invite other people: up to two
invitations a month.

```sh
gsp notify email set ADDRESS
gsp notify email verify CODE
gsp invite create
```

`gsp notify email set` mails a six-digit code to the address; confirm it with
`gsp notify email verify` (or during sign-in, as in step 1). Then
`gsp invite create` prints a new invitation code, once. Gitosphere does not send
the code to anyone: give it to the person you are inviting yourself. Each code
can be redeemed once and lasts 30 days.

Check how many invitations you have left this month, and when the next month
starts, with:

```sh
gsp invite status
```

Months start at 00:00 Japan time (UTC+9) on the first day, and unused
invitations do not carry over. `gsp invite list` shows the invitations you have
issued, without their codes. A code you lose still counts toward the month, so
keep it until you have given it to the person you are inviting.

## Next steps

- [Move an existing Git repository](migrating-a-repository.md) to Gitosphere.
- [Concepts](concepts.md): Organizations, roles, and sharing.
- [Issues, pull requests, and coding agents](collaboration.md).
- [Your data and beta limits](data-and-limits.md).

## Troubleshooting

- `InvitationRequired`: you are signed in, but this account has not redeemed an
  invitation. Check the account with `auth status` and your access with
  `access status`.
- `DependencyUnavailable`: usually a temporary problem; retry later. For a
  command that changes something, retry with the idempotency key that `gsp`
  printed, as in step 2.
- `RateLimitExceeded` or `QuotaExceeded`: see
  [Your data and beta limits](data-and-limits.md#limits).
- `EmailVerificationRequired`: confirm an email address with
  `gsp notify email set` before issuing invitations.
- `InviteLimitReached`: you have issued every invitation allowed this month.
  `gsp invite status` shows when the next month starts.
- When asking for help, include the exact error output. For commands run with
  `--json`, include the JSON error. Never include invitation codes, session
  data, or tokens.
