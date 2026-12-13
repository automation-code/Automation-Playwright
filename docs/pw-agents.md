### Playwright Test Agents

Playwright comes with three Playwright Test Agents out of the box: **planner, generator** and **healer**.

These agents can be used independently, sequentially, or as the chained calls in the agentic loop. Using them sequentially will produce test coverage for your product.

1. planner explores the app and produces a Markdown test plan
2. generator transforms the Markdown plan into the Playwright Test files
3. healer executes the test suite and automatically repairs failing tests

### Install agents in vscode

```
npx playwright init-agents --loop=vscode
```

## Planner

Planner agent explores your app and produces a test plan for one or many scenarios and user flows.

#### Input

- A clear request to the planner

* A seed test that sets up the environment necessary to interact with your app

- A Product Requirement Document (PRD) for context (optional)

#### Prompt

Explore the Todo app interface, create a test plan for basic operations.

```
import { test, expect } from './fixtures';

test('seed', async ({ page }) => {
  // this test uses custom fixtures from ./fixtures
});
```

##### Notes

- Planner will run this test to execute all the initialization necessary for your test including the global setup, project dependencies and all the necessary fixtures and hooks.

* Planner will also use this seed test as an example of all the generated tests. Alternatively, you can mention the file name in the prompt.

#### Output

- A Markdown test plan saved as specs/basic-operations.md.

* The plan is human-readable but precise enough for test generation.

## Generator

Generator agent uses the Markdown plan to produce executable Playwright Tests. It verifies selectors and assertions live as it performs the scenarios. Playwright supports generation hints and provides a catalog of assertions for efficient structural and behavioral validation.

#### Input

- Markdown plan from specs/

#### Prompt

Generate tests for the "### 1. Adding New Todos" section.

##### Notes

- Notice how the basic-operations.md is included in the context of the generator.

* This is how generator knows where to get the test plan from. Alternatively, you can mention the file name in the prompt.

### Output

- A test suite under tests/

* Generated tests may include initial errors that can be healed automatically by the healer agent

## Healer

When the test fails, the healer agent:

- Replays the failing steps

* Inspects the current UI to locate equivalent elements or flows

- Suggests a patch (e.g., locator update, wait adjustment, data fix)

* Re-runs the test until it passes or until guardrails stop the loop

#### Input

Failing test name

#### Prompt

Fix the test

#### Output

A passing test, or a skipped test if the healer believes that functionality is broken.
