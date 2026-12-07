# Knock Knock — Career Research & Positioning

**敲門｜從能力理解到求職研究**

Independent product research and prototype by Gabriel Chung.

## Problem

A person's demonstrated capabilities and a hiring market's interpretation of those capabilities are not always the same. Knock Knock explores how natural language, job descriptions and evidence can support a more accountable career-positioning process.

## Current prototype

The V0.3.1 interface supports a human-directed workflow:

1. Prepare a job description and work context.
2. Generate a structured prompt for an external language model.
3. Import the model's JSON output and inspect the results.
4. Use Knock Map to organize positioning and next-step materials.

The prototype uses React, Vite and browser-local draft storage. The interface does not itself call an AI API or automatically apply for jobs. Browser local storage is not an encrypted vault.

## Research direction (proposed)

Separate public job discovery from private candidate evidence. Validate the original listing and remote-work eligibility before matching explicit requirements with candidate evidence. Distinguish source claims, inferences and unknowns. Retain the human decision: Apply, Hold, Reject or Needs verification.

Illustrative, synthetic evidence mapping (not a production API contract):

```json
{
  "requirement": "Build accessible web interfaces",
  "evidence": "Example prototype with keyboard navigation",
  "verification": "needs_review",
  "decision": "needs_verification"
}
```

## Status and limitations

The original positioning UI exists. Automated collection, source verification, continuous tracking and integrations are research directions, not claims of completed functionality. The V0.3.1 notes leave deployment and visual acceptance checks pending.

## Public scope

This case study is a selected public description. Private applicant information, raw conversations, internal prompts, source configuration and full implementation are not included.

The independent product's research direction was inspired by [Mads Lorentzen's ai-job-search](https://github.com/MadsLorentzen/ai-job-search); the project documentation states no upstream code was copied.
