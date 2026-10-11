# LLM-OVERVIEW — atlas-coder
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

Atlas Coder is a **DSPy-powered systematic programming assistant** — a Python CLI tool that uses large language models (primarily Gemini 2.0 Flash Lite via OpenRouter, with Ollama local fallback) to fix bugs, generate code, analyze codebases, and orchestrate multi-step development workflows. The project targets a **sub-$1/day operating budget** through cost-optimized model selection and token budgeting.

- **Language**: Python 3.11+ (pyproject.toml `requires-python = ">=3.11"`)
- **License**: MIT
- **Package version**: 1.0.0 (pyproject.toml)
- **Build system**: setuptools with `atlas_coder` as the sole packaged module
- **CLI entry point**: `atlas-coder` → `atlas_coder.cli.main:main` (pyproject.toml `[project.scripts]`)
- **Documentation**: mkdocs with Material theme (`mkdocs.yml`, `docs/` directory)
- **Homelab classification**: `kind: service`, `lifecycle: development`, monitoring state `standby` (homelab.yaml)

## Machine & Host Ownership

No multi-host information is available. The homelab.yaml declares `production.host: unknown` and `managed_by: unknown`; the status probe is disabled. This repo runs on a single development machine with no production deployment configured.

## What is actually built

### Core Engine (`dspy_core/`)

The `dspy_core` package is the operational heart of Atlas Coder. It is **not** included in the setuptools `packages` list (only `atlas_coder` is packaged), meaning it is used as a top-level importable directory rather than an installed subpackage.

| Module | Purpose (inferred from imports in `atlas_dspy.py` and `atlas_dspy_v6.py`) |
|---|---|
| `engine.py` | `get_engine()`, `initialize_engine()` — DSPy LM engine lifecycle and configuration |
| `workflows.py` | `get_orchestrator()` — workflow orchestration for bug_fix, generate, analyze, project, refactor |
| `model_strategy.py` | `get_model_strategy()` — smart model selection based on task complexity and cost |
| `optimization.py` | `get_cost_tracker()`, `get_token_optimizer()` — real-time cost tracking, daily budget enforcement, token optimization |
| `agentic.py` | `get_agentic_manager()` — agentic operation mode (v6 feature) |
| `bootstrap.py` | `bootstrap_new_feature()`, `self_improve()` — self-bootstrapping and self-improvement routines |
| `cache.py` | Response caching layer (imported by engine/workflows) |
| `claude_code_parity.py` | Parity layer for Claude Code-compatible behavior |
| `community.py` | Community/shared module registry |
| `modules.py` | DSPy module definitions (signatures, predictors) |

### CLI Package (`atlas_coder/`)

The installable package with subpackages: `advanced`, `cli`, `core`, `dspy`, `integrations`, `utils`. The `cli` subpackage contains the `main` module that registers the `atlas-coder` console script. Subpackage contents are not visible in the provided tree beyond directory names.

### Generated Intelligence Subsystem (`generated_intelligence/`)

A separate top-level package with six modules that appear to form a self-analysis and pattern-recognition pipeline:

- `adaptivelearner.py` — adaptive learning from past operations
- `advancedpatternrecognizer.py` — code pattern recognition
- `intelligenceorchestrator.py` — orchestrates the intelligence pipeline
- `intelligentoptimizer.py` — optimization intelligence
- `rapidprocessor.py` — fast-path processing
- `semanticanalyzer.py` — semantic code analysis

This subsystem is referenced by `examples/self_analysis_demo.py` and `examples/self_analysis_pure.py`, and by `advanced_self_analysis_report.json` at the repo root.

### Root-Level Scripts

