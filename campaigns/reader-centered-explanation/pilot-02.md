# Reading pilot · Recovering a reservation

## Explanation

Suppose you request seat A7 with key K. The service commits the reservation and saves the result under K in the same transaction. The reply is lost on its way back to you.

When you retry, send the same request and key. The service looks up K within your account and operation. If the saved request matches and the record is still retained, it returns the saved result. No second reservation is created. If you reuse K for A8, the service rejects the mismatch.

The key lets the service recognize the same request. The saved result lets you recover its outcome.

## Reflection

There is something wearing about being left in doubt after doing everything asked of you. Here the uncertainty need not follow you indefinitely. Within the terms of the service’s record, you can return to the same request and learn what happened.

## Notes

This is an original passage. The concrete trace and recap are proposed aids to comprehension and retention. Their effect has not been established. The reflection is separate so the technical sequence can be read on its own. No response, quiz or score is required.

The scenario draws on [Rust backend architecture, chapter 15](https://github.com/sguzman/cs-education/blob/main/learning/T76-rust-backend/15-http-contracts.md).
