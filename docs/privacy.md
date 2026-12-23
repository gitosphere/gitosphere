# Privacy Policy

Last updated: December 24, 2026

This policy describes how Noriaki Watanabe, an individual in Japan ("we",
"us", or "our"), handles personal information in Gitosphere ("the Service").
It is part of the [Terms of Service](terms.md).

## Where your data lives

Gitosphere is built on the AT Protocol, so your data is in two places:

- **Your PDS.** Your account, password, and the records you write (for
  example, repository metadata, Issues, and comments) are stored by your PDS
  provider, such as Bluesky. Your PDS provider's privacy policy applies to
  them. Gitosphere does not store your password.
- **Gitosphere's server.** We store Git repositories, a copy of records so
  that we can show and search them, and the data listed below.

Public records and public repositories can be read by anyone, and may be
copied by other services on the AT Protocol network. We cannot delete those
copies. See [Concepts](concepts.md#where-your-data-lives) for details.

## What we collect

| Data | Why |
| --- | --- |
| Your DID and handle | To identify you and decide what you can access |
| Git repositories you push, and Issues, pull requests, and comments | To provide the Service |
| Email address, if you register one | To send notifications you turned on, and notices about the Service, and to let you invite others |
| Webhook URL, if you register one | To send notifications you turned on |
| Messages you send to contact@gitosphere.dev | To reply to you |
| Audit log: who did what, when, and whether it was allowed | Security, abuse prevention, and troubleshooting |
| Server logs, which may include your DID and IP address | Operating, securing, and troubleshooting the Service |
| Your IP address while a request is being handled, and request counts stored under a hash of your IP address or DID | Rate limiting |
| How many Issues, pull requests, comments, and reviews you create in a day | Enforcing the daily limit |
| Invitations you issue or redeem, and who invited you | Managing access during the invitation-only beta |

We do not use advertising, tracking cookies, or third-party analytics, and we
do not sell your personal information.

The `gsp` tool stores your session on your own computer (in the macOS
Keychain or a file you choose). It is not sent to us except as needed to
authenticate your requests.

## How we use it

- To provide, maintain, and secure the Service.
- To send the notifications you turned on, by email or webhook.
- To send you notices about the Service, such as changes to the Terms or this
  policy, security issues, or action on your account. We send these to the
  email address you registered.
- To prevent abuse and enforce the Terms.
- To comply with the law.

We do not use your email address for marketing.

## Service providers

| Provider | What it does | Data |
| --- | --- | --- |
| Amazon Web Services (Tokyo region) | Server hosting, server logs, sending email (Amazon SES) | All data stored on the Gitosphere server; email addresses and notification content |
| Cloudflare | DNS, the network connection in front of the server, and forwarding email sent to contact@gitosphere.dev | IP addresses and request data; messages sent to contact@gitosphere.dev |
| Your PDS provider (e.g. Bluesky) | Sign-in, and storing your records | Governed by its own policy |

## Other sharing

We may disclose information when required by law, or when needed to protect
the rights and safety of users or the Service.

## Retention

| Data | Kept |
| --- | --- |
| Repositories, Issues, pull requests | Until the repository is deleted. A deactivated repository is deleted after 90 days |
| Audit log of successful sign-in checks | 30 days |
| Other audit log entries | 1 year |
| Notifications | 90 days after you read them; 1 year if unread |
| Records of notification delivery | 30 days |
| Server logs | 90 days |
| Request counts for rate limiting | Deleted once they are more than one day old, the next time a new count is started |
| Email address and webhook URL | Until you remove them |
| Backups | Daily snapshots: 7 days. Copies taken before each update of the Service: until newer copies replace them (we keep the most recent few) |

See [Your data and beta limits](data-and-limits.md) for how to delete
repositories and the text of Issues and comments.

## Security

Email addresses and webhook URLs are stored encrypted. Access to the server is
limited to us. No method is completely secure, and we cannot
guarantee the security of your data. Report security issues to
contact@gitosphere.dev.

## Your choices and rights

- You can remove your email address with `gsp notify email remove` and your
  webhook with `gsp notify webhook remove`, and delete repositories and the
  text of Issues and comments yourself.
- You can ask us for a copy of your personal information, or ask us to
  correct or delete it, at contact@gitosphere.dev. We will reply within a
  reasonable time, subject to the law.

## Children

The Service is not intended for anyone under 16. If we learn that we hold
personal information of someone under 16, we will delete it.

## Changes to this policy

We may update this policy. For material changes, we will try to give notice
by email or on this page before they take effect.

## Contact

contact@gitosphere.dev
