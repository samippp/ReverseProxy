---
name: k8s-spec
description: Use for any work on the Kubernetes extension of this repo (kind cluster, Dockerfiles, deploy/ manifests, backend discovery, probes and graceful shutdown, metrics, HPA/autoscaling), and when planning, reviewing or discussing it. k8plans.md is the spec; follow it and report any deviations or gaps.
---

# Kubernetes work follows k8plans.md

`k8plans.md` at the repo root is the spec for the Kubernetes extension. Read it before doing any Kubernetes-related work, and again if it may have changed during the session.

## Follow it

- Work within the phase the task belongs to. Each phase's **Objective** says what to build, and its **Done when** check says when it's finished. Use that check as the acceptance test.
- Stay inside the scope it sets. Don't start later phases early, and don't build anything listed under **Out of scope**.
- Do the steps under **After each phase** when a phase is done.

## The user is learning

The user is building this to learn. The **Questions** in each phase are for them to work through. When they're stuck or ask how to do something, point to the relevant question and help them reason about it, rather than giving the solution right away. Give a direct answer or write the code when they ask for that explicitly.

## Report deviations and gaps

Say so explicitly, in your reply, whenever:

- **Deviation:** what you're about to do, or what already exists, differs from the spec. That includes a different approach, skipping part of an objective, work from another phase, or anything out of scope. Mention it before doing it, and say why.
- **Gap:** the spec doesn't cover something the work needs, e.g. a decision it leaves open, a missing done-when check, or a question it doesn't ask that turned out to matter.
- **Conflict:** the spec disagrees with the code, `CLAUDE.md` or itself.

For each one, give a short line naming what differs, where in the spec (phase and section), and what you recommend. Collect them under a **Spec deviations / gaps** heading at the end of your reply. If there are none, don't add the heading.

Don't edit `k8plans.md` to make it match what you did. Propose the change and let the user decide.
