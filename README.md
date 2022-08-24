# workflow-kinetic

An integrated system for managing complex data flows, optimizing runtime performance, and coordinating state synchronization across application operations.

workflow-kinetic provides a unified framework for orchestrating demanding computational workflows, ensuring granular performance monitoring, and maintaining reliable state synchronization across sequential application steps. It combines defined workflow management with efficient data processing capabilities and robust state handling to manage complexity.

## Features

*   **Complex Workflow Management:** Defines and executes complex multi-step data flows using dedicated workflow configuration files.
*   **Runtime Performance Optimization:** Features an integrated system for tracking performance events, setting load thresholds, and optimizing job execution runtime.
*   **State Synchronization:** Coordinates the synchronization of application state across distinct operations and services.
*   **Robust Data Persistence:** Includes specialized database repositories for managing sequence statistics and executing bulk file operations efficiently.
*   **Modular Core Services:** Decomposes complex logic into modular TypeScript services for job handling, runtime state management, data processing, and cryptographic operations.
*   **Frontend Visualization & Interaction:** Provides a responsive UI layer for users to monitor status, adjust workflow steps, and view performance metrics.
*   **Configuration Driven:** System structure is highly config-driven via YAML files for defining schemas, system prompts, and specific action flow setups.

## Architecture Overview

The system is built on a service-oriented architecture, separating concerns between configuration definitions, core operational logic, state management, performance metering, and the User Interface.

**Core Components:**

*   **Workflow Layer:** Defines the pipeline structure (`workflow_build.yaml`, `github_actions_workflow.yaml`).
*   **Core Logic:** Dedicated microservices written in TypeScript handles job coordination (`flow_service.ts`, `chat_job.ts`), state persistence (`runtime_store.ts`), and data processing (`tawos_data_processor.ts`).
*   **Persistence Layer:** Handles structured data storage via dedicated database repositories (`sequence_stats_pg_repository.ts`, `bulk_file_operations.ts`).
*   **State & Utilities:** Provides synchronization tools, performance event logging, and UI interaction handlers.

## Setup Instructions

### Prerequisites

Ensure you have Node.js and npm installed on your system.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/mohakim1928/workflow-kinetic.git
    cd workflow-kinetic
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

### Configuration

Configuration and definitions are managed through the YAML configuration files:

*   `schema.yaml`: Defines the system data structure.
*   `system_prompt.yaml`: Contains system guidelines for job execution models.
*   `workflow_build.yaml`: Defines specific computational workflows.
*   `github_actions_workflow.yaml`: Configures integration with CI/CD processes.

### Running the System

The system typically requires execution of core services configured via the workflow files. Detailed setup for deployment depends on the specific environment (local or distributed). Core functionality is exposed via the compiled TypeScript services and reflected in the frontend assets.