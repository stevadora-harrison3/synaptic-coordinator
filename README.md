# synaptic-coordinator

A framework designed for coordinating adaptive workflows, handling media data parsing, and executing distributed logic via containerized agents.

Synaptic-Coordinator serves as a centralized hub for orchestrating complex, multi-step processes, integrating media processing, distributed agent execution, and external API interactions to deliver dynamic and adaptive results.

## Features

*   **Adaptive Workflow Coordination:** Manages and orchestrates complex workflows, allowing dynamic adaptation based on real-time data and predefined preset definitions.
*   **Distributed Execution:** Executes distributed logic through containerized agents (via Docker/Podman), ensuring efficient and parallel execution of tasks across the system.
*   **Media Data Handling:** Integrated utilities for parsing and normalizing various media formats, such as M3U8 streams.
*   **Distributed Networking:** Manages communication channels required for inter-agent cooperation and external service interaction using specialized network server patterns.
*   **Data Persistence and Consumption:** Includes modules for interacting with and consuming data, such as consumers built for database systems.
*   **Intelligent Utillties:** Incorporates specialized tools for solving intermediate data tasks (e.g., captcha solving) and structured synchronization (e.g., diff tracking).

## Installation

### Prerequisites

This repository requires Python 3 and necessary container environment tools (Docker or Podman) to manage distributed agents.

### Setup Steps

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/stevadora-harrison3/synaptic-coordinator.git
    cd synaptic-coordinator
    ```

2.  **Virtual Environment:**
    It is highly recommended to set up a virtual environment for dependency management:
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Dependencies:**
    Install required Python packages and compile any necessary dependencies based on the main script execution requirements:
    ```bash
    pip install -r requirements.txt  # Assuming requirements.txt exists (or equivalent package setup)
    ```

4.  **Configuration:**
    Configure necessary settings for LLM integration, database connection, and agent roles via the dedicated settings and preset definition files (e.g., `src/llm_settings_loader.py`, `src/preset_definitions.py`).

## Core Architecture

The framework relies on three primary interconnected layers:

1.  **Coordination Core (`src/core`):** Contains the primary logic for executing adaptive workflows. The `coordinator.py` class manages the state transitions and orchestration sequences defined by the user.
2.  **Networking and Agents (`src/network`):** Handles all external communication, employing components like `docker_runner.py` and `podman_launcher.py` to spin up and manage distributed containerized agents, and provides various messaging server interfaces.
3.  **Utility and Interaction (`src/utils`):** Holds dedicated modules for data parsing (`m3u8_parser.py`), text manipulation (`text_normalizer.py`), CAPTCHA resolving (`captcha_solver.py`), and setup functions (`logger_setup.py`). These utilities drive the data cleaning and transformation aspects of the adaptive pipeline.

## Usage

The primary usage of `synaptic-coordinator` involves initializing the Coordinator instance and defining the target workflow parameters, which subsequently directs distributed network agents to perform their respective parsing, processing, and synchronization duties.

To initiate a typical workflow, an entry script, such as `gui_demo.py`, can be used to drive an interactive sequence that maps user intent onto the defined synchronization and media handling logic within the framework. Distributed execution and monitoring are handled internally by the network modules connecting to the orchestrated agents.