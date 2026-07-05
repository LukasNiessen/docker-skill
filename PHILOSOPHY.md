# Philosophy

DockerShark is built around one idea: telling an LLM what a good Dockerfile looks like is less effective than telling it how Dockerfiles fail.

## Failure-Mode-First Architecture

The core workflow is:

1. Capture context.
2. Diagnose image failure modes.
3. Load only relevant references.
4. Propose fixes with risk controls.
5. Generate artifacts.
6. Validate before finalizing.
7. Return assumptions, tradeoffs, tests, and rollback notes.

The model diagnoses before it generates. That prevents common "works locally" images from becoming production liabilities.

## Why Docker Needs This

Dockerfiles are short enough that LLMs seem confident, but image risk hides in details:

- build layers preserve secrets even after later deletion
- root runtime defaults are easy to overlook
- `latest` tags and broad base images drift silently
- cache and context mistakes leak files or poison builds
- language package managers have different deterministic install modes
- image supply-chain claims are hollow without scan, SBOM, signature, or provenance evidence

## Token Efficiency

`SKILL.md` stays small and procedural. Detailed content lives in references selected by failure mode and conditional signals. A Go static binary task should not load Node, Python, Java, .NET, Compose, and registry guidance unless those signals are present.

## Conditional Reference Retrieval

DockerShark uses CRR for:

- runtime/language families
- image family decisions
- BuildKit/buildx features
- Compose build settings
- registry and supply-chain controls

CRR keeps common Dockerfile reviews lean while preserving depth when the task needs it.

## LLM-Aware Guardrails

Every failure-mode reference includes an LLM mistake checklist. The skill names the mistakes models make, not just the correct pattern. Examples include using `ARG` for secrets, deleting credentials in later layers, running as root, choosing Alpine blindly, omitting `.dockerignore`, and claiming supply-chain security without evidence.

## Output Contracts

Every DockerShark response should include:

- assumptions and Docker/BuildKit version floor
- selected failure modes
- remediation and tradeoffs
- validation plan
- rollback or recovery notes

This makes image recommendations auditable before they reach production.

## Content Inclusion Rules

Add content when it prevents a concrete failure mode, captures non-obvious runtime behavior, or improves validation. Exclude generic Docker tutorial content, broad prose without a decision signal, and language deep dives that belong in project docs.
