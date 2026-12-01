# OpenAI tasking guidance

Last verified on 2026-12-01 for GPT-6.2 Astra and Sol.

Official sources:

- [Codex skills](https://developers.openai.com/codex/skills) and [official Skill Creator](https://github.com/openai/skills/tree/main/skills/.system/skill-creator)
- [Prompting GPT-6.2 in Codex](https://learn.chatgpt.com/guides/prompting-gpt-6-2-astra)
- [Using GPT-6.2: task completion](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.2-astra#task-completion) and [time awareness and async input](https://developers.openai.com/blog/time-awareness-and-async-input-for-personal-agents)
- [Prompting](https://developers.openai.com/api/docs/guides/prompting.md) and [evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)

## Stable guidance used by this skill

- Keep the entrypoint focused and disclose conditional detail through references.
- Make the skill description concise and discriminating because it controls implicit selection.
- Favor lean instructions: state a rule once, retain domain context and hard constraints, and omit generic process noise.
- Define authorization and autonomy boundaries so safe read-only analysis can continue while external, destructive, costly, or scope-expanding work stops for approval.
- Brief the implementer as a colleague. Give them the context behind the outcome and the evidence the reviewer will use to accept it. Leave equivalent design choices to their judgment.
- For longer tasks, GPT-6.2 guidance recommends specifying which decisions need user input and allowing reversible assumptions. Async input can let independent work continue. The meeting-brief example uses an application deadline. This skill requires neither a timer nor a particular tool.
- Keep task prose concise and specific; choose verification proportionate to risk. Evaluate prompt changes with representative fixtures rather than presuming one model run guarantees future behavior.

When the user requests current OpenAI behavior, model properties, API details, Codex behavior, or installation guidance, use `$openai-docs` when it is available; otherwise fetch the current official page directly before asserting it. Use official OpenAI documentation rather than community material for those claims. Do not treat this dated summary as evidence of current pricing, availability, limits, aliases, or defaults.
