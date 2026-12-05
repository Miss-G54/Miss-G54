### Hi, I'm Gema (`Miss-G54`)

Systems architect & security toolmaker focused on keeping local AI runtimes verifiable, self-contained, and token-efficient.

#### Focus areas
- **Local AI supply-chain security** — zero-execution static inspection for `GGUF` / `Safetensors` weights, Jinja2 `chat_template` AST auditing, zero-egress behavioral canary sandboxes, weight/logit fingerprinting, and SPDX 3.0.1 AI Model SBOMs.
- **AST-first context slicing** — give coding agents the exact interfaces and target symbols they need without flooding context windows.
- **Verification & hygiene** — automated static guards, property-based Hypothesis fuzzing, strict test harnesses, and leak-free delivery pipelines.

#### Open-Source Projects
- [`gguf-supply-chain-shield`](https://github.com/Miss-G54/gguf-supply-chain-shield) [![CI](https://github.com/Miss-G54/gguf-supply-chain-shield/actions/workflows/ci.yml/badge.svg)](https://github.com/Miss-G54/gguf-supply-chain-shield/actions/workflows/ci.yml) — three-layer, single-dependency (`jinja2`) security scanner (`v0.2.7`) with opt-in Hugging Face LFS SHA-256 verification, `gguf-shield lockfile` (`SHA256SUMS`/JSON), zero-egress Docker Aquarium canary probe, `T=0` logit fingerprinter, and SPDX 3.0.1 AI Model SBOM + SARIF 2.1.0 generator (`MIT` code + `CC0-1.0` open provenance dataset).
- [`agent-shell-guard`](https://github.com/Miss-G54/agent-shell-guard) [![CI](https://github.com/Miss-G54/agent-shell-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/Miss-G54/agent-shell-guard/actions/workflows/ci.yml) — zero-dependency deterministic shell command guard (`v0.3.0`, 10 built-in rules) with `PreToolUse` JSON hook mode (Claude Code / generic), recursive `sh -c`/`<<<`/`$(...)`/`<(...)` unwrapping, `git -C` & inline `python -c`/`node -e` checks, SARIF 2.1.0 audit output, and executable `PATH` shim generator (`MIT`).
- [`ast-context-slicer`](https://github.com/Miss-G54/ast-context-slicer) [![CI](https://github.com/Miss-G54/ast-context-slicer/actions/workflows/ci.yml/badge.svg)](https://github.com/Miss-G54/ast-context-slicer/actions/workflows/ci.yml) — zero-dependency Python AST & multi-language outline slicer (`v0.4.0`) with `AnnAssign` table compaction, `--symbols` index, `--only-matching` directory filtering, comment/string-aware multi-line target extraction across Python, TS/JS, Kotlin, Rust, and Go (`MIT`).

#### Reach out
- Email: `gemas54@keemail.me`
