# NNE (مِعمار المشاريع)

An experiment from 25 November 2026. It reads a public GitHub repository, has Gemini describe its architecture, and then has Gemini generate a rewritten version of the project on a chosen stack.

It was a single AI Studio session, pushed once and never continued. It is not maintained. It is kept as a reference, not developed further, and is now archived, so the history and files stay readable.

## What it did

- Fetched a repository's file tree through the GitHub API, ranked files by a fixed priority (README, manifests, entrypoints, then source), fetched the top 18, and truncated each at 14,000 characters with the cut marked in the text.
- Sent those files to Gemini (`POST /api/analyze`) and got back a schema-forced JSON report: summary, architecture pattern, pipeline steps, tech stack, key components, strengths, risks, and required environment variables.
- Generated a rewritten project (`POST /api/rebuild`) for one of four target stacks, exported it as a zip, and offered a per-file "refine" call on top.

## What was carried forward

The project is not in use. Three ideas from it are being carried into a later, separate project:

1. An input budget with a visible truncation flag: rank what to read, cap the volume, and mark anything that was cut.
2. A finding anchored to a file: the `keyComponents[{filePath, responsibility, criticalFunctions}]` field, which ties a claim to a location instead of leaving it in prose.
3. An environment-variable finding type: `envVariables[{key, purpose, required}]`, which a deterministic rule can produce instead of a model.

## State

No tests, no strict TypeScript, and `npm install` does not resolve as committed (the lockfile is bun's). The code is kept as it was left, not as a base to build on.

Licence: MIT, see `LICENSE`. The bundled catalogue snapshot derives from another MIT project; see `NOTICE`.
