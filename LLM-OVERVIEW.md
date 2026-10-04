# LLM-OVERVIEW — atlas-coder
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Atlas Coder is a cost-optimized, systematic programming assistant and code manipulation CLI implemented in Python (>=3.11). Built around DSPy (`dspy-ai>=2.6.27`), it performs structured bug fixing, code generation, codebase quality/security analysis, refactoring, and multi-step progressive code synthesis. The project is designed to operate under strict token and budget constraints (<$1/day) by pairing Gemini 2.0 Flash Lite via OpenRouter with local fallbacks via Ollama. It is tracked as a development lifecycle service in `homelab.yaml` (`homelab.project/v1`).

## Machine & Host Ownership
There is no multi-host information available; `homelab.yaml` reports the production host and manager as `unknown` with lifecycle set to `development` and monitoring on `standby`.

## What is actually built
- **Package Configuration & Tooling (`pyproject.toml`)**:
  - Package `atlas-coder` (v1.0.0) targeting Python >=3.11 with setuptools backend.
  - Core runtime dependencies: `dspy-ai>=2.6.27`, `click>=8.0.0`, `rich>=13.7.1`, `pydantic>=2.11.7`, `python-dotenv>=1.1.1`.
  - Development and documentation extras: `black>=23.0.0`, `ruff>=0.1.0`, `pytest>=7.0.0`, `pytest-cov>=4.0.0`, `mypy>=1.0.0`, `pre-commit>=3.0.0`, `mkdocs>=1.5.0`, `mkdocs-material>=9.0.0`.
- **Primary CLI Architecture (`atlas_coder/`)**:
  - `atlas_coder.cli.main`: Click-based command dispatcher structured with Rich console formatting, wired as the `atlas-coder` entry point.
  - Subpackages: `atlas_coder.core` (core execution primitives), `atlas_coder.cli` (command implementations including `status`, `generate`, `fix-bug`, `analyze`), `atlas_coder.dspy` (DSPy modules and signatures), `atlas_coder.integrations` (external LLM APIs and local model clients), `atlas_coder.advanced` (complex task handling), and `atlas_coder.utils` (formatting, file, and system helpers).
- **DSPy Core Framework (`dspy_core/`)**:
  - `engine.py`: Core inference engine lifecycle (`get_engine`, `initialize_engine`).
  - `optimization.py`: Token tracking and daily budget enforcement (`get_cost_tracker`, `get_token_optimizer`).
  - `model_strategy.py`: Model routing (`get_model_strategy`) between cloud APIs (OpenRouter / Gemini) and local Ollama instances.
  - `agentic.py`: Autonomous execution supervisor (`get_agentic_manager`).
  - `progressive_execution.py`: Multi-tier progressive task execution manager (`get_progressive_executor`, `ExecutionLevel`).
  - `claude_code_parity.py` & `modules.py`: Specialized DSPy Signatures and Chain-of-Thought / Predict modules designed for code analysis and generation parity.
  - `bootstrap.py` & `cache.py`: Feature bootstrapping, module self-improvement (`self_improve`), and prompt caching logic.
- **Autonomous & Reactive Infrastructure**:
  - `watcher.py`: Background filesystem watcher monitoring `~/Atlas/last_error.log` for mtime updates, forwarding raw stack traces via stdin subprocess pipes to `main.py`.
  - `generated_intelligence/`: Auxiliary heuristic and synthesis components (`adaptivelearner.py`, `advancedpatternrecognizer.py`, `intelligenceorchestrator.py`, `intelligentoptimizer.py`, `rapidprocessor.py`, `semanticanalyzer.py`).
- **Maintenance & Migration Scripts**:
  - `upgrade_dspy3.py`: Migration harness to validate dependencies, feature flags, and backward compatibility for DSPy 3.0 upgrades.
  - `setup_professional_structure.py`: Setup script automating developer linting, testing, and toolchain installation.
- **Verification & Documentation**:
  - Test suites in `tests/` covering unit and integration testing (`test_cli.py`, `test_engine.py`, `conftest.py`).
  - MkDocs documentation suite under `docs/` (`architecture.md`, `contributing.md`, `getting-started.md`, `usage.md`, `workflows.md`).
  - Service contract: `homelab.yaml` defining schema version `homelab.project/v1`, pointing to event sink `homelab-api:/observations` and broker consumer `atlas-coder`.

## Canonical entry points
- `atlas-coder`: Standard CLI console script defined in `pyproject.toml` pointing to `atlas_coder.cli.main:main` (e.g., `atlas-coder status`, `atlas-coder generate`, `atlas-coder fix-bug`).
- `python atlas_dspy_v6.py`: Advanced CLI providing progressive complexity execution, hybrid model strategy, and self-improvement loops.
- `python atlas_dspy.py`: Direct DSPy CLI interface exposing `bug_fix`, `generate`, `analyze`, `project`, and `refactor` workflows.
- `python watcher.py`: Error log observer reading `~/Atlas/last_error.log` and piping tracebacks to `main.py`.
- `python main.py`: Piped standard input entry point for direct script and error ingestion.
- `python -m pytest`: Runs the test suite in `tests/`.
- `python upgrade_dspy3.py --validate-features`: Checks DSPy 3.0 environment compatibility.
