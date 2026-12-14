---
title: HTTP Tests - AI Skills
---

When I did code reviews on API routes, one question kept coming back: "is what was implemented actually what I asked for in the task?"

Reading the code helps, but it does not answer everything. I wanted to hit every route, test every parameter, every filter, every sort order, before approving the PR. And fast.

The solution came from an old memory: years ago, in courses I took on other platforms, instructors tested APIs with `.http` files right inside the editor. Simple, versionable, easy to read. I brought that habit into my review workflow.

The next step was obvious: I was building with AI, and each agent needed to learn how I wanted those tests written. Instead of explaining it every time, I created the **tests-http** skill: it discovers the project structure and generates or updates `.http` files covering the routes. Today it supports NestJS and Django REST Framework.

[GitHub](https://github.com/llodev/skills/tree/main/skills/tests-http)

The takeaway: the best tool comes from a pain you feel every week.

What repetitive task in your day do you still do by hand?

![Example .http file testing filters, search, and ordering on a list route](./http-tests-en.png)
