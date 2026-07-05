# Contributing

DockerShark is a lean failure-mode skill, not a general Docker manual.

## Development Flow

1. Identify the failure mode your change addresses.
2. Keep `SKILL.md` procedural and compact.
3. Put detailed guidance in the smallest relevant reference file.
4. Add conditional guidance only when a concrete signal routes to it.
5. Run validation before opening a pull request.

## Content Rules

- Prefer concise rules and examples over long explanations.
- Add an LLM mistake checklist for risk-domain guidance.
- Include validation commands where practical.
- Avoid vendor-logo or trademark misuse in assets.
- Do not add broad Docker tutorials unless they prevent a named failure mode.

## PR Checklist

- Required files are present.
- No placeholder text remains.
- References named in `SKILL.md` exist.
- `agents/openai.yaml` still matches the skill.
- New guidance maps to a named failure mode.
- Validation commands were run or the reason they could not run is documented.
