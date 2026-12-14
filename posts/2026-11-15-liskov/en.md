---
title: Liskov Substitution Principle
---

In my International Relations degree I spent years studying treaties: whoever signs an agreement takes on obligations, and anyone stepping into someone else's place has to honor what was agreed.

That is exactly what came to mind while studying the Liskov substitution principle: if a class takes the place of another, it has to fulfill the same contract, with no surprises.

The classic example is a square inheriting from a rectangle. It seems obvious in the real world, but in code you ask for one width and get another back, because the square "fixes" itself. The contract was broken.

The takeaway: the real-world model is not always the best software model.

Have you ever seen an "obvious" inheritance go wrong?

![UML diagram showing AreaCalculator using the Shape interface, implemented by Rectangle and Square](./liskov-en.png)
