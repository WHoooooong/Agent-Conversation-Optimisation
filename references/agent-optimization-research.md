# Agent Optimization Research

This note captures the recurring practices reviewed on April 30, 2026 for improving software-embedded agent conversations.

Use it when:
- the user asks how strong tools improve their agents today
- you need to decide whether the fix belongs in prompts, content, routing, tools, or evals
- the team wants a 24/7 continuous improvement loop rather than a one-off rewrite

## Source set reviewed

- Intercom: Fin Guidance best practices
  https://www.intercom.com/help/en/articles/10560969-fin-guidance-best-practices
- Intercom: Optimize your Help Center for Fin AI Agent
  https://www.intercom.com/help/en/articles/7269326-optimize-your-help-center-for-fin-ai-agent
- Intercom: Best practices for using Data connectors with Fin
  https://www.intercom.com/help/en/articles/9916183-best-practices-for-using-data-connectors-with-fin
- Zendesk: Best practices for conversation design for advanced AI agents
  https://support.zendesk.com/hc/en-us/articles/8357751731610-Best-practices-for-conversation-design-for-advanced-AI-agents
- Zendesk: Best practices for creating answer flows in an AI agent
  https://support.zendesk.com/hc/en-us/articles/4965031536794-Best-practices-for-creating-answer-flows-in-an-AI-agent-Legacy
- Zendesk: Best practices for creating use cases for advanced AI agents
  https://support.zendesk.com/hc/en-us/articles/8357733365402-Best-practices-for-creating-use-cases-for-advanced-AI-agents
- Ada: Playbook best practices
  https://docs.ada.cx/docs/automation/playbooks/best-practices
- Ada: Knowledge setup best practices
  https://docs.ada.cx/docs/knowledge/agent-logic/knowledge-setup/best-practices
- Ada: Testing at scale best practices
  https://docs.ada.cx/docs/optimization/testing/testing-at-scale/best-practices
- Ada: Coaching best practices
  https://docs.ada.cx/docs/optimization/coaching/best-practices
- OpenAI: Model optimization
  https://developers.openai.com/api/docs/guides/model-optimization
- OpenAI: Prompting
  https://developers.openai.com/api/docs/guides/prompting
- OpenAI: Working with evals
  https://developers.openai.com/api/docs/guides/evals
- OpenAI: Prompt optimizer
  https://developers.openai.com/api/docs/guides/prompt-optimizer
- OpenAI: Safety in building agents
  https://developers.openai.com/api/docs/guides/agent-builder-safety
- OpenAI: Trace grading
  https://developers.openai.com/api/docs/guides/trace-grading
- Anthropic: Prompt engineering overview
  https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview
- Anthropic: Prompting tools
  https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-tools
- Anthropic: Prompting best practices
  https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- Anthropic: Define success criteria and build evaluations
  https://platform.claude.com/docs/en/test-and-evaluate/develop-tests
- Anthropic: Mitigate jailbreaks and prompt injections
  https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks
- Salesforce: Agentforce
  https://www.salesforce.com/agentforce/

## What the best current tools do

### 1. They define the job clearly

Zendesk is explicit that use-case names and descriptions are a routing mechanism, not cosmetic metadata.
Ada frames playbooks like standard operating procedures.
Salesforce emphasizes defining the job to be done and the actions available to the agent.

Derived rule:
- start by describing what the agent is for
- keep use cases distinct
- do not treat every request as one generic assistant prompt

### 2. They confirm intent and keep replies short

Zendesk’s conversation design guidance is very practical:
- mirror the user’s intent early
- keep responses short
- use bullet points for instructions
- do not overpromise

Derived rule:
- fix first-turn intent acknowledgment before polishing advanced tone
- when users are trying to complete a task, brevity is usually a quality improvement

### 3. They treat guidance as focused rules, not vague aspirations

Intercom’s Fin guidance best practices stress:
- one objective per rule
- simple and precise language
- conditions like if, when, then
- separate escalation logic from tone logic

Derived rule:
- break a giant system prompt into focused instruction blocks
- if a rule is too broad, split it

### 4. They improve content, not just prompts

