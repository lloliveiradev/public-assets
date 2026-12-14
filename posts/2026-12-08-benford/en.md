---
title: Benford's Law
---

Take a bunch of real-world numbers and look only at the first digit of each one. Which digit do you think appears most often?

I would have guessed a tie: around 11% for each, from 1 to 9. Wrong ❌.

While studying Big Data in grad school, I learned about Benford's Law: in many collections of naturally occurring numbers, 1 leads the number about 30% of the time, 2 about 17.6%, and the frequency keeps dropping down to under 5% for 9.

And what is useful about that? People who make up numbers tend to spread them out too "evenly". That is why the law works as a clue in auditing and fraud detection.

But it is a clue, not proof. It does not apply to every collection (postal codes and document numbers, for example, are assigned), and straying from the curve only tells you where to look more closely.

Have you ever tested it on your own data? 👀

![Benford's Law chart showing the expected first-digit frequency from ~30% for 1 down to <5% for 9, compared with the 11% guess](./benford-en.png)
