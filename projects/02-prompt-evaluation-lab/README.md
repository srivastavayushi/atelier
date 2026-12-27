# Prompt Evaluation Lab

Build a repeatable evaluator for comparing prompt outputs against task-specific
criteria. Begin with deterministic checks instead of asking a model to grade
itself.

## First milestones

1. Represent test cases as input, expected constraints, and candidate outputs.
2. Check word limits, required terms, forbidden phrases, and basic output shape.
3. Compare two prompt versions across the same test cases.
4. Summarize pass rates and retain the individual failures for inspection.

Make it clear that checklist scores are proxies for quality, not proof of
correctness. Add unit tests using fixed sample outputs.
