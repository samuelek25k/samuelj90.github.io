---
title: "Model Selection Hell: Benchmarks, Product Evals, and Surviving Model Churn"
description: "Why picking the best model is the wrong problem, what aggregate benchmark scores hide, and how to build evals and an abstraction boundary that outlive any single model."
date: "2026-12-10"
category: "AI Engineering"
readingTime: "8 min read"
tags: ["Model Evaluation", "Product Evals", "Benchmarks", "System Architecture"]
---

Model selection hell is not the feeling of having too many models to choose from. It is the discovery that the choice was load-bearing, and that it expires.

Teams enter it the same way. A model is selected during a prototype, prompts are tuned against its quirks, an extraction schema is shaped around its output habits, and the evaluation suite is calibrated on its behaviour. None of that is written down as a dependency. Months later the provider sends a retirement notice, or silently ships a point upgrade, and the team discovers how much of the system was an implicit contract with one vendor's weights.

The question is not which model is best. It is how much of your architecture breaks when the answer changes.

## The clock is shorter than the system's lifetime

Model lifecycles have compressed from eighteen to twenty-four months down to six to twelve. That is now shorter than the lifespan of most production features built on top of them.

2026 made the point unambiguously. OpenAI scheduled GPT-3.5 Turbo, GPT-4, GPT-4 Turbo, o1, o3-mini and o4-mini for a single-day shutdown on 23 October, and retired the Assistants API on 26 August after a one-year notice. Anthropic retired every Claude 3.x model between October 2025 and April 2026 on notice periods of 60 to 114 days. Google shut down the Gemini 2.0 Flash family on 1 June. Notice periods differ enough to matter when planning: Azure commits to at least 60 days for generally available models, while most Bedrock models get a six-month legacy window and some get 45 days.

An empirical study of 17,703 open-source repositories found that only about 18% of migrations away from retired models happened before the shutdown date. The median fix arrived 39 days after the model was already gone, and breakage rates ran between 19% and 63% depending on the provider.

The most useful number in that study is architectural: 94% of the applications that later had to migrate had hard-coded model identifiers. A retired model is not like a retired library. A library can be pinned and kept. On the shutdown date, every request simply fails.

## Benchmarks cannot settle the question

The instinct is to resolve selection with a leaderboard. The instinct is wrong, and not for the usual hand-waving reasons.

Contamination accumulates on any benchmark that has been public for more than a year. OpenAI's own frontier evals team reported that models can reproduce original gold patches and problem statements verbatim using nothing but the task ID, an effect observed across every frontier model tested, including their own. On the SWE-bench family, one model's score moved by 35 percentage points between benchmark variants. A gap that size describes the benchmark, not the model.

This does not make public benchmarks useless. It makes them useful for exactly two things:

- **Capability floors.** They reliably tell you what a model cannot do. A model failing a category outright is real signal.
- **Deltas on a fixed harness.** The absolute score is contaminated. The difference between two releases measured on the same harness still carries information.

What they cannot do is predict behaviour on your workload, with your prompts, your input distribution and your failure costs. Nothing public can, because none of it has seen your data.

It is also worth noticing how rarely the final decision is about quality at all. In one documented migration of a customer-support question-answering service off Claude 3 Haiku, the candidate pool was restricted before quality was measured, filtered by internal vetting for training bias, privacy and compliance risk, licensing constraints and operating cost. Most production migrations are driven by data residency, enterprise deployment requirements and cloud standardisation rather than capability. The leaderboard is frequently ranking models you are not permitted to use.

## What aggregate scores hide

This is the part most teams have not instrumented, and it is where the real damage happens.

A study of item-level regressions across successive upgrades in one commercial model family found that versions raising aggregate benchmark scores by up to 7.3 percentage points performed worse on up to 8.3% of individual test items. Total reliable churn, counting both directions, ran between 21% and 28%. The upgrade improves and regresses simultaneously, and the headline number reports only the net.

The same study is damning about how most teams run evals. Evaluating each case once missed 42% of reliably changed items and falsely flagged 25% of items that had not changed at all. Scoring strictness matters just as much: a 3.9-point regression under strict scoring shrank to 0.04 points under loose scoring. If your eval runs each case a single time and scores it leniently, it is not measuring what you think it is.

