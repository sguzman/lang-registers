# Reading pilot · When the reply never arrives

## Explanation

Suppose you reserve seat A7. The service accepts your request, but the reply never reaches you. You know how long you waited. You still do not know whether the reservation was made.

That gap matters because the service and your browser see different events. The service may have committed the reservation before the connection failed. It may still be working, or the request may never have reached it. A timeout tells you that your wait ended. By itself, it cannot tell you which of those events occurred.

## Following the same request

Suppose the service accepts an idempotency key, K, for the reservation. It scopes K to your account and the reservation operation. In the successful case, the service saves the reservation and its result together in one database transaction. Either both changes commit or neither does.

Now the reply disappears. You send the same request for A7 with K again. If the first transaction committed and its record is still retained, the service can find the saved result and return it. The retry does not create a second reservation.

If the first transaction rolled back, there is no committed result from it. The service may attempt the operation again under its normal rules. A concurrent attempt may still be in progress, so the service also needs a defined way to wait or report that state.

If you send K for A8 instead, the request no longer matches the one recorded under K. The service rejects the mismatch. A key identifies one logical request within its scope. Once the record expires, the service may no longer recognize a late retry.

## The idea to carry forward

A timeout describes the wait. The durable record tells the service what it can establish about the request. Keeping the same key lets the service connect a retry to the original operation while the record is available.

## Reflection

There is a particular weariness in having done everything asked of you and still being left with silence. It can be tempting to begin again simply to put an end to the uncertainty. A record offers a quieter possibility. You can return to the same question and, within the limits of that record, recover an answer without multiplying the work.

## Notes

The explanation and reflection are separate. The repeated distinction between a wait and a committed result is a proposed aid to understanding and recall. Its effect remains unknown. No quiz or response is required.

This original lesson draws on [deadlines and cancellation](https://github.com/sguzman/cs-education/blob/main/learning/T76-rust-backend/03-cancellation.md) and [HTTP retry semantics](https://github.com/sguzman/cs-education/blob/main/learning/T76-rust-backend/15-http-contracts.md).
