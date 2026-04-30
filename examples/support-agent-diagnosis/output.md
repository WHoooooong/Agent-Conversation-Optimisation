## Brief

- Product: SaaS support assistant
- Agent job: answer common support questions and hand off when needed
- Users: existing customers
- Channels: web chat and in-app messenger
- Languages: English

## Current Setup

- Model: hosted LLM
- Prompt or instruction setup: one broad system prompt
- Tools and actions: none
- Knowledge sources: help center articles
- Personalization fields: not provided
- Escalation path: human support team

## Success Criteria

- What good looks like: accurate answers, correct article selection, better clarification, calmer replies for frustrated users
- What bad looks like: generic answers, wrong article links, no follow-up question when context is missing
- Business metrics: containment for resolvable issues, lower unnecessary escalation, higher CSAT
- Operational constraints: avoid long answers and preserve handoff quality

## Failure Taxonomy

| Failure type | What it looks like | Likely cause | Priority |
| --- | --- | --- | --- |
| Wrong article retrieval | links the wrong doc | weak titles or overlapping articles | high |
| Missing clarification | answers before key context is known | no explicit clarification rule | high |
| Generic response style | sounds robotic and vague | style prompt too broad | medium |
| Frustration handling | weak empathy when users are upset | no focused escalation or empathy rule | medium |

## Conversation Design Fixes

- Intent confirmation: start by briefly mirroring the issue before answering
- Clarifying-question rules: ask a follow-up when product, plan, or error state is ambiguous
- Reply length and format: keep answers short and step-based
- Escalation behavior: escalate on billing, account risk, or repeated unresolved frustration
- Tone and empathy: add a short, calm acknowledgment for frustrated users

## Prompt Architecture

- System role: helpful support agent for existing customers
- Task rules: answer only from trusted support content and ask clarifying questions when required
- Style rules: concise, warm, direct, no marketing language
- Tool-use rules: n/a for now
- Escalation rules: specific issue-based triggers, not a vague "if unsure"
- Variables and context: product area, plan, known account metadata when available

## Knowledge And Tool Fixes

- Content taxonomy: rename vague article titles into customer-language titles
- Retrieval or context changes: reduce overlap between near-duplicate articles
- Tool payload cleanup: n/a yet
- Personalization additions: inject plan and product module when known
- SOP or workflow changes: document refund, billing, and access issues as separate paths

## Example Improved Dialogues

### Before

- User: I can't get search working
- Agent: Please read this article about search settings.

### After

- User: I can't get search working
- Agent: I can help with search. Which product are you using, and what happens when you try it? Once I know that, I can give the right steps or connect you to support if needed.

## Eval Plan

- Core scenarios: login help, search issues, billing questions, angry user, ambiguous request
- Edge cases: missing product context, outdated article, unsupported request
- Grading method: exact checks for required clarifiers plus LLM grading for tone and relevance
- Prompt versioning: store prompt versions and rerun the same transcript set after every change

## Continuous Improvement Loop

1. Capture bad conversations weekly
2. Label failure type
3. Rewrite ideal answer
4. Update prompt, article, or routing rule
5. Add transcript to eval set
6. Re-test before release

## Open Questions

- Which article clusters currently overlap the most
- Whether account metadata can be passed into the agent safely
- Whether certain support requests should skip the bot entirely
