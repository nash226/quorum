## Why Quorum Exists

AI answers can sound confident while drifting from approved policy. Quorum
breaks an answer into claims, compares each claim with source evidence, and
returns reviewer-ready `verified`, `contradicted`, `unsupported`, or
`needs_review` verdicts. The first wedge is HR and customer-support policy
verification, where grounded answers are high-volume and costly to get wrong.

The current product boundary is local execution: the CLI and local HTTP API
cover single-answer and batch verification, reviewer handoffs, and evaluation
workflows. Durable API hosting and queue persistence remain roadmap decisions,
so integrations can adopt the verified local contracts without implying a
hosting or storage commitment.

See [the architecture guide](docs/architecture.md) for the verification data
flow, report roles, and current deployment boundary.

The shipped product surface now covers the full review loop:

For local integrations, `quorum serve` exposes verification, batch review,
reviewer-queue summaries, evaluation, health probes, and the OpenAPI contract
over HTTP. The same
workflows are available from the CLI, so teams can start with checked-in
policy files and move to an agent integration without changing the evidence
report shape. The current service is intentionally a local HTTP boundary;
durable hosting and queue storage remain roadmap decisions.

Those decision-gated boundaries are called out explicitly in
[`docs/roadmap.md`](docs/roadmap.md), so implementation work can continue on
the unblocked local CLI/API and evaluation surfaces without assuming hosting
or storage choices.

The packaged CLI and programmatic API now expose one aligned answer/source
format contract for Markdown-family, AsciiDoc, Org-mode, MediaWiki,
reStructuredText, LaTeX, Textile, text/configuration, HTML/XHTML, PDF/DOCX,
RFC 822 email, and structured JSON/JSONL/NDJSON/JSON5/JSONC/YAML/XML/TOML/
CSV/TSV exports; run `npm run formats` to inspect the exact extensions available
to integrations. The README format summary now matches that published
contract, including document, email, tabular, and structured answer discovery.
Newline-delimited JSON (`.jsonl` and `.ndjson`) is normalized record by record,
and Textile (`.textile`) exports retain a clean filename fallback title in
evidence reports.

## Directory Discovery

Batch verification recursively discovers supported answer files and approved
sources inside nested directories. Hidden files, hidden directories, and
common editor temporary files are skipped, so teams can organize policy
libraries by domain without flattening them first. The same format contract is
available to integrations with `npm run dev -- formats --json`.

## Other CLI Commands

The CLI also exposes focused commands for discovery, evaluation, review
operations, and integrations:

- `formats`: print the supported answer and source format contract, with
  `--json` for automation.
- `extract-claims`: inspect the atomic claims Quorum would verify from an
  answer file.
- `evaluate`: run evaluation fixtures and export scorecards for regression
  checks and domain comparisons.
- `review-queue`: turn evaluation results into a reviewer work queue, filtered
  by domain or queue status when needed.
- `serve`: start the local HTTP API for agent integrations.
- `openapi`: export the API contract without starting the server.
- `version`: print the CLI/API version, with `--json` for health checks.

For reviewer-facing and integration handoffs, `verify` and `verify-batch` also
accept `--answer-label <label>`, `--generated-at <timestamp>`, and
`--result-json` (or `--result-json-out <path>`). Batch runs can add
`--aggregate-summary-csv-out <path>` for one queue-level row, while
`import-review` accepts `--review-csv -` and verification accepts `--answer -`
for text streamed through stdin. These options preserve human routing context
alongside deterministic, gate-aware artifacts.

Each command has focused help available without input files:

```bash
npm run dev -- formats --help
npm run dev -- evaluate --help
npm run dev -- serve --help
```

## Other CLI Commands

The CLI also exposes focused commands for discovery, evaluation, review
operations, and integrations:

- `formats`: print the supported answer and source format contract, with
  `--json` for automation.
- `extract-claims`: inspect the atomic claims Quorum would verify from an
  answer file.
- `evaluate`: run evaluation fixtures and export scorecards for regression
  checks and domain comparisons.
