# LLM-OVERVIEW — atlas-coder
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Atlas Coder is a Python 3.11+ DSPy-based programming-assistant repository for code generation, bug fixing, analysis, refactoring, and project-oriented workflows. The declared package is `atlas-coder` version `1.0.0`, MIT-licensed, Beta, and exposed through the `atlas-coder` console command. Its documented model strategy emphasizes low-cost remote inference via OpenRouter/Gemini 2.0 Flash Lite, local Ollama fallback, model selection, token optimization, caching, and daily-budget tracking; source/config evidence confirms DSPy integration and optimization/model-strategy modules, but no live probe establishes a deployed or continuously running inference service.

This is primarily a CLI/library codebase, not an evidenced HTTP service: the supplied tree contains no confirmed web routes, database schema, migrations, or persistence tables. `homelab.yaml` classifies it as a development-stage service in standby, with production host and manager unknown, no health checks, no declared dependencies, no secret references, and no repair IDs. Recent history adds this Homelab contract but does not establish production deployment.

Core runtime dependencies from `pyproject.toml` are `dspy-ai>=2.6.27`, Click, Rich, Pydantic 2, and python-dotenv. Optional development tooling includes pytest/coverage, Ruff, Black, mypy, and pre-commit; documentation uses MkDocs/Material. The repository also contains experimental or parallel implementations outside the installable package, generated intelligence modules, demonstrations, setup/upgrade utilities, and an error-log watcher.

## Machine & Host Ownership
No machine or multi-host runtime ownership is established by the available evidence. `homelab.yaml` names owner `homelab`, unit `atlas-coder`, lifecycle `development`, and monitoring state `standby`, but leaves the production host and process manager as `unknown`; the live status probe was not run.

## What is actually built
- **Installable package — `atlas_coder/`:** top-level package with `advanced`, `cli`, `core`, `dspy`, `integrations`, and `utils` subtrees. The declared console script resolves to `atlas_coder.cli.main:main`. This is the canonical packaged implementation indicated by `pyproject.toml`, although the supplied excerpts do not expose its internal classes, signatures, or command implementation.
- **Packaging caveat:** setuptools is configured with `packages = ["atlas_coder"]`, not package discovery. Unless subpackages are otherwise included by files not shown, nested packages such as `atlas_coder.cli` may be omitted from built distributions even though the console entry point targets one. Editable source-tree execution can conceal this defect; verify wheel contents when changing packaging.
- **Legacy/alternate CLI — `atlas_dspy.py`:** argparse-based “systematic programming engine” importing engine initialization/access and workflow orchestration from `dspy_core`. Its documented command families include bug fixing, generation, analysis, complete-project generation, and refactoring.
- **Advanced CLI — `atlas_dspy_v6.py`:** argparse-based progressive/agentic variant importing:
  - engine access and initialization from `dspy_core.engine`;
  - workflow orchestration from `dspy_core.workflows`;
  - progressive execution and `ExecutionLevel` from `dspy_core.progressive_execution`;
  - cost/token optimization from `dspy_core.optimization`;
  - model strategy from `dspy_core.model_strategy`;
  - agentic management from `dspy_core.agentic`;
  - feature bootstrapping and self-improvement from `dspy_core.bootstrap`.
  The supplied tree lists neither `dspy_core/workflows.py` nor `dspy_core/progressive_execution.py`; therefore this entry point may currently fail at import time. Treat “v6” production-readiness language as historical/project claims until direct execution verifies it.
- **DSPy subsystem — `dspy_core/`:**
  - `engine.py`: engine abstraction and initialization surface used by both standalone CLIs.
  - `modules.py`: DSPy module layer.
  - `optimization.py`: cost tracking/token optimization surface used by the advanced CLI.
  - `model_strategy.py`: model-selection strategy surface.
  - `agentic.py`: agentic-operation management surface.
  - `bootstrap.py`: feature bootstrapping/self-improvement surface.
  - `cache.py`: caching subsystem.
  - `community.py`: community-related integration/support.
  - `claude_code_parity.py`: parity-oriented functionality.
  The tree also includes `__init__.py`. Internal algorithms and stability cannot be inferred beyond these observed files and imports.
