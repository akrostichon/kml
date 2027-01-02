# Working on KaraXML

Start with the assigned GitHub issue, [scope](docs/vision.md) and [issue playbook](docs/playbooks/implement-issue.md). Follow its task map to read only relevant design pages. Check prerequisites against the checkout and merged PRs. Never assume a planned package exists.

GitHub owns scope, dependencies and acceptance checks for each task. Design pages own cross-cutting behavior until the corresponding versioned spec exists. See [decision records](docs/decisions/README.md) for rationale. If an issue conflicts with an accepted decision, identify the conflict and continue independent work. Do not silently change the contract.

Keep one issue per change where practical. Write code and docs in English. Use strict TypeScript and browser ESM. Keep core independent of DOM, audio transport and wall clocks. Pass media time into pure functions.

Start a behavior change with a failing local fixture or test. Preserve existing compatibility fixtures. Never send local songs to a service. Explain any dependency and its maintenance cost. Run npm run check and report anything unverified. Do not publish packages or edit Karamel-Web as part of a KaraXML change.

For manual handoffs use the [smallest runnable target](CONTRIBUTING.md#local-previews). Run full verification yourself. Ask the tester to build or check the whole repository only when the test requires it and explain why. Stop on setup errors to avoid stale builds.

Follow [CONTRIBUTING.md](CONTRIBUTING.md) for review. Keep instructions portable across Codex, Copilot and human contributors. Locally installed skills are optional. Never depend on prior chat context.

Give each new component under packages/* or apps/* a private npm workspace with its own scripts and TypeScript config extending tsconfig.base.json. Keep root scripts generic. Follow the [workspace conventions](docs/architecture.md#workspace-commands) and verify clean builds without relying on npm traversal order.
