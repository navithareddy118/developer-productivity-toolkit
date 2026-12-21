# Documentation Checklist

Use this while reading sources and writing documentation. Anything you cannot find in a source becomes `[TBD: ...]` or an **[Assumption]**, never a stated fact.

## 1. Where facts usually live

Search read-only with Glob and Grep. These are common locations, not guarantees: confirm by reading the file.

| Fact | Where to look |
|---|---|
| Project name, purpose, version | `README*`, `package.json`, `pyproject.toml`, `setup.py`, `*.csproj`, `pom.xml`, `build.gradle`, `Cargo.toml`, `go.mod`, `composer.json` |
| Dependencies and versions | The manifests above, plus lock files (`package-lock.json`, `yarn.lock`, `poetry.lock`, `requirements*.txt`, `go.sum`) |
| Runtime / language version | `.nvmrc`, `.python-version`, `.tool-versions`, `engines` in `package.json`, `requires-python`, `global.json`, `Dockerfile` base image |
| Setup and run commands | `scripts` in `package.json`, `Makefile`, `justfile`, `Taskfile`, `Dockerfile`, `docker-compose*.yml`, CI workflow files (`.github/workflows/`, `.gitlab-ci.yml`) |
| Configuration and environment variables | `.env.example`, `.env.sample`, `config/`, `settings.*`, `appsettings*.json`, `application.yml`; reads such as `process.env.X`, `os.environ`, `os.getenv`, `System.getenv`, `Environment.GetEnvironmentVariable` |
| API endpoints | OpenAPI / Swagger (`openapi.*`, `swagger.*`), GraphQL schemas (`*.graphql`), `.proto` files, route definitions (for example `app.get(`, `router.post(`, `@app.route`, `@router.get`, `@GetMapping`, `[HttpGet]`, `urls.py`, `routes/*.rb`) |
| Request / response shapes | DTOs, schema classes (Pydantic, Zod, Joi, JSON Schema), serializers, TypeScript interfaces, validation annotations |
| Authentication | Middleware, guards, decorators (`@login_required`, `[Authorize]`, `@PreAuthorize`), auth config |
| Error responses | Exception handlers, error middleware, explicit status codes in handlers |
| Business rules | Service / domain layers, validators, requirement or user story text |
| Tests that show behavior | `test/`, `tests/`, `__tests__/`, `*.spec.*`, `*_test.*` (show current behavior and example data) |
| Existing doc conventions | `docs/`, `CONTRIBUTING.md`, existing READMEs, ADRs (`adr/`, `decisions/`), doc tool config (`mkdocs.yml`, `docusaurus.config.*`, `conf.py`) |

Never copy secret values from `.env`, config or test files. Document the key name and write `<your-value>`.

## 2. What to extract, by document type

### API
- [ ] Base URL or path prefix, and API version (only if defined)
- [ ] For each endpoint: method, path, summary, auth requirement
- [ ] Path, query and header parameters: name, type, required?, default, constraints
- [ ] Request body schema with an example that matches it
- [ ] Each response status code with its body schema and an example
- [ ] Error format and known error cases
- [ ] Pagination, filtering, sorting, rate limits (only if implemented or specified)

### Feature
- [ ] What the feature does and who uses it
- [ ] Preconditions and permissions
- [ ] Main workflow, step by step, and alternate / error flows
- [ ] Business rules (limits, validations, calculations, state changes)
- [ ] Inputs and outputs the user sees (fields, messages, results)
- [ ] Related features or integrations

### README
- [ ] Project name and one-paragraph overview
- [ ] Prerequisites with versions
- [ ] Installation and setup commands, in order
- [ ] Configuration (environment variables, config files)
- [ ] How to run, build and test (real commands from scripts / Makefile)
- [ ] Usage examples
- [ ] Project structure (top-level folders only)
- [ ] License and contribution notes (only if a source states them)

### Technical
- [ ] Purpose and scope of the component or system
- [ ] Components / modules and their responsibilities
- [ ] How components interact (calls, events, data flow)
- [ ] Internal and external dependencies with versions
- [ ] Data model / storage
- [ ] Configuration and environment
- [ ] Key implementation details, error handling, logging
- [ ] Known limitations and constraints visible in code (TODOs, FIXMEs, hard-coded limits)

## 3. Audience rules

The facts stay the same for every audience. Only depth, wording and examples change.

| Audience | Focus | Include | Leave out or minimize |
|---|---|---|---|
| **Developer** | How it works and how to use or change it | Signatures, types, schemas, code examples, file references, dependencies, configuration, error handling | Step-by-step UI clicks |
| **Tester** | What to verify | Inputs and valid ranges, business rules, expected outputs, error cases and messages, states, preconditions, test data needs, how to reach each feature | Internal implementation detail that does not change observable behavior |
| **End user** | How to get a task done | Plain-language purpose, step-by-step tasks, what they will see, common problems and what to do | Code, file paths, internal names, stack traces, jargon |

## 4. Formatting conventions

- One `#` title. Use `##` and `###` in order; do not skip levels.
- Tables for parameters, fields, config keys, dependencies and status codes.
- Fenced code blocks with a language tag (`bash`, `json`, `http`, `python`...). Commands must be copy-pasteable; do not put `$` prompts in front of them.
- Use `inline code` for file names, paths, commands, keys, field names and values.
- Numbered lists for sequential steps; bullets for unordered items.
- Use the project's own names for things, spelled the way the code spells them.
- Add a short table of contents only when the document has more than about six `##` sections.

## 5. Signs of invented content (avoid)

- An endpoint, field, status code or config key you cannot point to in a source
- "Standard" sections filled with generic text (for example a License section when no license file exists)
- Response examples whose fields do not match the schema or code
- Setup steps or commands that do not exist in the project's scripts
- Version numbers not found in a manifest or lock file
- Behavior described from a requirement as if the code confirms it (or the reverse)

## 6. Quality checks before delivering

- [ ] Every endpoint, parameter, config key, command and dependency traces to a source in the Sources table
- [ ] Every gap is a `[TBD: ...]` in the body and is listed under Missing information
- [ ] Every assumption is labeled and listed under Assumptions
- [ ] Recommendations are separate from the documentation itself
- [ ] Examples match the real schemas and use fictional data only; no secrets or personal data
- [ ] The wording and depth suit the stated audience
- [ ] The document follows existing project conventions where they exist
- [ ] No application source file was modified
