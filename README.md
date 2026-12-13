# mailapi

A transactional email package for Okkama. Its first provider is [Postmark](https://postmarkapp.com/developer), in `src/postmark.ok`. It covers:

- text and HTML messages;
- templates;
- attachments;
- Postmark's message id;
- a search of what was sent;
- bounce and delivery webhooks.

It is pure Okkama over std's HTTP client (0.7.5 or later).

```typescript
let postmark = Postmark(token: Environment().text("POSTMARK_SERVER_TOKEN"));
let sent = await postmark.send(
    Email(from: "shop@example.com", to: "ada@example.com", subject: "Your receipt", text: "Thanks!")
);
sent.message_id();
```

## Installation

```toml
[dependencies]
mailapi = { path = "../okkama-email-api", version = "0.1.0" }
```

Check this repository out beside your project; `blade sync` installs it into `pkg/mailapi`. Import from `pkg/mailapi/src/postmark`.

## The client

`Postmark(token:, base:, client:, timeout:)` speaks for one Postmark server.

- `token` is the server API token. With Postmark's test token `POSTMARK_API_TEST`, Postmark accepts and checks requests but delivers nothing.
- `timeout` (30 s) bounds every call.
- The token goes only in the `X-Postmark-Server-Token` header and never into a failure.

**Sending.** `send(email)` sends a message and returns a `SentEmail`, with `message_id()`, `to()` and `submitted_at()`. The message is one of:

- `Email(from:, to:, subject:, text:, html:, …)`: at least one of `text` and `html`.
- `TemplateEmail(from:, to:, template_alias:, model:, …)` or `TemplateEmail(from:, to:, template_id:, model:, …)`: a template stored in Postmark, filled with `model` as JSON.

Both kinds take these optional fields:

- `cc`, `bcc`, `reply_to`, `tag`;
- `stream` (the message stream, `outbound` by default);
- `headers` (`MailHeader`s);
- `metadata` (`MetadataField(name:, value:)`s, which Postmark keeps with the message and returns in webhooks and searches);
- `attachments`: `Attachment(name:, bytes:, content_type:, content_id:)`, where a `content_id` makes an inline image.

`Email` also takes `track_opens`.

**Searching.** `sent(recipient:, tag:, metadata:, count:)` finds recent outbound messages as `SentMessage`s, each with `message_id()`, `status()`, `subject()`, `recipients()` and `received_at()`.

## Unknown outcomes: never resend blindly

`send` is never repeated by this package. Some failures leave the outcome unknown:

- no answer within the timeout;
- a lost connection;
- an HTTP 5xx.

Each of these throws `PostmarkFailure.unknown(reason)`: the message may or may not have gone out. Sending it again can mail the customer twice.

Instead:

1. Give every message a metadata field of your own, such as `MetadataField(name: "send_id", value: …)`, made once and kept with what the message is about.
2. After an unknown outcome, search with `sent(metadata: [that field])`.
3. If the message is there, it went out. If not, decide whether to send it again. Postmark may need a moment to index a message, so wait a little and search again before sending a second time.

The quickstart does steps 1 and 2.

## Failures

`PostmarkFailure`:

- `unknown(reason)`: see above.
- `rate_limited`: HTTP 429. Nothing was sent; send later.
- `unauthorized`: HTTP 401, a missing or wrong server token.
- `rejected(code, message)`: HTTP 422. Postmark refused the message and nothing was sent. Common codes:
  - 300: an invalid request;
  - 400: a sender that is not confirmed;
  - 406: an inactive recipient (after a hard bounce or spam complaint);
  - 1101: an unknown template.
- `api(status, code, message)`: any other failed status.
- `malformed(reason)`.

## Webhooks

Postmark does not sign its webhooks. Protect the endpoint this way:

- Put Basic credentials in the webhook URL you give Postmark (`https://user:password@your.host/postmark`).
- Check them with `PostmarkWebhook(user:, password:)`. The password must be at least 16 characters, and the check runs in constant time.
- Where you can, also allow only Postmark's IP ranges.

`PostmarkWebhook.event(authorization, body)` returns the record as a `MailEvent`. A delivery without the credentials is `WebhookFailure.unauthorized`, and one that is not a record is `malformed`. A `MailEvent` has:

- `kind()`: `delivery`, `bounce`, `spam_complaint`, `open`, `click`, `subscription_change` or `other`;
- `message_id()` (the `SentEmail`'s), `recipient()`, `at()`;
- for a bounce, `bounce_type()` (`HardBounce`, `SoftBounce`, …), `inactive()` (true when Postmark stopped sending to the address), `description()` and `details()`;
- `tag()` and `metadata(name)`.

Postmark delivers a record again when your endpoint does not answer 200. `key()` names a record, and `ProcessedMailEvents` remembers the last 10000 keys in memory:

- `first(event)` is true only once per key;
- `forget(event)` lets the next delivery of the record through.

A service with several instances should keep keys in its database instead.

`PostmarkWebhookHandling(webhook:, events:, processed:)` is a ready endpoint for std's HTTP server. For each delivery it answers:

- 401 without the credentials;
- 400 for a body that is not a record;
- 200 at once for a record already processed;
- otherwise 200 after passing the record to your `MailEventHandling` once. If your handler throws, the endpoint forgets the record and answers 500, so Postmark delivers it again.

## Quickstart

`examples/quickstart.ok` sends one welcome message with a `send_id`. When the outcome is unknown, it looks the message up instead of sending again:

```sh
POSTMARK_SERVER_TOKEN=POSTMARK_API_TEST POSTMARK_FROM=you@your.domain blade run -- someone@example.com
```

`POSTMARK_API_BASE` points it at another endpoint; the tests use that to reach the fake.

## Tests

```sh
scripts/okkama-tests.sh
```

The script builds a clean Blade project with a copy of this repository and serves the fake Postmark API of `tests/fake.ok` with `tools/fake_server.ok` on 127.0.0.1. It runs the quickstart against the fake and compares its output, then runs these suites:

- messages with attachments, and template messages by alias and by id;
- refusals (inactive recipient, sender not confirmed, unknown template), a wrong token and rate limits;
- a timeout and a 5xx that are never resent, each looked up by its `send_id`: one found, one not;
- a webhook endpoint with duplicate deliveries, wrong credentials, a body that is not a record, and work that fails and is redelivered.

The tests use no real token and contact nothing beyond 127.0.0.1.

A live smoke test is opt in: run the quickstart with the token `POSTMARK_API_TEST`, which delivers nothing. A real delivery test needs a server of your own, a confirmed sender and a recipient address you own.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or <https://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <https://opensource.org/licenses/MIT>)

at your option.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in this package by you,
as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.
