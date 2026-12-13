# n8n template: an agent job that ends with a verifiable receipt

Import `zambo-agent-job-with-receipt.json` into n8n and every run does real work through Zambo and ends with a public receipt link: the audit trail entry for that job, checkable by anyone you send it to.

## The workflow

1. **Run an agent job** (manual trigger; swap in a schedule, webhook, or form trigger for production)
2. **Job input**: one plain-language `need`. Edit the example and the workflow runs your job instead.
3. **Zambo: run the job, receipt issued**: one HTTP call to the Zambo MCP endpoint (`https://zambo.dev/mcp`, 154 tools: research, prices, audits, lead tools, and more). The response carries the result and its receipt URL.
4. **Extract the receipt link**: pulls `receipt_url` out of the response so the next node in your workflow (an email, a Slack message, a client report, a database row) can carry the proof with the result.

## Setup, one minute

Replace `YOUR_ZAMBO_KEY` in the Zambo node's Authorization header with your Zambo key. That is the only configuration.

No key yet? To start the free trial, call `request_trial` inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, and your 72 hours start on your first real work call. After that, a $0.99 Day Pass covers a day and $29 covers a month.

## Why the receipt matters

An n8n run history is a log your client has to take your word for. A Zambo receipt is a public record of the call, its saved result, and a SHA-256 commitment over it, recomputable by anyone at the receipt URL or at zambo.dev/verify, no account needed. Send the client the result and the receipt together: the work, and the proof the record was not edited afterward. A receipt proves the saved record has not changed since it was saved; it does not prove the work was correct, and the receipt says so itself.

For finished engagements, Zambo handovers bind a whole job's steps and receipts into one record a client can open, check, and sign off on.

Zambo and the AER-1 receipt format are by Brennan Zambo (AER-1 is an IETF Internet-Draft, draft-zambo-aer1). The format is open: anyone can recompute a receipt without trusting Zambo.
