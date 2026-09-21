# LLM-OVERVIEW — atlas-coder
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Atlas Coder is a systematic programming assistant and autonomous software development engine built on DSPy (`>=2.6.27`, with migration pathways toward DSPy 3.0). It provides automated bug fixing, structured code generation, codebase refactoring, and progressive project scaffolding. The architecture is engineered around strict cost bounds targeting under $1/day via token optimization, tiered model selection leveraging Gemini 2.0 Flash Lite ($0.075/1M tokens) through OpenRouter, and zero-cost local fallback via Ollama. It is tracked as a `homelab.project/v1` service in the development lifecycle phase.

## Machine & Host Ownership
No multi-host deployment information is available; `homelab.yaml` records production host as `unknown`, managed_by as `unknown`, runtime unit as `atlas-coder` in standby monitoring, and the live status probe is disabled.

## What is actually built
The repository contains a packaged Python application (`atlas_coder`), a DSPy execution and orchestration kernel (`dspy_core`), specialized autonomous reasoning modules (`generated_intelligence`), background watchers, and verification harnesses:

- **Packaging & Project Specifications (`pyproject.toml`, `homelab.yaml`):**
  - Standard package `atlas-coder` (v1.0.0), targeting Python `>=3.11`.
  - Core dependencies: `dspy-ai>=2.6.27`, `click>=8.0.0`, `rich>=13.7.1`, `pydantic>=2.11.7`, `python-dotenv>=1.1.1`.
  - Development and documentation tooling: `black>=23.0.0`, `ruff>=0.1.0`, `pytest>=7.0.0`, `pytest-cov>=4.0.0`, `mypy>=1.0.0`, `pre-commit>=3.0.0`, `mkdocs>=1.5.0`, `mkdocs-material>=9.0.0`.
  - Homelab Service Contract (`homelab.yaml`): Service ID `atlas-coder`, lifecycle `development`, monitoring state `standby`, pointing to observability event sink `homelab-api:/observations` with sanitized evidence policy.
- **Main Package Core (`atlas_coder/`):**
  - `atlas_coder.cli.main`: Click- and Rich-based CLI application providing interactive developer commands.
  - Submodules: `atlas_coder.core` (core abstractions and engine primitives), `atlas_coder.dspy` (DSPy module integration and signatures), `atlas_coder.advanced` (progressive execution logic), `atlas_coder.integrations` (OpenRouter API and Ollama model providers), and `atlas_coder.utils` (utilities and configuration helpers).
- **DSPy Core Engine (`dspy_core/`):**
  - `engine.py`: Engine lifecycle initialization and state registry (`get_engine`, `initialize_engine`).
  - `model_strategy.py`: Provider management and dynamic fallback switching between OpenRouter (Gemini 2.0 Flash Lite) and local Ollama (`get_model_strategy`).
  - `optimization.py`: Token tracking (`get_token_optimizer`) and cost-budget enforcement (`get_cost_tracker`) maintaining the $1/day spending ceiling.
  - `progressive_execution.py`: Dynamic complexity scaling adjusting execution tiers (`ExecutionLevel`) to task difficulty.
  - `agentic.py`: Autonomous execution manager (`get_agentic_manager`) coordinating multi-step programming agents.
  - `bootstrap.py`: Self-improvement and automated capability bootstrapping (`bootstrap_new_feature`, `self_improve`).
  - `claude_code_parity.py`, `cache.py`, `community.py`, `modules.py`: Prompt caching, community workflows, Claude Code benchmark alignment, and custom DSPy signatures.
- **Generated Intelligence Layer (`generated_intelligence/`):**
  - Specialized reasoning modules: `adaptivelearner.py` (runtime adaptation), `advancedpatternrecognizer.py` (code structural pattern recognition), `intelligenceorchestrator.py` (agent cross-coordination), `intelligentoptimizer.py` (performance and token tuning), `rapidprocessor.py` (low-latency execution), and `semanticanalyzer.py` (semantic code graph analysis).
- **Daemons & Automation Tooling:**
  - `watcher.py`: Background error monitoring daemon observing `~/Atlas/last_error.log` for file modification and piping captured error traces into `main.py` for automated repair.
  - `upgrade_dspy3.py`: Validation and migration script verifying compatibility between DSPy 2.6.x and DSPy 3.0 (`upgrade_to_dspy3`).
  - `setup_professional_structure.py`: Setup automation generating standardized directory structure, linting rules, and tooling configs.
  - `test_buggy_code.py`: Synthetic test fixture with intentional faults (zero division, off-by-one list traversal, null reference) validating the automated fix pipeline.
  - `tests/`: Unit and integration test suites (`test_cli.py`, `test_engine.py`, `conftest.py`).
  - `examples/`: Reference implementations including `fastapi_complete`, `advanced_workflows.py`, `real_usage_demo.py`, and self-analysis workflows.

## Canonical entry points
- **Console Script:** `atlas-coder` (registered via `project.scripts` pointing to `atlas_coder.cli.main:main`), supporting commands:
  - `atlas-coder status`: System and cost status report.
  - `atlas-coder generate <prompt>`: Spec-driven code generation.
  - `atlas-coder fix-bug <file> --error <msg>`: Automated error diagnosis and bug fixing.
  - `atlas-coder analyze <path> --focus <area>`: Codebase quality and security analysis.
- **Standalone CLI Runners:**
  - `atlas_dspy_v6.py`: Progressive complexity, hybrid model, and agentic CLI runner.
  - `atlas_dspy.py`: Direct DSPy workflow runner exposing `fix-bug`, `generate`, `analyze`, `project`, and `refactor` commands.
  - `main.py`: Stdin pipe entry point invoked by `watcher.py` for automated traceback processing.
- **Background Daemon:** `python watcher.py` for active error log tailing.
- **Programmatic Entry:** `from dspy_core.engine import initialize_engine, get_engine`.
