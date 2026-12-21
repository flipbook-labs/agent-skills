---
name: review-pass
description: "How to run a skills-driven pass over a change and close a task out: map the diff to the skills that govern each file, re-open those skills at the moment you touch the work, run the writing-style and code-comments critic passes over what you generated, and feed drift back with an agent-skills PR. Use when: a maintainer says 'take a pass with agent-skills' or 'apply the skills', you are reviewing your own or someone else's diff, or you are about to call a change done. Turns the routing index from a one-time startup read into a discipline you apply at production time."
type: process
---

# Review Pass

Reading a skill once at the start of a session does not make you apply it three hundred tool calls later when you write the thing it governs. This is the pass that closes that gap. Run it when you take a review pass over a change, and again as the last step before you call a task done. It routes you back into the specific skills at the point of production, after the session-start read has faded.

## Route at production time

The routing index (the library's `AGENTS.md`) is an entry point, not the whole read. Re-open the specific `SKILL.md` at the moment you do the work it covers. When you start writing a workflow, open `org/github-actions`. When you draft a changelog entry, open `org/changelog-entries`. A skill you read an hour ago is context you have half-forgotten, so re-reading the clause you are about to lean on is cheaper than the review round that catches you skipping it.

## Map the diff to the skills

Take the files the change touches and find the skills in the index that govern each one, including the ones for any prose you wrote and for the shape of the change itself. Run each skill over its files before you finish.

## Run the critic passes over what you wrote

Run the `org/writing-style` self-critic over the prose you generated and the `org/code-comments` test over the comments you added. Both apply only to what you wrote, never to what a human already wrote.

## Feed drift back the same session

The pass is also where you catch drift. If anything you just did contradicted or strained a skill you loaded, fix the skill now, following the maintenance norm in the library's `CONTRIBUTING.md`. Do not let the observation evaporate because the immediate task is done.

## When not to use

This skill is how to apply the other skills. Each one holds its own rules, and the library's `AGENTS.md` and `CONTRIBUTING.md` explain how routing works.

---

## Provenance and Maintenance

**Date stamped:** 2026-07-09. Written after a changewrite review where an agent read the relevant skills at the start of the session but still shipped a bundled module and missed the maintenance-feedback callout, because nothing re-fired the skills at production time or at task close. Examples are illustrations, not pointers into any repo's source. Updated 2026-12-21 to drop the file-to-skill table, which repeated the `AGENTS.md` index, and to point at the skills and `CONTRIBUTING.md` instead of restating them.

**Re-verify these claims when this skill next loads:** confirm `org/writing-style`, `org/code-comments`, `org/github-actions`, and `org/changelog-entries` still exist under `src/org/`. The routing discipline itself is durable doctrine with no volatile layer.