| Script | Role |
|---|---|
| `atlas_dspy.py` | Primary CLI entry (imports `dspy_core.engine`, `dspy_core.workflows`). Supports: `fix-bug`, `generate`, `analyze`, `project`, `refactor` |
| `atlas_dspy_v6.py` | Extended CLI adding progressive execution, hybrid models, agentic operation, cost tracking, token optimization, self-improvement. Imports `dspy_core.progressive_execution` (not visible in tree but referenced) |
| `main.py` | Referenced by `watcher.py` as the Atlas Coder executable path (`~/atlas-coder/main.py`) |
| `watcher.py` | File-system watcher that monitors `~/Atlas/last_error.log` for new tracebacks and pipes them to `main.py` via stdin |
| `setup_professional_structure.py` | Bootstraps dev tooling (black, ruff, pytest, mypy, pre-commit) with `--create-all --setup-tools` flags |
| `upgrade_dspy3.py` | Migration script for DSPy 2.6.x → 3.0 with feature detection, config backup, and compatibility validation |
| `test_buggy_code.py` | Intentional-bug demo file (division by zero, off-by-one, None handling) for testing `fix-bug` workflow |

### Examples (`examples/`)

Eight example modules demonstrating usage patterns: `basic_usage.py`, `advanced_workflows.py`, `ai_integration.py`, `real_usage_demo.py`, `self_analysis_demo.py`, `self_analysis_pure.py`, `v6_demo.py`, and `fastapi_complete/` (a complete FastAPI example app).

### Tests (`tests/`)

- `tests/unit/` — unit tests (contents not visible)
- `tests/integration/` — integration tests (contents not visible)
- `tests/conftest.py` — shared fixtures
- `tests/test_cli.py` — CLI command tests
- `tests/test_engine.py` — engine tests

### Documentation (`docs/`)

mkdocs-powered docs with: `index.md`, `getting-started.md`, `architecture.md`, `usage.md`, `workflows.md`, `contributing.md`. Built via `mkdocs.yml` with Material theme.

### Configuration Files

| File | Purpose |
|---|---|
| `pyproject.toml` | Package metadata, dependencies, tool config (black line-length 88, ruff rules E/W/F/I/B/C4/UP) |
| `requirements.txt` | Runtime dependencies |
| `requirements-dev.txt` | Dev dependencies |
| `homelab.yaml` | Homelab project contract (schema `homelab.project/v1`) |
| `MANIFEST.in` | Source distribution manifest |
| `init.sh` / `setup.sh` | Shell bootstrap scripts |
| `bootstrap.tar.gz` | Pre-packaged bootstrap archive |

### Dependencies (from pyproject.toml)

**Runtime**: `dspy-ai>=2.6.27`, `click>=8.0.0`, `rich>=13.7.1`, `pydantic>=2.11.7`, `python-dotenv>=1.1.1`

**Dev**: `black>=23.0.0`, `ruff>=0.1.0`, `pytest>=7.0.0`, `pytest-cov>=4.0.0`, `mypy>=1.0.0`, `pre-commit>=3.0.0`

**Docs**: `mkdocs>=1.5.0`, `mkdocs-material>=9.0.0`

## Canonical entry points

1. **Installed CLI**: `atlas-coder <command>` → `atlas_coder.cli.main:main` (after `pip install -e .`)
2. **Direct script (v1)**: `python atlas_dspy.py <command>` — imports `dspy_core.engine` + `dspy_core.workflows`
3. **Direct script (v6)**: `python atlas_dspy_v6.py <command>` — adds progressive execution, agentic mode, cost tracking, self-improvement
4. **Watcher mode**: `python watcher.py` — monitors `~/Atlas/last_error.log`, pipes tracebacks to `main.py`
5. **Self-analysis**: `python examples/self_analysis_demo.py` or `self_analysis_pure.py` — exercises `generated_intelligence/` pipeline
6. **Tests**: `python3 -m pytest` (unit + integration)
7. **Docs build**: `mkdocs build` (from repo root with `mkdocs.yml`)
8. **Setup**: `python setup_professional_structure.py --create-all --setup-tools` or `bash setup.sh` / `bash init.sh`
9. **DSPy 3.0 upgrade**: `python upgrade_dspy3.py --validate-features --backup-config`

### CLI Commands (from `atlas_dspy.py` and README)

- `atlas-coder fix-bug <file> --error "<msg>"` — systematic bug fixing
- `atlas-coder generate "<description>"` — code generation from requirements
- `atlas-coder analyze <path> --focus <area>` — code quality/security analysis
- `atlas-coder project "<description>"` — complete project scaffolding
- `atlas-coder refactor <file> --goal "<goal>"` — code refactoring
- `atlas-coder status` — engine/model status check

