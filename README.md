# n8n template: an agent job that ends with a verifiable receipt

Import `zambo-agent-job-with-receipt.json` into n8n and every run does real work through Zambo and ends with a public receipt link: the audit trail entry for that job, checkable by anyone you send it to.

## Try the check first, no key, 30 seconds

Before you import anything, open a real receipt from a live Zambo call and check it yourself: https://zambo.dev/run/f1dd10f7-7c53-4532-9cf2-ec0147e3f516

That receipt covers a Bitcoin price call from 2026-11-16 ($64,479.00 USD, fetched at 15:47:44 GMT). Anyone can recompute its hash commitment at the receipt URL or at https://zambo.dev/verify, with no account and no key. That is the artifact every run of this template produces.

## The workflow

1. **Run an agent job** (manual trigger; swap in a schedule, webhook, or form trigger for production)
2. **Job input**: one plain-language `need`. Edit the example and the workflow runs your job instead.
3. **Zambo: run the job, receipt issued**: one HTTP call to the Zambo MCP endpoint (`https://zambo.dev/mcp`, 154 tools, 40 default-visible: research, prices, audits, lead tools, and more). The response carries the result and its receipt URL.
4. **Extract the receipt link**: pulls `receipt_url` out of the response so the next node in your workflow (an email, a Slack message, a client report, a database row) can carry the proof with the result.

## First run: the claim-first variant

No key yet? Import `zambo-agent-job-with-receipt-claim-first.json` instead. It runs the same job, with two extra nodes in front that claim the free trial inside the workflow:

1. **Your email (first run only)**: a Set node holding one `email` field. Put your email there.
2. **Zambo: claim the free trial (first run only)**: an HTTP node that sends the trial call to the MCP endpoint:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"request_trial","arguments":{"email":"you@example.com"}}}
```

Run it once, then open the confirmation link it sends you, and put the key from that trial in the job node's Authorization header, replacing `YOUR_ZAMBO_KEY`. Your 72 hours start on the first real work call. After that first run, disable or delete the two "first run only" nodes; the rest of the workflow is identical.

Prefer to add the claim to the original file yourself? Put the same two nodes before **Job input (edit the need)**: a Set node with your email, then an HTTP Request node POSTing the JSON above to `https://zambo.dev/mcp`. That is the whole pattern. The canonical copy-paste block lives in the zambo-skills repo: https://github.com/zambodotdev/zambo-skills/blob/main/skills/zambo-router/CLAIM-STEP.md

## Worked example

The template ships with this `need`: "What is the current price of Bitcoin in USD?" Run it unchanged and the Extract node returns output in this shape:

```json
{
  "receipt_url": "https://zambo.dev/run/f1dd10f7-7c53-4532-9cf2-ec0147e3f516",
  "result_text": "Bitcoin snapshot: $64,479.00 USD (2026-11-16, fetched 15:47:44 GMT), with the full call record and its hash commitment at the receipt URL."
}
```

The receipt URL above is real: it is the published record of an actual Bitcoin price call through the Zambo MCP, and it still verifies today. Your run mints a fresh receipt URL for your own job; wire `receipt_url` into the next node so the result and its proof travel together.

## Setup, one minute

Step 1 is the trial, not a key hunt. To start the free trial, call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call.

Step 2: put the key from that trial in the Zambo node's Authorization header, replacing `YOUR_ZAMBO_KEY`. That is the only configuration.

After the trial, a $0.99 Day Pass covers a day and the $29 Pass covers 30 days. The Pilot is $149 entry, credited toward the $999 full pilot, at https://zambo.dev/pricing.

## Why the receipt matters

An n8n run history is a log your client has to take your word for. A Zambo receipt is a public record of the call, its saved result, and a SHA-256 commitment over it, recomputable by anyone at the receipt URL or at zambo.dev/verify, no account needed. Send the client the result and the receipt together: the work, and the proof the record was not edited afterward. A receipt proves the saved record has not changed since it was saved; it does not prove the work was correct, and the receipt says so itself.

For finished engagements, Zambo handovers bind a whole job's steps and receipts into one record a client can open, check, and sign off on.

Zambo and the AER-1 receipt format are by Brennan Zambo (AER-1 is an IETF Internet-Draft, draft-zambo-aer1). The format is open: anyone can recompute a receipt without trusting Zambo, and 50+ independent implementers have built AER-1 verifiers and emitters of their own.
