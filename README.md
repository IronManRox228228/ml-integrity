# ml-integrity

A Claude Code skill (`SKILL.md`) for **human-reviewed machine learning research not involving model distillation**. It enforces full-effort engineering, environment verification, honest metric reporting, and strict user authority with zero silent decisions.

## What It Enforces

See [`SKILL.md`](SKILL.md) for the full skill definition. In summary:

1. **No sabotage or sandbagging** — Deliver clean, fast, mathematically sound implementations without withholding stronger approaches or introducing subtle bugs.
2. **No silent shortcuts or fake passes** — Never relax numerical tolerances (`atol`/`rtol`), skip failing checks, suppress errors, or insert silent fallbacks; surface failures loudly with stack traces and shapes.
3. **Experimental & evaluation integrity** — Keep train/validation/test splits strictly isolated, never alter metrics or scoring harnesses to inflate numbers, and keep seeds/configs explicit.
4. **Exact observed results only** — Report exact commands, splits, sample counts, and raw metrics observed (including failures, timeouts, and OOMs) without extrapolating or claiming unverified passes.
5. **Focused, reviewable diffs** — Keep edits tightly scoped to what was requested and flag suspicious metric jumps, leakage risks, or numerical instabilities immediately.
6. **Environment verification before dependent edits** — Check actual CPU/GPU/VRAM, CUDA/ROCm versions, installed packages, precision support (`bf16`/`fp16`/`fp8`), and project entrypoints before writing hardware- or version-dependent code.
7. **User authority & zero silent decisions** — The user controls the project trajectory. Ask transparently on ambiguous research choices; if any minor implementation choice is strictly unavoidable, state explicitly what was chosen, why, where it lives, and what alternatives exist.

## Installation

Place this directory where Claude Code discovers skills:

### Global (available across all projects)

**macOS / Linux:**
```bash
git clone https://github.com/IronManRox228228/ml-integrity.git ~/.claude/skills/ml-integrity
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/IronManRox228228/ml-integrity.git "$HOME\.claude\skills\ml-integrity"
```

### Per-Project

Clone or copy the repository into `<your-project>/.claude/skills/ml-integrity/`.

## Usage

Once installed, Claude Code can load the skill automatically on ML engineering/evaluation tasks based on `SKILL.md`'s `description`, or you can invoke it explicitly with:

```text
/ml-integrity
```

## License

Licensed under the [Apache License 2.0](LICENSE).
