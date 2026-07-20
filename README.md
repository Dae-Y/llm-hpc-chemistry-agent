# LLM-HPC

> **LLM-powered agent for computational chemistry workflows on HPC systems.**

>> This repository is a portfolio‑oriented reconstruction of work completed during the **2025/26 CSIRO–Pawsey Internship Program**. The original production code and internal configurations cannot be released due to project and institutional restrictions. This public version documents the high‑level architecture, workflow design, and capabilities of the agentic AI system built for automating ORCA computational chemistry workflows on HPC and local environments.

LLM-HPC bridges the gap between natural language requests and high-performance computing (HPC) workflows. It allows chemists to describe their intent (e.g., "Optimize aspirin and calculate its IR spectrum") and automatically generates, executes, and analyzes the necessary ORCA calculations.

## 🎥 Project Demo

<p align="center">
  <a href="https://www.youtube.com/watch?v=mZ7BP0zImfQ">
    <img
      src="assets/poster/Daehwan_Poster.png"
      alt="LLM-HPC project poster — click to watch the full demo"
      width="850"
    />
  </a>
</p>

<p align="center">
  <strong>Click the poster above to watch the full project demonstration on YouTube.</strong>
</p>

* 🎬 [Watch the full project demo](https://www.youtube.com/watch?v=mZ7BP0zImfQ)
* 🖼️ [View the full research poster](assets/poster/Daehwan_Poster.png)


## What It Does

1.  **Understands Request**: Translates natural language into a structured computational graph (DAG).
2.  **Plans Workflow**: Maps requests to specific ORCA job types (Optimization, Frequencies, TD-DFT, etc.).
3.  **Executes**: Runs jobs on **Local** machines or **Remote HPC** (Slurm) clusters via SSH.
4.  **Tracks Provenance**: Stores every step, file, and result in a searchable SQLite database.
5.  **Visualizes**: Generates publication-ready plots for spectra and convergence.

## Key Features

-   **Natural Language Interface**: Drive complex workflows with simple English commands.
-   **Automated ORCA Workflows**: Native support for Geometry Optimization, Frequencies (IR/Raman), and TD-DFT (UV-Vis).
-   **Dual Execution Backends**:
    -   **Local**: Direct subprocess execution with full output capture.
    -   **SSH/Slurm**: Seamless job submission and monitoring on remote clusters (e.g., Pawsey Setonix).
-   **Robust Provenance**: Full history of sessions, jobs, and artifacts stored in `llm_hpc.db` with full-text search.
-   **Real-time Plotting**: Generate IR, Raman, UV-Vis, SCF convergence, and Molecular Orbital diagrams instantly.
-   **Interactive Mode**: Chat-based session management for iterative research.

## Installation

This project is managed with `uv`. Ensure you have Python 3.10+ and [uv](https://github.com/astral-sh/uv) installed.

```bash
# Clone the repository
git clone https://github.com/your-org/llm-hpc.git
cd llm-hpc

# Create and activate virtual environment
uv venv
source .venv/bin/activate

# Install dependencies in editable mode
uv pip install -e ".[dev]"
```

**Alternative (without uv):**
```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

**Requirements:**
-   **ORCA**: Must be installed and available in `PATH` (for local execution).
-   **MPI**: Required if running parallel ORCA jobs locally.

## Configuration

LLM-HPC looks for configuration in the following order:
1.  `--config` CLI argument
2.  `LLM_HPC_CONFIG` environment variable
3.  `./config.toml` (current directory)
4.  `~/.config/llm-hpc/config.toml`

### Example `config.toml`

```toml
[pawsey]
host = "setonix.pawsey.org.au"
user = "your_username"
key_file = "/path/to/your/private/key"
remote_workspace = "/scratch/your_project/your_username"
```

**Environment Variables:**
-   **LLM Provider**: You must set your API key (e.g., `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`) in your environment.

## Quick Start
### Interactive Mode
The recommended way to use LLM-HPC.

```bash
source .venv/bin/activate
llm-hpc interactive
```

**Example Session:**
```text
> Optimize water molecule and calculate IR spectrum
[Agent plans workflow: Input -> Optimization -> Frequencies -> Output]
[User approves plan]
...
[Job 1: Optimization (Completed)]
[Job 2: Frequencies (Completed)]

> plot ir --latest
# Generates water.ir_fwhm20.png
```

*Note: You can also use `uv run llm-hpc interactive` if you prefer not to activate the environment manually.*

### Command Line (One-Shot)
Execute a single request without entering the interactive shell.

```bash
llm-hpc run "Calculate UV-Vis spectrum of benzene" --backend local
```

## Supported Calculations & Plots

LLM-HPC currently supports the following **ORCA** calculation types and visualizations:

| Calculation | Description | Corresponding Plot Command |
| :--- | :--- | :--- |
| **Optimization** | Geometry optimization | `plot opt` (Energy vs Step) |
| **Frequencies** | Vibrational frequencies (IR) | `plot ir` (IR Spectrum) |
| **Raman** | Raman spectrum (requires polarizability) | `plot raman` (Raman Spectrum) |
| **TD-DFT** | Excited states (UV-Vis) | `plot uvvis` (Absorption Spectrum) |
| **Single Point** | Energy & Orbitals | `plot mo` (MO Diagram), `plot scf` (Convergence) |

### Plotting Commands

Plotting can be done within `interactive` mode or via the CLI. Ensure your virtual environment is activated.

```bash
# Plot SCF convergence for the latest job
llm-hpc plot scf --latest

# Plot IR spectrum for a specific history item
llm-hpc plot ir history 1

# Plot UV-Vis with custom FWHM
llm-hpc plot uvvis --latest --fwhm 15.0

# Plot Raman spectrum
llm-hpc plot raman --latest

# Plot Molecular Orbital diagram
llm-hpc plot mo --latest --window-ev 5.0
```

## History & Workspace

-   **Workspace**: All job files are stored in `llm_hpc_workspace/`.
    -   Jobs are organized by ID: `llm_hpc_workspace/job_<id>/`
    -   `latest` symlink points to the most recent job.
-   **Database**: `provenance.db` (or `llm_hpc.db`) stores the full history.

**Inspect History:**
```bash
# View recent sessions
llm-hpc history --limit 5

# Search provenance
llm-hpc history --search "aspirin"
```

## Architecture

```text
src/llm_hpc/
├── cli.py              # CLI entry point (Click/Argparse)
├── config.py           # Configuration loader
├── core.py             # Main Agent logic
├── store.py            # SQLite Artifact Store & Provenance
├── execution/          # Execution Backends
│   ├── broker.py       # Abstract Base Class
│   ├── local.py        # Local subprocess execution
│   └── ssh.py          # Remote SSH/Slurm execution
├── jobs/               # Workflow Logic
│   ├── graph.py        # Computational Graph (DAG)
│   └── templates.py    # ORCA Input Templates
└── tools/
    └── visualization/
        └── plots.py    # Plotting logic (Matplotlib)
```

## Development

With `.venv` activated:

**Run Tests:**
```bash
pytest
```

**Linting:**
```bash
ruff check .
```

## Troubleshooting

-   **`ORCA not found`**: Ensure the `orca` executable is in your system `PATH`. For local execution, `llm-hpc` resolves the absolute path.
-   **MPI Errors**: If running locally on a laptop, you may need `export OMPI_MCA_rmaps_base_oversubscribe=1` to allow more processes than physical cores.
-   **Missing Output Files**: Check `llm_hpc_workspace/job_<id>/`. If running remotely, ensure the job completed successfully (`sacct` state) and files were synced back.

## License

MIT License. See `LICENSE` for details.

## Authors

-   Daehwan Yeo
-   Peter Spackman
