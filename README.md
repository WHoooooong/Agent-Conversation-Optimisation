# Agent Conversation Optimizer

Turn weak in-product agent conversations into a clearer conversation design, prompt system, knowledge strategy, and continuous improvement loop.

## Quick example

Input:

> "我们软件里的 Agent 很笨，经常答非所问，也不会追问。帮我把对话智能化做起来。"

What this skill should do first:
- clarify the use case, users, channels, and current failure patterns
- ask what model stack, prompts, tools, and knowledge sources exist today
- collect real conversation examples before proposing prompt changes
- decide whether the main problem is content, prompt, tool use, evaluation, or orchestration

## Lightweight use

Copy `skill.md`, `template.md`, `references/`, and `examples/` into your own local skill library.

Use it as a standalone reference, or adapt the template for agent quality reviews, prompt rewrites, and continuous optimization programs.

## What it does

This skill helps product, support, and AI teams make software-embedded agents feel more useful, more accurate, and more trainable over time.

Use it to:
- diagnose why an agent sounds weak, generic, or confused
- ask for the missing technical and product context before giving advice
- improve prompts, guidance, escalation, and clarification behavior
- identify whether the real problem sits in knowledge, tools, conversation design, or evaluation
- set up a repeatable improvement loop from transcripts to tests to prompt or model updates
- help the user actively coach their agent over time instead of treating improvement as a one-off rewrite

## Why it matters

Many product teams think their agent is "not smart enough" when the real problem is one of these:
- vague success criteria
- poor knowledge structure
- weak clarification logic
- missing tool or context wiring
- no evals or regression testing

This skill forces those layers apart and improves them in the right order.

## When to use it

Use it when:
- the user has an in-product agent, copilot, or support assistant that feels weak
- the team needs better answers, follow-up questions, escalation behavior, or tone
- the team wants a continuous improvement loop rather than a one-time prompt rewrite
- the system needs to support multilingual, multi-channel, or tool-using conversations

Do not use it when:
- there is no real agent experience yet
- the task is pure model hosting or infrastructure procurement
- the problem is only UI polish with no conversation or reasoning issue
- the user wants theoretical AI commentary instead of product-facing improvement work

## What to provide

Give it:
- the product and the agent’s job to be done
- the target users and channels
- the current model stack and orchestration setup, if known
- the current prompts, instructions, or policies, if available
- real transcripts or failure examples
- current knowledge sources, tools, and personalization inputs
- latency, cost, safety, or escalation constraints

If these are missing, the skill should ask for them before proposing deep changes.

## What you get

You should get:
- a diagnosis of the current agent quality problem
- a failure taxonomy
- conversation design fixes
- prompt and instruction architecture recommendations
- knowledge, tool, and context improvements
- example rewritten replies and clarifying questions
- an eval plan
- a continuous improvement loop for 24/7 iteration

## Modes

Current modes include:
- current-state diagnosis
- prompt and conversation rewrite
- knowledge and tool-context audit
- eval and continuous-improvement loop design
- live coaching mode, where the user brings transcripts and iterates with the skill over time

If the mode is unclear, the skill should infer the closest fit and say so.

## Flow

```mermaid
flowchart TD
    A[Real agent conversations] --> B[Clarify use case, users, and stack]
    B --> C[Classify failures]
    C --> D[Fix prompt, knowledge, tools, or escalation logic]
    D --> E[Rewrite replies and dialogue behavior]
    E --> F[Create evals and test cases]
    F --> G[Run continuous improvement loop]
```

## How to use it

Common prompts:
- "帮我优化产品内 Agent 对话，先问我缺失信息。"
- "Use this skill to diagnose why our support agent gives generic answers."
- "Help me redesign our agent prompt, clarification behavior, and escalation logic."
- "Build a continuous improvement loop so we can keep training the agent from real chats."

A good request usually includes:
- the agent’s job
- target users
- bad conversation examples
- current prompt or instruction snippets
- available knowledge and tools
- quality, latency, or safety constraints

## Template

Use `template.md` as the default output shape.
It is meant to be copied and trimmed, not followed mechanically.

## Research note

The design guidance for this skill is grounded in current vendor best practices from Intercom, Zendesk, Ada, OpenAI, Anthropic, and Salesforce.

Use `references/agent-optimization-research.md` when:
- the user wants to understand how strong tools are doing this today
- the team needs to decide whether the next fix belongs in prompts, content, tooling, or evals
- the product needs a longer-lived optimization system

## Notes

- Start from real transcripts, not abstract complaints.
- Do not blame the model for a context or orchestration problem.
- Improve the system in layers: success criteria, prompt, content, tool context, evals, then model tuning.
- Keep a persistent loop from bad conversations to new tests and prompt versions.
