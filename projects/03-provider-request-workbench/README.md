# Provider Request Workbench

Build a provider-neutral prompt representation and convert it into request
payloads for different model APIs. The initial version should only construct
payloads; it should not make network calls.

## First milestones

1. Define a shared prompt structure for system instructions and user input.
2. Write one formatter per provider, keeping provider-specific field names
   isolated.
3. Test each formatter against a known prompt and expected payload.
4. Document differences the shared structure cannot express.

Do not put API keys in source code. If live calls are added later, make them
explicitly opt-in and keep offline tests as the default.