- `review-queue`: turn evaluation results into a reviewer work queue, filtered
  by domain or queue status when needed.
- `serve`: start the local HTTP API for agent integrations.
- `openapi`: export the API contract without starting the server.
- `version`: print the CLI/API version, with `--json` for health checks.

Each command has focused help available without input files:

```bash
npm run dev -- formats --help
npm run dev -- evaluate --help
npm run dev -- serve --help
```

## Quick Start

After installing dependencies, run the complete pre-PR validation gate with:

```bash
npm run check
```

This runs the tests, TypeScript build, local API and CLI smoke checks,
packaged-entrypoint smoke checks, and the evaluation benchmark.

The current default branch passes this gate, keeping the documented local
workflow aligned with the repository's CI checks. The latest verification also
covers the versioned format-discovery contract, query-bearing HTTP discovery
requests, and the packaged CLI/API smoke paths described above.

For a quick command overview, run `npm run help` (or `npm run dev -- -h`).
Both top-level help aliases exit successfully and print the same usage guide.

`npm run status:refresh` keeps the generated status page's shipment table
stable across repositories by displaying the first seven characters of each
shipped commit, independent of Git's automatic abbreviation length.

To see the exact extensions discovered for approved sources and AI-generated
answers, run the dedicated format-contract command:

```bash
npm run formats
```

Pipe a generated answer directly into verification with `--answer -` when an
upstream agent or workflow does not write an intermediate file:

```bash
cat generated-answer.md | npm run dev -- verify --answer - --source-dir examples/sources --json
```

Stdin is consumed once per command, so `--answer -` and `--source -` cannot be
used together.

Integrations can consume the same contract as sorted JSON arrays with:

```bash
npm run formats -- --json
```

Run `npm run help` for the complete installed CLI command reference.

Every shipped command also accepts `--help` or `-h`, so integrations and
operators can inspect a command's usage before preparing answer, source, or
reviewer inputs.

This command is the source of truth for directory discovery: it prints the
separate source and answer extension sets used by `verify-batch`, so scripts
can confirm the packaged input contract before submitting a batch.
Use `npm run formats -- --json` when an integration needs the same contract as
sorted machine-readable `sources` and `answers` arrays. The JSON response also
includes a `version` field (currently `0.1.0`) so integrations can reject an unexpected
contract before submitting an export. The packaged smoke check compares both
the human-readable and JSON arrays with the library export,
so published CLI and API format capabilities cannot silently drift apart.

The response shape is intentionally small and stable:

```json
{"version":"0.1.0","sources":[".csv",".md"],"answers":[".csv",".md"]}
```

The real arrays include every supported alias and are sorted alphabetically;
the abbreviated example shows the contract shape rather than the full list.
The repository test suite also invokes this npm alias end to end, keeping the
documented command wired to the same contract during development.
The directory contract includes the standard `.markdown` alias for both
answers and approved sources, so Markdown exports do not need to be renamed
before batch verification.
The same directory contract also discovers `.text` plain-text exports for both
answers and approved sources, preserving their filename-based evidence titles.
CSV and TSV exports are also accepted as direct answer and source inputs, so a
small tabular policy export can be verified without converting it first.

The published package smoke check also runs the CLI `verify-batch` contract,
including a verified answer alongside an empty draft so batch routing stays
machine-readable after packaging. It also exercises the packaged
`review-queue` command, including its generated timestamp and JSON/CSV queue
overview artifacts, queue-status filtering, and HR-only benchmark drift
filtering, plus the HTTP queue's `queueStatus` and policy-domain filters. The
packaged HTTP claim-preview check also covers Markdown table rows,
so the published artifact keeps table headers and separators out of claims. It
also verifies that `/extract-claims` returns caller-supplied `answerPath` and
`answerLabel` values, preserving provenance for reviewer and workflow clients.
The CLI `extract-claims --result-json` and `--result-json-out` formats now carry
the same answer provenance while keeping the legacy `--json` claims-only format.
Direct `verify --result-json` responses preserve the structured answer path too,
so JSON answer exports remain traceable in single-answer workflow handoffs.
The packaged CLI smoke gate checks both machine-readable forms, including the
answer path and reviewer-facing label in the saved result artifact.
Programmatic batch verification also honors excluded answer paths for explicit
inputs, keeping generated reports and other output files out of a re-run.
The plain-text batch report also repeats source titles, trust, freshness, and
paths inside each answer section, so copied reviewer findings retain their
evidence provenance without needing the full report header.

