# RD3N Labs

**Open-source tools for people who work with AI.**

A design changes. The engineer records the new dimensions in one chat. A week later, a different assistant works from the old ones. How do we keep the decision, its source and the reason behind it together?

RD3N Labs is where [Nizam Yüksel](https://github.com/rd3n-ai), a mechanical design engineer and founder of the lab, shares tools for problems like this.

## Tools to try

Each project below runs locally with Python and includes fictional examples and tests.

| Project | Try this |
| --- | --- |
| [Research Validator](https://github.com/rd3n-labs/research-validator) | Break a citation in a research card and see which reference needs review. A person still checks whether the source supports the claim. |
| [Technical Drawing Agent](https://github.com/rd3n-labs/technical-drawing-agent) | Change a numbered label in an SVG figure and compare it with its reference map. The checker reports static issues for a reviewer. |
| [Agent Collaboration](https://github.com/rd3n-labs/agent-collaboration) | Edit a draft after review and see the handoff checker flag the stale review. Bring your own agents or human reviewers. |
| [Engineering Catalog](https://github.com/rd3n-labs/engineering-catalog) | Look up a tube size in a synthetic stock file. See how missing sizes and unreviewed records are handled before adding a part to a BOM. |

## BOM as Code

[**BOM as Code**](https://github.com/rd3n-labs/bom-as-code) checks a mechanical bill of materials against your shop rules. In the included belt conveyor example, the AI draft calls for two bends but leaves the press brake out of the process plan. The checker flags that omission and six other errors.

[Compare the draft and the revision](https://github.com/rd3n-labs/bom-as-code#quick-start) · [See the cut plan](https://github.com/rd3n-labs/bom-as-code/blob/main/examples/belt-conveyor/out/cut-plan.md) · [Suggest a shop rule](https://github.com/rd3n-labs/bom-as-code/issues)

## Personal Intelligence Spec

[**Personal Intelligence Spec**](https://github.com/rd3n-labs/rd3n-personal-intelligence) is a way to keep your preferences, decisions and lessons in plain Markdown files. You choose what to share with each assistant. A local tool checks the files without calling an AI model.

1. [Explore the starter files](https://github.com/rd3n-labs/rd3n-personal-intelligence/tree/main/template) and write down one decision you often have to explain.
2. [Connect your AI tools](https://github.com/rd3n-labs/rd3n-personal-intelligence/tree/main/integrations) using the guide for each one.
3. [Test your memory](https://github.com/rd3n-labs/rd3n-personal-intelligence/blob/main/eval/PROTOCOL.md) in a fresh session. Can the assistant explain what changed and cite the right source?

[Quick start](https://github.com/rd3n-labs/rd3n-personal-intelligence#quick-start-2-minutes) · [Türkçe rehber](https://github.com/rd3n-labs/rd3n-personal-intelligence/blob/main/README.tr.md)

## Help improve the project

Found an outdated answer or a note the audit missed? [Open an issue](https://github.com/rd3n-labs/rd3n-personal-intelligence/issues) with a fictional example, the tool you used and what you expected. Please keep private notes and client data out of public reports. Translations, tests and pull requests are welcome.

## More from the workshop

Explore [Nizam’s engineering projects](https://github.com/rd3n-ai), including [a private AI assistant for machine shops](https://github.com/rd3n-ai/hermes-server-kit) and [a tool for turning equipment briefs into design specifications](https://github.com/rd3n-ai/claude-code-mechanical-concept).