### v6-Only Commands (from `atlas_dspy_v6.py`)

- Progressive complexity execution (`ExecutionLevel` enum)
- Hybrid model routing (`get_model_strategy`)
- Agentic operation mode (`get_agentic_manager`)
- Cost tracking and budget enforcement (`get_cost_tracker`)
- Token optimization (`get_token_optimizer`)
- Self-improvement (`self_improve` from `dspy_core.bootstrap`)

### Key Architectural Notes

- **Dual CLI paths**: The packaged `atlas_coder.cli.main` and the root-level `atlas_dspy.py`/`atlas_dspy_v6.py` scripts are parallel entry points. The root scripts import directly from `dspy_core` (top-level package), while the packaged CLI presumably wraps the same functionality. The `dspy_core` package is **not** in setuptools `packages`, so it relies on the repo root being on `sys.path`.
- **Cost optimization is a first-class concern**: model strategy, token optimization, and cost tracking are dedicated modules, not afterthoughts. The $1/day budget is enforced at runtime.
- **Self-improvement loop**: `bootstrap.py` provides `self_improve()` and `bootstrap_new_feature()`, and `generated_intelligence/` provides the analysis pipeline. The `advanced_self_analysis_report.json` at the repo root is output from this pipeline.
- **Watcher integration**: `watcher.py` creates a feedback loop — it watches an error log and automatically sends tracebacks to Atlas Coder for fixing, enabling autonomous error correction.
- **No database**: No ORM, no database models, no migrations. State is managed through JSON files, DSPy's internal caching (`cache.py`), and the homelab.yaml contract.
- **No web framework in core**: The `examples/fastapi_complete/` directory contains a FastAPI example, but the core CLI does not depend on FastAPI. The homelab.yaml `kind: service` classification is aspirational — no production service is deployed.

<!-- janitor:brief-provenance
{"body_sha256": "7ec5d22187c049ce5308c8cc1ca9bd35eef8c109d6bddcefed97015fba61bc28", "default_branch": "main", "generated_at": "2026-10-04T12:02:43+00:00", "input_dirty": false, "input_hashes": {"LLM-OVERVIEW.md": "c0ac610137c39b0c1ec0e3a94139b9124e707214c4c122bf42acccb4ea3a5520", "README.md": "1c4c8032c324a87488b1da16011a8dba23f40e3c0a8dbd1fcc991380a6a92cd1", "atlas_dspy.py": "a10b00cd2a58d40f1c270247ef0309a7e143f050c6115677b1bf156c751c37e1", "atlas_dspy_v6.py": "7dae39f90417b80a528d9267c4c623450eccfed70ac267dd3fc81edd42a10373", "homelab.yaml": "22a71db78f27868d4069235a976a99c2638c4ae834fc5f1046e3ca70e02bf743", "pyproject.toml": "3c2ab174acdeded308031b9783c7c2c7ca218f42e181fbd87f6ae803d97ccc7d", "setup_professional_structure.py": "1c0360c8f28a741a5ec98400eda6c41a0a48ab31b618f3ec05cbcfec98cf7937", "test_buggy_code.py": "2a33ca797eb867d9d976d4a7e46c9508aaed359175981b31efc249254b6aa63d", "upgrade_dspy3.py": "8c43e5c3941021acb6321786e02ade6116eaf4d179927503987b7a5a37456695", "watcher.py": "b9d7634154a87bfb28b13664ed75acaf99ed38516dcaeda11ac8bb6ee92fde05"}, "lifecycle": "archived", "observed_default_branch_sha": "647311225cf1e7a56241bfd7f4ea35b0b95c15a5", "origin_repository": "Khamel83/atlas-coder", "prompt_sha256": "7b41163d0e7dd5094a3a2d3726ae6a1cfb457490cb4f45a568c8860007ee7fe6", "repository": "Khamel83/atlas-coder", "repository_id": "R_kgDOPPGzrQ", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T12:01:35+00:00", "source_sha": "5af662a150e9ac7733b27cd28b2cb2e3bf8483d1", "source_status": "local_commit", "visibility": "public"}
-->
