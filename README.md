# Testence for Gemini CLI

Four skills for writing and investigating Playwright tests in Python. Use Gemini to plan and author tests. Run the resulting pytest suite in CI without a model.

## Install

Review the [skill files](skills), then run:

```sh
gemini extensions install https://github.com/kiselas/testence-gemini
gemini skills list
```

The extension contains instructions and references only. It starts no servers and installs no Python dependencies. Restart an open Gemini CLI session after installing it.

To run tests, use Python 3.10+ and a project virtual environment. This skill pack targets [Testence 0.1.0a4](https://pypi.org/project/testence/0.1.0a4/), an alpha release.

```sh
python -m pip install testence==0.1.0a4
python -m playwright install chromium
testence doctor
```

## Try a planning request

> Use testence-plan to design a test for a profile editor. Clicking Save should persist the new display name. Check the confirmation in the UI and read the profile through the API. Ask me for the endpoint and test account before running anything.

| Skill | When to use it |
| --- | --- |
| [testence-plan](skills/testence-plan/SKILL.md) | Define scenarios, expected outcomes and independent checks. |
| [testence-author](skills/testence-author/SKILL.md) | Turn an approved plan into executable tests. |
| [testence-triage](skills/testence-triage/SKILL.md) | Investigate why a run failed using its evidence pack. |
| [testence-repair](skills/testence-repair/SKILL.md) | Propose a reviewable change that preserves the original claim. |

Only use targets you have permission to test. Review screenshots and recorded data before sharing evidence with a model.

## Provenance

The [Testence repository](https://github.com/kiselas/testence/tree/v0.1.0a4/src/testence/agent/skills) is the source of the skills. CI compares every file against the pinned upstream commit, checks the pack version, and installs the extension in an isolated Gemini CLI profile. Update the source pin and the copied skills together.

[Agent workflow](https://github.com/kiselas/testence/blob/main/docs/en/agent-workflow.md) · [First test](https://github.com/kiselas/testence/blob/main/docs/en/first-test.md) · [Apache-2.0](LICENSE)
