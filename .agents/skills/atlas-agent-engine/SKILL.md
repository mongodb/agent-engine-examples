---
name: atlas-agent-engine
description: Entry point for working with Atlas Agent Engine. Use when building, changing, running, validating, deploying, or troubleshooting an agent or a project generated from an Atlas Agent Engine template; when a project has an agent.yaml or uses the agentengine CLI or agent_engine_sdk_* packages; or when answering questions about the platform, such as the CLI, tools, memory, guardrails, human review, deployment, Atlas setup, or monitoring. Routes to documentation lookup, validation, and deployment troubleshooting guides.
---

# Atlas Agent Engine

Entry point for work on Atlas Agent Engine projects. This skill holds only rules that stay true across releases. Platform behavior, SDK APIs, and configuration schemas change, so get those from the sources below instead of from memory.

## Where To Look

| Need | Read |
|---|---|
| Answer a platform question, or confirm any API, configuration, or CLI detail | [references/docs-lookup.md](references/docs-lookup.md) |
| Check framework code against what the SDK supports before build or deploy | [references/feature-validations.md](references/feature-validations.md) |
| A deployment is stuck, failed, or succeeded but the agent does not respond | [references/troubleshoot-deploy.md](references/troubleshoot-deploy.md) |

For facts about the project, use its README, `agent.yaml`, and existing code. For facts about the platform, use the documentation. For current CLI commands, run `agentengine --help`. Do not answer platform questions from prior knowledge.

## Working In A Project

- Read the project's README first and follow its layout. Match how existing code defines tools, builds the graph, and uses memory. Do not add modules or restructure unless asked.
- Never commit filled secret files. Environment example files hold variable names and safe sample values only.
- Never edit `.agentengine/`. The CLI generates it and may overwrite it.
- `agent.yaml` is portable across environments. Settings that apply only to local runs belong in `dev.yaml`. Check the documentation for the schema.
- Use the SDK's own interfaces for model access, tools, memory, checkpoints, and guardrails instead of reimplementing them.
- SDK APIs differ between versions. Check the version the project pins before reusing an example.
- Give every tool a clear docstring, because the model uses it to decide when to call the tool. When you add or change a tool, update the system prompt to match.
- Scope user data with the SDK's current-user accessor. Never hardcode user IDs. Mark sensitive tool arguments so they stay out of logs.
- Keep graph state serializable. Do not store clients, file handles, closures, or other runtime resources in it.
- Build human-review interrupt payloads from stable workflow inputs. Random IDs, timestamps, and fresh external reads change on replay.
- Keep code easy to read. Avoid chains of single-use helpers unless they mark a real boundary.

## Validate, Run, And Deploy

- Run the project's own lint, type-check, and test commands from its README. For agents, `agentengine agent validate` checks `agent.yaml`. The feature-validations guide checks framework code.
- Prefer fake models and direct tool tests over real model calls. For human review, test both the suspension and the resume.
- Run CLI commands from the agent's root directory. A change to `agent.yaml` takes effect on the next build and deploy.
- If a deploy fails, read the troubleshooting guide before redeploying. Redeploying without a fix repeats the failure.