```bash
npm install
npm run check
npm run dev -- verify \
  --answer examples/answers/hr-answer.md \
  --source-dir examples/sources \
  --json
```

`npm run check` is the recommended pre-PR gate and matches the repository CI
workflow: it runs tests, the TypeScript build, HTTP and packaged-artifact smoke
checks, and the checked-in evaluation suite in one command.
The package-script contract test keeps this gate aligned with the commands CI
actually runs.
The packaged smoke check also compares `quorum formats` with the library's
exported source and answer extension contract, so CLI discovery cannot drift
from the API and programmatic workflow surface.
The CLI contract test applies the same exact comparison during ordinary test
runs, catching format-list drift before a package smoke run.

Plain-text `.log` exports are accepted for both answers and approved sources,
so support and audit log evidence can be verified without renaming files.
The direct CLI path is regression-tested with `.log` answer and source files,
including answer and source path provenance in the JSON report.
The packaged CLI smoke gate also verifies direct `.log` answer and approved-
source verification, preserving log-file paths and the extension-free source
title after publishing.
It also verifies the packed CLI can directly verify `.ini` answer and policy
files, keeping this lightweight enterprise export path covered after publishing.
The [CLI guide](docs/cli-guide.md#inspect-supported-input-formats) explains how
to use that output for local directory discovery and when integrations should
probe the HTTP `/capabilities` contract instead.

`npm run check` is the same full verification gate used by CI: it runs the
tests and build, then exercises the local HTTP API, packaged CLI artifact, and
evaluation fixtures before a change is ready to publish.
The packaged smoke check also keeps `quorum help --help` identical to the
top-level `quorum --help` output for wrappers that append help flags.
It also verifies that the packaged reviewer queue can scope its JSON handoff to
pending answers with `--queue-status pending`, keeping queue workers from
receiving already reviewed or no-claim answers.

For agent integrations, run the local HTTP service and use its discovery
contract before sending verification requests:

```bash
npm run dev -- serve --port 3000
curl http://127.0.0.1:3000/health
curl http://127.0.0.1:3000/openapi.json
curl -X POST http://127.0.0.1:3000/verify \
  -H 'content-type: application/json' \
  -d '{"answer":"Employees receive 12 weeks of paid parental leave.","sources":[{"sourcePath":"hr-policy.md","content":"Employees receive 12 weeks of paid parental leave."}]}'
```

Integration clients can bootstrap from `GET /capabilities` before submitting
work: the response advertises supported answer/source extensions, JSON content
types, binary encodings, request limits, queue statuses, and artifact choices.
The advertised answer and source extension arrays are sorted, so discovery
clients can compare capability snapshots deterministically across runs.
Cache that response with its `ETag`, and use `/openapi.json` for request
schemas; the [API integration guide](docs/api-integration.md#bootstrap-an-integration)
now includes a copy-paste discovery example.

HTTP responses include a request correlation ID, and `/openapi.json` is the
machine-readable source of truth for request and response schemas. The service
also exposes `/verify-batch`, `/import-review`, `/review-queue`,
`/extract-claims`, and `/evaluate`; run `npm run dev -- serve --help` for the
full endpoint list and local configuration options.

`npm run check` is the full local release gate: it runs tests and the TypeScript
build, then smoke-checks the HTTP API and packaged CLI before enforcing the
checked-in evaluation score and mismatch thresholds.

See [docs/roadmap.md](docs/roadmap.md) for the working roadmap and
[docs/api-deployment.md](docs/api-deployment.md) for deployment boundaries.
