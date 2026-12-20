---
title: "What Should a Small Software Company Automate First?"
description: "Use API key management to weigh how often an ops task comes up, how much time it takes, and what delays cost the business."
date: 2026-12-20
draft: false
tags: [DevOps, Automation]
---

**English** | [简体中文](/zh-cn/2026-12-20-operations-automation-priorities/)

By a small software company, I mean one with fewer than 50 people, at least 70 percent of whom work in product and engineering.

A company that size may have just one or two people in ops, DevOps, or SRE. I'll call them all ops here.

They can easily become a bottleneck for delivery. They get called in for almost everything outside feature development, from deployments and security to costs and API key management.

Some companies even ask ops to negotiate a lower price with a third-party vendor. Every company divides up the work differently, but I'd put that conversation in the hands of the product manager, who is responsible for the product as a whole. If nobody pays attention to costs until a feature has already been designed, the company ends up paying for that oversight. Cost belongs in the design discussion, while the team can still make choices that affect it.

When ops becomes a bottleneck, a company might respond in a few ways:

1. Hire more ops staff.
2. Give ops a larger AI token budget.
3. Have developers take on ops work, an approach I've written about before.
4. Have ops automate the work, build a platform, or buy one.

I left the most important step out of that list on purpose. **Find out what is actually holding up the work.**

I see teams skip that step all the time. Some managers reach for “build a platform” or “buy a platform” before anyone has looked at where the delays occur. I'm skeptical whenever a platform is the first answer.

Take API key management for AI services. Suppose a small company uses more than 30 of these services. Developers need API keys for local development, and the company's deployed applications need keys in multiple environments.

Here's what onboarding a new AI service might look like:

1. Ops or an administrator creates a group email address and uses it to sign up.
2. Finance signs in and sets up a payment method. Providers support different payment options, and finance handles this step because the payment details are restricted.
3. Ops selects a subscription based on what the business needs, sets a budget, and checks that alerts come through.
4. Ops creates an API key, shares it securely with developers, and configures it in the intended environment.

The ongoing work includes revoking expired keys, handling requests from new hires, topping up balances, tracking costs, and responding to security issues involving providers such as Fly.io or Vercel.

There's also a shortcut. Give every developer and every environment the same API key.

So how do we keep this work from holding up delivery?

Google's *Site Reliability Engineering* and *Continuous Delivery* both make the case for automation. You still have to decide which tasks to automate first and how much you can afford to spend on them. That depends on what actually happens at your company.

Suppose it takes someone in ops about 30 minutes to issue an API key by hand, and they already have other work underway. The developer gets impatient and tells their boss, “I'm blocked on ops.”

It's easy to see why people would call ops the bottleneck. Set aside how that complaint was escalated for a moment. Suppose the company typically issues keys no more than once in a given month and at most ten times a year. Would you still call it a bottleneck? If AI makes the automation cheaper to build, does that move it ahead of the other things ops is still doing by hand?

You might say AI lets you work on several things at once. Even then, time spent on low-return work is time that could go toward something more valuable. What makes a task that comes up at most ten times a year worth doing first? Small software companies already have limited engineering capacity.

Or you might suggest having an AI agent issue keys through the web interface. I'd question the security judgment behind giving an agent that responsibility.

Some tasks in that workflow do deserve early automation. Take cost reporting. If you're pulling together bills from 30 services, I'd automate that work even if each bill comes in a different format. Where it lands on the list depends on how much the reporting delay affects business decisions. I'll cover how to get those numbers sooner in a separate post.

## How I prioritize ops automation

Here's what I've learned about deciding what to automate. If you find it useful, please share it.

1. **Check whether the task is necessary.** If changing the process can eliminate the step, start there.
2. **Measure how long it takes and how often it happens.** Record hands-on time for ops and wait time for developers separately. Add up each over a month or a year.
3. **Find out what a delay affects.** Does waiting for a key hold up a release? Does getting cost data a few days late delay a business decision? Include the benefit of avoiding those delays.
4. **Estimate the cost to build and maintain the automation.** For API keys, include the work required to meet access and security requirements. Then rank the task alongside the other work on your list.

At half an hour per request and up to ten requests a year, issuing API keys takes about five hours of ops time a year at most. If the wait rarely holds up delivery, I'd move it down the list. If manually consolidating bills from dozens of providers regularly delays business decisions, I'd automate cost reporting first.
