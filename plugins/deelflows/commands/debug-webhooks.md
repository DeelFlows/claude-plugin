---
description: Diagnose DeelFlows webhook failures (signature errors, timeouts, TLS/DNS, redirects, disabled subscriptions, duplicates, Journey webhook steps), fix the receiver, test, and replay what was missed.
argument-hint: "[webhook id, receiver URL, or symptom]"
---

Use the **deelflows-webhook-debugger** skill. Scope (optional): $ARGUMENTS

1. If the symptom is about a Journey "Call webhook" step (`journey.webhook`), use the Journey section of the playbook. Those deliveries are not in `webhook_deliveries`, and they are signed with the Workspace Journey webhook secret.
2. Run `webhook_list` and check the URL, events, `enabled` and `consecutive_failures`.
3. Run `webhook_deliveries { "webhook_id", "limit": 20 }` and group by `failure_reason` and `http_status`. `Failed` means retrying; `DeadLettered` means it gave up.
4. Diagnose with `references/failure-playbook.md`. If the signature fails, find the receiver in this repo and check:
   - it reads the raw body;
   - it computes `v1=` HMAC-SHA256 over `<X-DeelFlows-Timestamp>.<raw body>`;
   - it uses a 300 s window and a constant-time comparison.
     Reproduce the HMAC with openssl.
5. Fix the receiver and run its tests, or change the subscription with `webhook_update`. Use `webhook_rotate_secret` if the secret is lost or leaked.
6. Run `webhook_test` until `delivered: true`.
7. After a yes, and with the count shown, call `webhook_replay` for each `DeadLettered` delivery since the incident, oldest first. Re-enable the subscription if it was disabled.
8. Report the root cause, the fix, the test result, the number replayed, and one prevention step.

Never print a full secret except when the Operator asks for the one-time reveal.

Before any tool call that sends, submits, publishes, imports, deletes, changes webhooks, or changes a live AI Agent, show what will happen and wait for the user's explicit yes.
