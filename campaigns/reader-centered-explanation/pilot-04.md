# Reading pilot · When a deadline passes

## The payment that may already have happened

Imagine you are building a Rust service that records a payment in a ledger. A customer submits a payment, and your handler asks the ledger service to record it. The handler waits for a reply. Five hundred milliseconds pass, and the wait expires.

At this point, what can we actually tell the customer? We know the handler did not receive a reply in time. We do not yet know whether the ledger recorded the payment.

Follow the request a little further. The ledger might have committed its entry and then lost the reply on the way back. It might still be processing the request. The request might never have arrived. All three situations can look alike to the handler. This is why a timeout leaves the outcome uncertain.

## What cancellation can reach

In Rust, an asynchronous operation is often represented by a future. While the program polls the future, it can make progress. If the program drops the future, the future's own local state is dropped too, along with resources it owns according to their implementations.

Suppose the future already sent the ledger request. Dropping it can stop the local wait, but the request has crossed a boundary. The ledger service may continue independently. Dropping the future cannot generally take back a message that has already been sent or a transaction that has already committed.

There is another boundary worth noticing. A Tokio task spawned with `tokio::spawn` can run independently of the task waiting for its result. Dropping its join handle detaches it, so the spawned task can continue. Calling `abort` requests cancellation of an asynchronous task. A blocking task that has already started generally cannot be stopped by aborting its handle. If you need to know when work has ended, keep track of its lifetime and arrange for it to finish or cooperate with shutdown.

Even inside one process, cancellation can leave progress behind. Consider a write that has sent the first part of a message when another branch of a `select!` wins. If the write future is dropped and recreated from the beginning, the peer may see a repeated prefix. Whether this can happen depends on the operation. Check its cancellation-safety guarantees and keep the progress needed to resume in state that survives the cancellation.

## Sharing the time available

Now give the whole request a budget of 500 milliseconds. Validation and queueing take 80 milliseconds. That leaves at most 420 milliseconds for the downstream call and everything that must happen afterward. If you reserve 30 milliseconds to prepare and send the response, the call has at most 390 milliseconds.

A deadline is the point by which the work should finish. A timeout often describes how long one particular wait may last. If each of three sequential calls starts a fresh 500-millisecond wait, the whole request can take much longer than 500 milliseconds.

A useful approach is to carry the deadline through the layers and calculate the time remaining before each wait. A retry spends from that same budget. If there is too little time left to make another useful attempt, stop waiting and report the outcome as accurately as you can. The deadline limits the caller's patience. It does not by itself establish what happened at the ledger.

## Trying again without recording twice

Suppose the customer submits the same payment again after the reply is lost. If each submission creates a fresh ledger entry, the customer could be charged twice. We need a way for the service to recognize that both messages refer to one intended operation.

One approach is an idempotency key. The client chooses a key for the logical payment and sends the same key with each retry. The service scopes the key to the appropriate account and operation. Within its own database, it can record the key, a representation of the request and the result in the same transaction as the ledger entry.

If that transaction committed, a retry with matching input can return the stored result while the record is retained. If it rolled back, the service may attempt the operation again under its normal rules. Concurrent requests using the same key also need a defined behavior, such as waiting for the first attempt or reporting that it is still in progress.

If the client reuses the key with a different payment amount, the service should reject the mismatch. The key identifies one logical operation within its scope. Once the record expires, a late retry may no longer be recognizable. The retention window therefore matters to the contract with the client.

The picture changes if an external payment provider actually moves the money. A local database transaction cannot also commit the provider's action. The service needs to use the provider's supported idempotency mechanism where available, durably record the attempt and reconcile uncertain outcomes with the provider. A local record alone cannot prove what the provider did.

## Giving a busy service room to recover

A slow response may mean the ledger is overloaded. If every waiting client immediately tries again, the extra requests can make the slowdown worse.

A bounded backoff policy increases the delay between attempts, up to a limit. Jitter varies the delay across clients so they are less likely to retry together. Set an attempt limit or total time budget, and retry only when repeating the operation is safe. Under sustained overload, the service may also need to limit admission or shed work it cannot handle.

## The connection to keep

The handler's deadline tells us how long it can wait. Cancellation can release local work, subject to the way that work was started. The ledger's durable record can establish whether its own transaction committed. When the reply is missing, a scoped key and a retained result can let a safe retry recover that answer. When another system owns the side effect, reconciliation is part of finding out what happened.

## Reflection

There is something exhausting about reaching the end of a careful effort and receiving silence in return. The urge to start over makes sense. Here, we can leave a little room for uncertainty. The record, when it exists, gives us a way back to the same attempt. We can look for the answer without creating another payment simply to escape the waiting.

## Source and scope

This original reading pilot adapts the topics in [Deadlines, cancellation and uncertain outcomes](https://github.com/sguzman/cs-education/blob/main/learning/T76-rust-backend/03-cancellation.md). The [Tokio cancellation lab](https://github.com/sguzman/cs-education/tree/main/learning/T76-rust-backend/examples/tokio-cancellation) covers local task ownership. [Tokio's join handle documentation](https://docs.rs/tokio/latest/tokio/task/struct.JoinHandle.html), [the select tutorial](https://tokio.rs/tokio/tutorial/select) and [HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2) provide further reference.

The explanation and reflection are separate. This draft makes no claim about improved retention. No quiz or response is required.
