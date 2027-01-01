# Route an inbound reply

[vamp_mail_ingress v0.0.1](https://vampiric.dev/ecosystem/mail_ingress/) · Blood 0.0.24 · MIT

## Install with Vamp

Run these commands in a generated Web app with [Vamp CLI 0.0.22](https://github.com/VampiricHQ/cli/releases/tag/v0.0.22). Review the dependency and starter changes before applying them.

```sh
vamp docs mail_ingress
vamp add mail_ingress --dry-run --json
vamp add mail_ingress
vamp check
vamp test
```

The starter is editable. Repeating the install preserves your changes. For manual installation, see the package command and grants in `vamp docs mail_ingress`. To check this repository on its own, run `blood check --frozen` and `blood test --frozen --engine native`.

## Use the package

The examples below include local development instructions. If you installed the tagged package, skip any steps for copying it into a workspace. Web integration tests run from the [Web checkout](https://github.com/VampiricHQ/web/tree/9f316e70356cde6f218caefdd712e5d6dfdcb222).

This Blood 0.0.24 package accepts a small subset of MIME. It works with a verified provider delivery, an application-owned list of conversation grants and the [Web mailbox](https://github.com/VampiricHQ/web/blob/9f316e70356cde6f218caefdd712e5d6dfdcb222/framework/web/MAILBOX.md). It has no HTTP handler, credential store or outbound mail transport.

## Trust and delivery

The [consumer](https://github.com/VampiricHQ/web/blob/9f316e70356cde6f218caefdd712e5d6dfdcb222/framework/test/fixtures/mail_ingress/consumer_tests.blood.in) uses fictional signed events with the [webhook inbox](https://github.com/VampiricHQ/vamp_webhooks/blob/v0.0.1/README.md). Its normalized event includes the original message inline. A production adapter would have to verify the actual provider delivery and sender identity and obtain the corresponding original bytes. An address in a message header cannot establish identity.

1. Confirm the signature over the original body before decoding it. Deduplicate by account and delivery ID. Enqueue only the stored receipt ID.
2. Read that receipt in the configured provider account. Load current grants for the sender and registered mailbox. Pass the envelope and grants to `vamp_mail_ingress.route`. Require a single parent match. On failure, keep the receipt in quarantine and create no mailbox files or reply jobs.
3. Stage the selected text, references and attachments under the mailbox's private owner. Recheck the participant, owner, recipient, conversation and parent in the write transaction. Keep a unique message ID per account. Revoke access by removing the participant.

## Accepted messages

Use a single bare sender and recipient, a distinct Message-ID and In-Reply-To, and at most 16 References ending at that parent. Headers must be unique, unfolded and CRLF-separated. The parser accepts up to 512 KiB of input, 8 KiB of headers per part, 32 fields and 998 bytes per header line. Automatic responses, delivery reports and ambiguous recipient lists go to quarantine.

Use one plain text body of at most 64 KiB. The parser discards HTML. Multipart mixed and alternative messages can nest two levels, with up to eight parts counting the root. Attachments must be base64 text/plain files with simple `.txt` names and at most 64 KiB of decoded UTF-8 each. Unsupported encodings and files go to quarantine. Configure separate retention for the original webhook payload, held receipts and private files.

Run `blood check --frozen`, `blood lint --frozen`, `blood test --frozen` and `blood test --frozen --engine native` here. From `framework/`, run `blood test --frozen --engine native test/mail_ingress_tests.blood` with the workspace dependencies cached.