- **Generated intelligence — `generated_intelligence/`:** standalone generated modules named `adaptivelearner.py`, `advancedpatternrecognizer.py`, `intelligenceorchestrator.py`, `intelligentoptimizer.py`, `rapidprocessor.py`, and `semanticanalyzer.py`. No supplied packaging configuration or canonical entry point includes this directory, so treat it as auxiliary/experimental code unless an import is found.
- **Examples — `examples/`:** basic and advanced workflows, AI integration, real-use and self-analysis demonstrations, a v6 demo, and a `fastapi_complete` example. The FastAPI material is an example subtree, not evidence that Atlas Coder itself exposes an HTTP API.
- **Tests — `tests/`:** pytest structure with shared fixtures in `conftest.py`, CLI and engine tests, plus `unit/` and `integration/` suites. `test_buggy_code.py` at repository root is intentionally defective demonstration input: it contains division-by-zero, off-by-one indexing, and `None` handling failures and should not be “fixed” as ordinary product code unless the demonstration contract changes.
- **Watcher integration — `watcher.py`:** polling loop watches `~/Atlas/last_error.log` for modification and pipes its traceback text to `python ~/atlas-coder/main.py`, capturing stdout/stderr. Paths are hard-coded and user-home-specific; it has no observed service definition, health check, debounce beyond modification time, or portable configuration.
- **Top-level runtime scripts:** `main.py` is targeted by the watcher; `atlas_dspy.py` and `atlas_dspy_v6.py` are standalone CLI variants. Their relationship to the packaged `atlas_coder.cli.main` must be verified before consolidating behavior.
- **Environment/setup utilities:**
  - `setup.sh`, `init.sh`, and `setup_professional_structure.py` bootstrap development structure/tooling.
  - `upgrade_dspy3.py` attempts dependency upgrade from DSPy 2.6.x to 3.0 with feature detection, backup/validation concepts, and compatibility checks. The active dependency constraint remains `dspy-ai>=2.6.27`, so DSPy 3 migration is not encoded as a required project version.
  - `bootstrap.tar.gz` is a repository artifact whose provenance/content is not established by supplied evidence.
- **Documentation:** `README.md` is the declared package readme and Homelab documentation index. MkDocs configuration is in `mkdocs.yml`; documentation covers architecture, setup, usage, workflows, and contribution. `CONTEXT.md`, `CLAUDE.md`, `V6_TRANSFORMATION_SUMMARY.md`, `work_log.md`, and `advanced_self_analysis_report.json` provide additional historical/contextual material but are not runtime authority.
- **Operations contract:** `homelab.yaml` publishes project identity and observability metadata. Events are nominally directed to `homelab-api:/observations` under a sanitized evidence policy, but no code-level emitter or configured health check is shown. It references `docs/OPERATIONS.md`, which is absent from the supplied tree.
- **No evidenced persistence layer:** no database dependency, ORM, schema, migration directory, table definition, or configured datastore appears in the supplied evidence.
- **No evidenced server routes:** no application router or production HTTP endpoint is shown. Any REST/FastAPI output described in examples or CLI prompts is generated workload/example functionality rather than a confirmed Atlas Coder service API.
- **Repository state:** recent commits describe an MVP, advanced features, and later Homelab metadata. With status probing disabled, operational health, command success, provider connectivity, budget enforcement, and production readiness remain unverified.

## Canonical entry points
- **Install:** `python3 -m pip install -e .`
- **Declared user CLI:** `atlas-coder`, mapped by `pyproject.toml` to `atlas_coder.cli.main:main`.
- **Documented CLI smoke path:** `atlas-coder status`.
- **Documented task commands:** `atlas-coder generate "REST API with authentication"`, `atlas-coder fix-bug <file> --error "<message>"`, and `atlas-coder analyze <path> --focus security`. Confirm current option syntax against `atlas_coder/cli/` before relying on README examples.
- **Standalone legacy CLI:** `python3 atlas_dspy.py ...`.
- **Standalone advanced CLI:** `python3 atlas_dspy_v6.py ...`; first verify the apparently missing `dspy_core.workflows` and `dspy_core.progressive_execution` modules.
- **Watcher:** `python3 watcher.py`; requires the hard-coded `~/Atlas/last_error.log` and `~/atlas-coder/main.py` layout.
- **Tests:** `python3 -m pytest`; use targeted tests such as `python3 -m pytest tests/test_cli.py` or `python3 -m pytest tests/test_engine.py` when changing those surfaces. Be aware that root `test_buggy_code.py` intentionally raises errors and may be collected by broad pytest invocation.
- **Quality checks:** `ruff check .`, `black --check .`, and `mypy atlas_coder` after installing development dependencies.
- **Docs:** `mkdocs serve` after installing the `docs` optional dependency.
- **Configuration:** provider credentials are expected through the environment; README explicitly names `OPENROUTER_API_KEY`. Do not commit credentials. Local-provider behavior and all other environment variable names must be confirmed in implementation before use.
- **Change discipline:** modify the packaged `atlas_coder/` path for the declared console application unless tests/import tracing show that a top-level or `dspy_core/` implementation is authoritative. For CLI or packaging changes, verify both editable invocation and a built wheel because current explicit package configuration may exclude nested packages.
