# Prompt Engineering Tool

One integrated tool for practicing the capabilities taught in the
[Prompt Engineering: Techniques & Patterns
lesson](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/11-llm-engineering/01-prompt-engineering).
The features below belong together in this tool; they are not separate
projects.

## Capabilities

- **Prompt patterns:** reusable persona, few-shot, template-fill, guardrail,
  decomposition, and other prompt templates.
- **Prompt builder:** fill pattern variables, catch missing inputs, and produce
  system and user messages.
- **Provider formatting:** convert the shared prompt into provider-specific
  request payloads.
- **Evaluation:** check outputs for expected format, required terms, forbidden
  phrases, and length constraints.
- **Comparison:** run the same test cases across prompt versions or providers
  and summarize their scores.

## Suggested build order

1. Define a typed pattern catalog and render prompts with clear input errors.
2. Add provider payload formatters, tested offline with fixed examples.
3. Implement deterministic evaluation criteria and report individual failures.
4. Compare prompt versions across a repeatable test suite.
5. Optionally add explicitly enabled live model calls; keep offline tests as the
   default and never store API keys in source.

Use Python's standard library for the initial implementation. Treat simple
checklist scores as signals for review, not proof that an answer is correct.