Degradation also happens without any upgrade. A ten-week study tested three major model families weekly against the same 240 prompts, with human raters scoring 7,200 responses. One family stayed stable, one improved, and one degraded mid-study with no public announcement. Anthropic's own April 2026 postmortem describes the mechanism from the inside: a lowered default reasoning effort, a cached-reasoning bug and a system prompt change together degraded quality before the issue was found and rolled back.

The failure mode is consistent. Nothing crashes. Error monitoring stays green. Quality moves.

## Product evals are the only decision input you own

A product eval is a scored set of cases drawn from your real traffic, with pass criteria that reflect what actually matters to your users. It is the only artefact in this discussion that no provider can contaminate, deprecate or silently change.

The teams that handle churn well treat it as durable infrastructure rather than a launch activity. One legal technology platform ran an evaluation pipeline across four model migrations in fourteen months, caught 23 regressions before they reached production, and cut migration time from six weeks to nine days.

Four properties separate an eval suite that works from one that provides false comfort:

- **Item-level, not aggregate.** Track which cases changed and in which direction. A stable average across a 25% churn rate is not stability.
- **Repeated sampling.** You are sampling a distribution. One draw per case is not a measurement, and the 42% miss rate quantifies the cost.
- **Strict scoring.** Exact schema conformance, citation validity, refusal correctness. Loose scoring hides regressions by construction.
- **Input drift monitoring.** Model and prompts can be unchanged while your production inputs stop resembling the distribution the suite was built on, which silently invalidates the reported score.

Specific failures justify the effort. One enterprise search team that had stabilised its prompt suite against GPT-4-32k saw only 95.1% and 97.3% of regression tests pass against two newer models. A healthcare provider forced off Gemini 1.5 by deprecation found the improved replacement volunteering unsolicited diagnostic opinions, which is a liability exposure rather than a quality regression.

## Make the choice reversible

Once evals exist, selection becomes tractable: shortlist on compliance and cost, eliminate on capability floors, decide on your own scored cases. The remaining work is ensuring the decision is cheap to revisit.

The target is a capability contract of your own, not a vendor's model identifier, threaded through the application. Mature agent harnesses show the shape. OpenHands, Aider and Mini-SWE-Agent all route through a universal abstraction covering many providers, and OpenHands layers its own registry, named profiles, pluggable routers and fallback strategy on top, because the abstraction alone was insufficient.

Two cautions keep this from becoming its own trap. Too little abstraction scatters provider logic across the codebase and produces vendor lock-in; too much produces a generic interface where simple changes require navigating the entire stack, which is framework lock-in wearing better clothes. The right boundary hides provider plumbing and exposes product-relevant behaviour, because models are not interchangeable in the ways that matter.

Two details are easy to miss. No provider guarantees reasoning-trace compatibility, even within a model generation, so traces should be discarded whenever the model changes. And fallback routing is not free: research on multi-turn systems shows that switching models mid-interaction creates a context mismatch, where the model generating later turns conditions on a dialogue prefix authored by a different one, inducing measurable silent drift. The resilience mechanism can itself be the regression.

## The cheapest model is the one you do not call

The step consistently skipped is asking whether the task needs a model at all. Classification, routing, extraction from stable formats and deterministic transformations frequently do not. A heuristic that handles the common path, with a model reserved for the residual, is cheaper, faster, testable with ordinary unit tests and immune to deprecation entirely.

This also shrinks the selection problem. Every task moved behind a deterministic path is one fewer surface exposed to the next retirement notice.

## Treating churn as a scheduled event

Model selection stops being hell when the choice stops being permanent. That requires three things in place before the next notice arrives: evals you own and trust, no hard-coded model identifiers anywhere in the application, and an inventory of every call site, including the background summariser and the classification job nobody remembers.

With those, a retirement notice is a scheduled migration. Without them, it is an incident with a deadline set by someone else.

## References

- [When the Model Retires: An Empirical Study of LLM Migration in Open-Source Applications](https://arxiv.org/abs/2609.31288)
- [What Aggregate Scores Miss: Measuring Item-Level Regressions in Commercial LLM API Migrations](https://arxiv.org/abs/2608.17719)
- [When Your LLM Reaches End-of-Life: A Framework for Confident Model Migration in Production Systems](https://arxiv.org/abs/2604.27082)
- [Evaluating Performance Drift from Model Switching in Multi-Turn LLM Systems](https://arxiv.org/abs/2603.03111)
