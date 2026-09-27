<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=ea69bee7102f872b81ae5fac70605d9bcfcf3ed4c93f6138bce4ddddd6ee8a2c managed=f8c894d8968704f76222d7dc4cc1f259daed528ec5a944f0cb8e2d2e03cd906a -->
# LLM-OVERVIEW — atlas-coder
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`atlas-coder` is a Python package and CLI providing a systematic programming assistant powered by Stanford's DSPy framework (`dspy-ai`). It implements declarative modules and workflows for automated bug fixing, code generation, refactoring, codebase analysis, and project scaffolding. It is designed around cost-optimized execution, enforcing daily budget constraints ($1.00/day default) by routing tasks between OpenRouter cloud models (defaulting to Gemini 2.0 Flash Lite for cost efficiency and Gemini 2.0 Flash Exp for quality-focused tasks) and local Ollama instances (e.g., Llama 3.2).

## Machine & Host Ownership
From `homelab.yaml`:
- **Project Name / ID**: `Atlas Coder` / `atlas-coder`
- **Owner**: `homelab`
- **Service Kind**: `service`
- **Lifecycle**: `development`
- **Monitoring State**: `standby`
- **Runtime Environment**: Host is `unknown`, managed by `unknown`, process unit `atlas-coder`. No active or live production deployment is indicated in repository evidence.
- **Health & Observability**: Health source is `homelab-api` (no health checks configured); event sink points to `homelab-api:/observations` under a sanitized evidence policy.
- **Repository Remote**: `https://github.com/Khamel83/atlas-coder`

## What is actually built
- **Core Package (`atlas_coder`)**:
  - `atlas_coder.core.engine.AtlasCoderEngine`: Manages DSPy model routing, token pricing tables, and budget enforcement via `CostTracker` (persisting state to `./dspy_cache/cost_log.json`).
  - `atlas_coder.core.workflows.WorkflowOrchestrator`: Orchestrates operations across code generation, bug fixing, project creation, and analysis.
  - `atlas_coder.core.signatures` and `atlas_coder.core.modules`: Declarative DSPy signatures and modular components.
  - `atlas_coder.advanced`: Specialized DSPy extensions including `meta_learning.py` (`SelfImprovingOptimizer`), `meta_programming.py` (`DSPyModuleGenerator`), and `reasoning.py` (`MultiHopReasoner`, `AdaptiveProblemSolver`, `IntelligentCacher`).
  - `atlas_coder.cli.main`: Click- and Rich-based CLI interface handling parameters, execution levels (`quick`, `detailed`, `premium`), and `--yolo` execution mode.
- **Secondary / Legacy Modules (`dspy_core`)**:
  - Parallel DSPy module structure containing signatures, caching, model strategy, progressive execution, agentic execution, and Claude Code parity routines.
  - Standalone execution scripts: `atlas_dspy.py`, `atlas_dspy_v6.py`, `setup_professional_structure.py`, and `upgrade_dspy3.py`.
- **Configuration & Storage**:
  - `.atlas-config.yaml`: Central configuration controlling model strategy (`cost-optimal`, `quality-optimal`, `local-only`), daily budget, OpenRouter/Ollama provider endpoints, cache TTL and size, git auto-commit/patch options, and logging.
  - Caching directory default: `./dspy_cache`.
- **Quality Assurance & CI**:
  - Package metadata configured in `pyproject.toml` (targeting Python `>=3.11`).
  - Linting, formatting, and typing configured for `black`, `ruff`, and `mypy`.
  - Test suites in `tests/` driven by `pytest`.
  - CI workflow defined in `.github/workflows/ci.yml` matrix-testing Python 3.9, 3.10, and 3.11.
  - Documentation generated via MkDocs Material (`mkdocs.yml`, `docs/`).

## Canonical entry points
- **CLI Commands (`atlas-coder`)**:
  - `atlas-coder status`: Displays engine state, active model, budget consumption, and call counts.
  - `atlas-coder generate "<requirements>" [--level quick|detailed|premium] [--language <lang>]`: Generates code according to requirements.
  - `atlas-coder fix-bug <code_file> [--error "<msg>"] [--level quick|detailed|premium]`: Diagnoses and fixes bugs in target code.
  - `atlas-coder analyze <target> [--focus security|performance|style|all] [--level quick|detailed|premium]`: Audits code quality and security.
  - `atlas-coder refactor <target> [--level quick|detailed|premium]`: Proposes code refactorings.
  - `atlas-coder project "<description>" [--level quick|detailed|premium]`: Generates structured multi-file projects.
  - `atlas-coder cost-report`: Displays cumulative cost metrics and daily budget status.
  - `atlas-coder version`: Displays installed version (`1.0.0`).
- **Alternative Script CLIs**:
  - `python atlas_dspy_v6.py` and `python atlas_dspy.py`
- **Python API**:
  - `from atlas_coder import AtlasCoder, AtlasCoderEngine, WorkflowOrchestrator`
- **Testing & Tooling**:
  - Run test suite: `pytest tests/`
  - Code quality checks: `black --check .`, `ruff check .`, `mypy atlas_coder/`
  - Documentation server: `mkdocs serve`
<!-- janitor:end:overview -->
