# kagent-adk-cot

BYO harness image for [kagent](https://github.com/kagent-dev/kagent) that exposes
the model's internal monologue (reasoning summary) as `genai.Part{Thought: true}`
parts, instead of only reporting token counters.

Base: upstream v1.0.2 (`go/adk/pkg/models/openai_responses.go`) + 2 patches:

- `patches/0001-...`: request `reasoning:{effort:X, summary:"auto"}` + parse
  `reasoning` items / `response.reasoning_summary_text.delta` into Thought parts.
- `patches/0002-...`: unit tests (streaming + non-streaming + config).

Builds `ghcr.io/ikhwanperwira/golang-adk:cot-1` (linux/arm64) via GitHub Actions.
Use with a `Harness` CR (`spec.byo: {}`, `workload.image: <image>@<sha256>`,
`workload.command: ["/app"]`).