Intercom’s Help Center guidance and Ada’s knowledge setup guidance both emphasize:
- customer language in titles and taxonomy
- focused, well-structured content
- gaps and overlaps found through real conversations

Derived rule:
- if the content is bad or retrieval is noisy, prompt work alone will not save the experience

### 5. They simplify retrieved or tool data

Intercom’s data connector guidance warns that large or messy payloads can cause hallucinations or misinterpretation.

Derived rule:
- keep tool outputs small, structured, and directly useful
- do not dump raw API payloads into the model if you can preprocess them first

### 6. They turn workflows into explicit playbooks

Ada’s playbook guidance reads like process design:
- write clear steps
- define conditions explicitly
- cover exceptions
- avoid deeply nested, overloaded logic

Derived rule:
- for multi-step tasks, encode the workflow as a clear procedure
- if the agent must ask for inputs, validate identity, call tools, and return, that path should be explicit

### 7. They personalize with trusted context

Ada highlights practical personalization using fields like country, region, or membership status.
Salesforce positions "intelligent context" as core to enterprise agent usefulness.

Derived rule:
- personalization should come from validated fields, not guesswork
- plan, country, role, status, and recent account activity are often higher-value than general chat history

### 8. They use evals as the flywheel

OpenAI’s model optimization guide frames optimization as a loop:
- write evals
- prompt the model
- run evals on representative inputs
- tweak prompt or fine-tuning data based on feedback

Anthropic similarly starts with success criteria and empirical tests before prompt engineering.

Derived rule:
- define "good" before editing prompts
- every meaningful agent improvement should add or refine test coverage

### 9. They version prompts and variables

OpenAI’s prompt system and Anthropic’s prompt templates both emphasize:
- reusable prompt templates
- variables for dynamic context
- version control
- evaluating prompt versions against each other

Derived rule:
- never keep the live agent prompt as an undocumented blob
- separate stable rules from changing variables and retrieved context

### 10. They protect the system with guardrails

OpenAI’s agent safety guide and Anthropic’s jailbreak guidance both emphasize:
- input validation
- guardrails on risky inputs
- human confirmation for sensitive actions
- continuous monitoring for unsafe patterns

Derived rule:
- do not let untrusted text directly drive sensitive tool actions
- treat safety as part of conversation quality, not a separate afterthought

## What this means for diagnosis

When an agent feels "not smart," the problem usually lands in one or more of these buckets:

### Intent or routing

- unclear use cases
- overlapping intents
- wrong conversation path chosen

### Knowledge

- answer missing
- article titles don’t match customer wording
- too much content overlap
- retrieval returns noisy context

### Prompting

- vague system prompt
- style and task logic mixed together
- no clear clarifying-question behavior
- no explicit escalation rules

### Tooling

- tool should have been used but wasn’t
- tool output is too messy
- the agent lacks the action needed to resolve the task

### Personalization and context

- no plan, country, or account context
- stale or irrelevant memory
- wrong customer fields injected

### Measurement

- no test cases
- no prompt versioning
- no regression checks

## Derived improvement order

The sources suggest a practical order:
1. define the job and success criteria
2. inspect real conversations
3. classify failure types
4. improve content and context quality
5. tighten prompt and rule blocks
6. improve tool or workflow design
7. build evals and graders
8. only then consider fine-tuning or preference optimization

## What to collect from the user first

This skill should usually ask for:
- agent job
- target users and channels
- current stack
- current prompts or policies
- real conversation examples
- knowledge sources
- tools and actions
- personalization inputs
- latency, cost, and safety constraints
- current quality goals

## Continuous improvement loop

The best operational pattern is:
1. collect real transcripts
2. label the failure type
3. write the ideal answer or behavior
4. decide whether the fix belongs in prompt, knowledge, tools, or policy
5. add a regression test
6. rerun evals
7. deploy and monitor

This is how the skill should help the user "talk with their agent" over time rather than just produce one polished prompt and stop.

## Red flags

Call these out when they appear:
- no real transcripts, only general complaints
- prompt rewrites proposed before success criteria exist
- too many rules jammed into one instruction block
- raw tool payloads dumped into the model
- no clear escalation path for sensitive or blocked requests
- no prompt versioning or eval history
- fine-tuning suggested before the system basics are stable
