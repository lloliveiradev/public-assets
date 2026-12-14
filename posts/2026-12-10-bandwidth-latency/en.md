---
title: Bandwidth and Latency
---

Two cities 200 km apart, 100 km/h speed limit. A car takes 2 hours.

If the road gets an extra lane, how long does it take? The same 2 hours.

That analogy came up in my cloud infrastructure class and it is the best way I have seen to separate two things people mix up: bandwidth (how many cars pass together) and latency (how long the crossing takes).

Upgrading the network plan helps when cars are stuck in a queue. When the problem is the many round-trips of a request, the way out is to travel less: fewer calls, data closer by, cached responses.

When was the time you paid for more lanes and the problem was the distance? 🚗

![Comparison illustrating a 1-lane and 3-lane road between two cities 200 km apart: more bandwidth allows 3 cars together, but latency stays 2h](./bandwidth-latency-en.png)
