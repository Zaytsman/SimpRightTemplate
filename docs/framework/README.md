# Framework docs

How the framework works: its parts, what each one is responsible for, and how they fit together, one document per area. [`conventions.md`](conventions.md) holds the rules a new test must follow, and `CLAUDE.md` imports it; these documents explain them. When a document and the conventions disagree, the conventions are the rule.

The documents and the conventions are core files (`core.files` in `simpright.yml`): every project keeps them as SimpRightTemplate ships them, and `npm run doctor` checks it, so they always describe the core the project has. Write your project's own docs next to them, in files of your own.

| # | Document | What it covers |
|---|---|---|
| 1 | [Architecture](01-architecture.md) | The layers, the folders, the core and the app, what happens during a run, the design principles |
| 2 | [Configuration](02-configuration.md) | Environments, secrets, `env.ts`, `playwright.config.ts`, the projects, the project file and its logins, users created for the run |
| 3 | [Fixtures](03-fixtures.md) | The fixture tree: shared, API and UI fixtures, precondition fixtures, cleanup, what `@fixtures` exports |
| 4 | [API layer](04-api-layer.md) | `BaseClient`, clients, services, DTOs, tokens, error handling, the coverage hook |
| 5 | [API specs](05-api-specs.md) | How an API test is written: steps, the shared checks and send helpers, templates, attachments |
| 6 | [UI layer](06-ui-layer.md) | Pages, components, dialogs, flows, waiting for the app |
| 7 | [UI specs](07-ui-specs.md) | How a UI test is written: preconditions, setup helpers, steps and checks |
| 8 | [Test data](08-test-data.md) | Seeded constants, factories, unique names, users, cleanup, shared-data safety |
| 9 | [Scenarios and bugs](09-scenarios-and-bugs.md) | Scenario and bug files, `simpright.yml`, the validator, `doctor`, the step-title check, the smoke set |
| 10 | [Reporting and secrets](10-reporting-and-secrets.md) | Reporters, failure messages, attachments, masking, what never reaches a report |
| 11 | [The page inspector](11-page-inspector.md) | A live page's test ids and accessibility tree, read-only |

## Reading paths

- **New to the framework:** 1 → 2 → 3, then 4–5 (API) or 6–7 (UI).
- **Writing an API test:** 5, with 4 and 8 for the parts it uses.
- **Writing a UI test:** 7, with 6, 8 and 11.
- **Setting up the login:** 2, then 4's authentication.

## The kit's parts

The template leaves the [SimpRight Kit](https://github.com/Zaytsman/SimpRightKit)'s other parts off until `/simpright-setup` turns them on. Each documents itself: [CI](https://github.com/Zaytsman/SimpRightKit/tree/main/actions) (the workflows and the publishing), the [portal](https://github.com/Zaytsman/SimpRightKit/tree/main/packages/portal) on GitHub Pages, the [QA agents](https://github.com/Zaytsman/SimpRightKit/tree/main/plugins/simpright-qa), the [setup](https://github.com/Zaytsman/SimpRightKit/tree/main/plugins/simpright), and the commands of [`simpright`](https://github.com/Zaytsman/SimpRightKit/tree/main/packages/simpright) and [`@simpright/scenarios`](https://github.com/Zaytsman/SimpRightKit/tree/main/packages/scenarios). [SimpRight](https://github.com/Zaytsman/SimpRight) shows every part working on a real app.
