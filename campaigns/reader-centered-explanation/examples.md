# Comparison and revision

These original passages explain the same example. A program caches a costly result. When the underlying data changes, the saved result can become stale. Expiration or invalidation can reduce staleness, with guarantees depending on the design.

## A · Direct and conversational

Imagine you have a program that takes a few seconds to calculate a result. When you ask for it again, you would rather not wait through the same calculation. A cache keeps a copy so the program can reuse it.

There is one catch worth keeping in view. If the original data changes, the copy may still contain the old answer. That is called a stale result. The program can discard the copy when it learns of a change, or let the copy expire after a set time. How fresh the answer must be determines whether that is enough.

## B · Reflective and literary

There is a small satisfaction in having an answer ready when it is wanted a second time. A program can enjoy the practical equivalent. Once it has spent time calculating a result, it may keep a copy in a cache and use that copy when the same result is needed again.

But the circumstances from which the answer was drawn may have changed in the interval. The copy remains as it was, and can now mislead us. We call it stale. Expiring or invalidating the entry gives the program a way to stop relying on that older answer, provided the rules for doing so meet the needs of the operation.

## C · Explicit, step by step

A cache is a place to keep a result for reuse. First, the program calculates the result and saves a copy. When the same result is requested again, the program can read the copy. It avoids repeating the calculation.

Now suppose the source data changes. The copy does not change automatically. It may be stale, which means it no longer reflects the source. The program can invalidate the copy when it learns of the change, or set an expiration time. Neither choice alone guarantees that every read sees the latest value. The required freshness determines the design.

## D · Conversational and reflective

Suppose you ask a program to calculate a result, and it takes a little while. Then you need the same answer again. There’s a certain relief in discovering that the work has already been done. A cache lets the program keep a copy and use it when the result is requested again.

But think of the awkward moment when you reach for that saved answer and realize the facts behind it have changed. The copy hasn’t changed with them. We call that a stale result. It can look perfectly ordinary while quietly giving you yesterday’s answer.

The program can discard the copy when it learns of a change, or let it expire after a set time. Those choices reduce how long an old answer may be used, but neither alone promises that every read is current. How fresh the answer needs to be depends on what you are using it for. That is the part worth deciding before you trust the shortcut.

## What to notice

A uses direct address and points out the catch. B gives the thought more room and uses a reflective turn. C makes the sequence and causal links explicit.

The reader favored conversation and B’s emotional salience. C on its own felt less satisfying, though its explicit reasoning may work when the surrounding prose includes the reader and offers emotional resonance. D tries that combination. Its emotional movement comes from the relief of reuse and the unease of a stale answer.

D remains a draft. The reader can prefer a mixture or describe a sentence that loses them. No response to a technical question is required.
