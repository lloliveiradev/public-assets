---
title: Idempotency
---

Idempotency looks solved when you test one request after another. The problem is when two arrive together.

In my Iris Gate project, the first version queried the key before processing and saved the response afterward. An audit of the project revealed the gap: two simultaneous requests both passed the lookup, and from there two payments could be created.

The classic "check-then-act".

The fix flipped the order: the key is reserved before any processing, with an insert only one of the competitors can win (`ON CONFLICT DO NOTHING`). The loser gets a 409 saying the request is in progress, or the ready response if it has finished.

The takeaway for me: under concurrency, the database decides, not the `if`.

Where have you run into a hidden "check-then-act"?

![Flowchart comparing two concurrent requests with the same key using INSERT ON CONFLICT DO NOTHING](./idempotency-en.png)
