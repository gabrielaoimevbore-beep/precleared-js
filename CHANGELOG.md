# Changelog

All notable changes to this package are recorded here. The format follows Keep a Changelog, and the package follows semantic versioning.

## 0.3.2 (18 December 2026)

- Allowance wording brought up to date in the README, the `precleared` command's help and its key message, and the code comments: without a key, 3 checks a day over the REST API (100 a day over MCP); a free key gets 100 checks a day for 14 days from its first check, then 100 a month over the REST API (100 a day over MCP). `precleared key` now states these terms instead of a per-day figure from the API's reply.
- `sender_country` descriptions list all fourteen sender countries the API accepts: GB, US, CA, DE, FR, AU, IE, NL, ES, IT, LV, AE, EG and QA.
- No other changes.

## 0.3.1 (7 November 2026)

- Fourteen countries: Egypt (Personal Data Protection Law, Law 151 of 2020) and Qatar (Personal Data Privacy Protection Law, Law 13 of 2016) join the twelve in the tool descriptions and README. The rules live on the server, so older versions get the new answers too. No code changes.

## 0.3.0 (3 November 2026)

- Twelve countries: Spain, Italy, Latvia and the United Arab Emirates join the eight in the tool descriptions and README. The rules themselves live on the server, so older versions get the new answers too.
- `sender_country` now accepts `CA` (Canadian senders must also meet CASL), alongside `GB`, `US` and `AE`.
- New `check()` fields: `company_name` and `recipient_name` (both also offered to the model by the framework tools), and `email`, the draft `{ subject, body, from_name, from_email }`. With a draft, the result carries `email_check`: whether the footer has an opt-out, names the sender and, where the rule needs one, carries a postal address. The draft is not stored; only its hash goes on the receipt.
- `CheckResult` gains typed `email_check` and `charged` fields. No breaking changes.

## 0.2.0 (28 October 2026)

- New: the `precleared` command, for the shell, scripts and pre-send hooks. `precleared check` checks addresses given as arguments or on standard input and exits 0 when every address may be emailed, 2 when at least one must be held (`consent_needed`, `blocked` or `unknown`) and 1 when something could not be checked. That is the contract of cold-cli's `pre_send_checks`. It keeps definite answers for 30 days in a local cache that stores hashes rather than addresses, can write a JSON-lines log, starts at most one check a second, waits and retries after `rate_limited`, and stops with a clear message after a bad key, a 402 or the end of the day's free checks.
- New: `precleared key --email` gets a free key and saves it in `~/.precleared/key`, readable only by you. `check` reads the key from `--key-file`, `PRECLEARED_API_KEY` or that file, and never prints or logs it.
- zod is bundled into the command (English messages only), so it runs with Node alone. The library entries are unchanged and still use your zod.

## 0.1.2 (27 October 2026)

- README only: the allowances section now describes a new key's 14 days at 100 checks a day, the £15 monthly plan that keeps 100 a day, and the £9 starter pack alongside the £39 pack. No code changes.

## 0.1.1 (20 October 2026)

- Fixed: `PreclearedAiSdkTools` and `PreclearedMastraTools` are now type aliases instead of interfaces, so `tools: await preclearedTools(client)` type-checks against `ToolSet` in `ai` 7 (and against index-signature tool records in Mastra) without a cast or a spread. No runtime change.

## 0.1.0 (17 October 2026)

First release.

- `Precleared` client with `check()`, `getReceipt()` (alias `verifyReceipt()`) and `health()`. Zod validation before any request, `address_source` always sent, bearer auth, 20 second timeout, one retry on network errors and 5xx responses.
- Typed errors: `PreclearedError`, `ValidationError`, `AuthError`, `PaymentRequiredError` (`buyUrl`), `RateLimitError` (`kind`, `retryAfter`, `getKeyUrl`), `ReceiptNotFoundError`, `ServerError`, `NetworkError`.
- Result helpers: `isOk`, `mustNotSend`, `needsMoreFacts`, `decidingRule`, `receiptUrl`, `summary`, `summaryText`.
- Framework tools: `precleared/ai-sdk` (Vercel AI SDK), `precleared/mastra` and `precleared/langchain`, each loading its framework only when called.
- `precleared/schemas`: zod schemas and `jsonSchema()` for other agent frameworks; `createToolHandlers()` to run the calls.
- ESM and CommonJS builds with type definitions. Node 18 or later.
