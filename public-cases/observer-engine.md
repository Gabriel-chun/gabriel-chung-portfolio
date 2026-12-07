# Observer Engine — Model-agnostic reasoning workspace

**競技卡牌推理與可追溯的人類判斷研究原型**

Independent product research and prototype by Gabriel Chung.

## Problem

A single language-model answer is not a durable model of how a player evaluates a game. Observer Engine explores how to preserve factual card information, strategic reasoning, contextual evidence and human-approved memory separately.

## V0.1 architecture

```text
Deck → Model → Context → Reason → History
```

| Object | Purpose |
| --- | --- |
| Deck Snapshot | Human-confirmed decklist and grounded card facts |
| Deck Model | Reusable strategic interpretation of roles, rhythm and transformation |
| Context Source | Player notes, testing observations and other relevant evidence |
| Reasoning Run | A question, model, context references and structured result |
| Memory Candidate | Proposed durable knowledge that the human can accept or reject |

The prototype uses Scryfall for card-data grounding and an external LLM copy/import workflow. The model execution remains external to keep the reasoning contract model-agnostic while the schema stabilizes.

## Selected design principle

Facts, model inference and durable memory are distinct. A proposed relationship or strategy is not automatically promoted to accepted knowledge.

Illustrative synthetic record (not a production schema):

```json
{
  "question": "When should the deck shift from defense to pressure?",
  "context_refs": ["synthetic-observation-01"],
  "inference": "Pressure may be appropriate after stabilizing",
  "memory_candidate": { "status": "pending_human_review" }
}
```

## Status and limitations

V0.1 is a research prototype. Direct model API integration, automatic context retrieval/ranking, multi-game adapters beyond MTG, formal validation beyond JSON parsing, model comparison UI and cloud persistence/authentication are postponed.

## Public scope

This case study shares the architecture and a synthetic example only. It excludes private decklists, player memos, reasoning history, internal prompts, deployment configuration and the full private implementation.
