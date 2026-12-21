---
title: "Shipping Good AI Code - Part 1 - The Initial Plan"
date: "2026-12-16"
description: "How to feed your AI agent the right artifacts, constraints, and review process to get back a high quality plan to lay as your app's foundation."
slug: "shipping-good-ai-code-part-1-the-initial-plan"
---

A take I see a lot:

> "I don't trust AI to make a plan, I hand it one I created because that's what sets me apart from vibe coders."

Wrong. A senior engineer wouldn't trust an AI to make a plan _from scratch_, but their job isn't to hand them one either. AI is not competing for your job, contrary to popular belief, because for now, you and your agent have very different strengths. The overlap is the part that gives many people anxiety, but in reality there are enough mutually exclusive job duties to keep you ahead of the AI (and human) competition.

To put it simply, as an engineer, it is your responsibility to set the requirements, give your agents _good_ constraints, provide any relevant artifacts, and decide between every tradeoff that comes up in the process. It is the job of your AI to draft a plan based on what you provide it, and analyze potential edge cases.

## Example Artifacts

Here are the files and other resources you may decide to give the agent access to. You don't have to include every single bullet point, but the more you have to start with, the better your outcome will generally be:

## 1. Define done

### The brief

_The problem and its solution at a glance._

- describe the current problem
- what does "finished" look like (screenshots, etc)
- explicitly describe out of scope goals (you do **not** want the AI deciding this, they are ambitious workers that love adding more!)

### Acceptance checks per slice

What exactly must be true to ship each individual piece of the plan? Go beyond whether or not the code compiled.

## 2. Set boundaries

### Constraints (with real numbers)

- monthly budget (for example quota limits)
- max file upload sizes
- expected traffic limitations

### Threat and abuse model (MOST IMPORTANT FOR PRODUCTION CODE!)

- which endpoints can be abused or exploited
- who can call exploitable endpoints
- what stops bots
- sanitizing file uploads/unsafe html
- where do secrets live

## 3. Lay the foundation

### Interfaces (design or update these yourself, this is literally the foundation of your application)

- API request and response shape
- json and zod schemas
- error models
- complex type interfaces

_Real example: the ingredient shape from my recipe app, I gave the AI an exact shape to work with:_

```ts
const IngredientSchema = z.object({
  item: z.string().min(1).max(100),
  quantity: z.number().positive().nullable(), // null = "to taste"
  unit: z.string().max(20).nullable(),
  scalable: z.boolean(), // a pinch of salt doesn't double
});
```

### Established precedents and big decision opinions

The AI can copy good practices much better than it can establish them, so make sure choices are already being documented somewhere, and point your AI there. If this is a prototype app you should absolutely be researching and choosing the language, framework, database, etc.

- security decisions already made (your auth approach, cookie settings, dependency policy, etc.)

## 4. Keep the big calls yours

### Big choices get delegated back to you

Any decisions about hosting, auth, rate limiting, output formats, etc. should be drafted up by the AI as options for YOU, with the tradeoffs thoroughly investigated and presented for you to ultimately decide. This is key to having an application that feels like yours.

## Additional Prompt Instructions

After feeding it the artifacts, have your agent create a set of options and tradeoffs with the information you provided. Sometimes I use a skill called [/grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) (from Matt Pocock's super useful skills repo) that has the AI ask questions based on everything I've fed it, it helps create a less fragile draft plan with more edge cases caught early. There are even times I realized my original idea needed work in the middle of the questioning, and I went back to the drawing board after reviewing the AI's interpretation of my idea thoroughly fleshed out.

After making an initial plan draft, use your AI to its maximum potential by having it thoroughly challenge the plan after its creation, _before_ it's approved by you. You can ask it directly to tell you how this plan will fail post production, instructing it to provide verified evidence. My current workflow involves using distinct AIs as the planner and reviewer, Anthropic's models handle the planning (I have a lite planner and a heavier one depending on the task) and Copilot acts as the reviewer, increasing their chance at catching each other's mistakes.

## Post Plan Stage: Additional Guardrails

You need more layers of protection than a list of "Don't do this" attached to your initial prompt. A robust CI pipeline that properly lints, formats, and tests your code will go a long way towards building trust in the code your agent produces. Proper error logging with tools like Sentry, and tracking your data with alerts for unusual behavior on an observability platform like Grafana lets you quickly catch and fix any issues that do get through.

A workflow that incorporates logging issues, creating retros and postmortems, and improves upon itself automatically takes things to the next level, but that's for a future post. You now have the blueprint to building much sturdier AI generated plans.

In Part 2 I'll break down how to build a self improving workflow, and dive more into what happens once the plan is approved : from writing the code, to shipping a high quality fully tested PR.

Send any questions, comments, or complaints to [my Twitter/X](https://x.com/onlyjeanbean)
