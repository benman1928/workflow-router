# Workflow Router

A powerful system designed for managing complex execution flows, dynamic event mapping, and robust routing for API dispatches. Workflow Router acts as the central orchestrator, utilizing precise execution handlers and state management to govern agent workflows and handle intricate business logic execution across various channels.

## Description

Workflow Router is a sophisticated backend framework designed to manage and coordinate multi-step processes. It provides dynamic control over event processing, agent workflow execution, and API routing by coupling execution handlers with comprehensive message brokering and state observation tools. The system is built on principles of modularity and precise data definition, allowing users to define complex state transitions, define agent operations, and dynamically route requests based on system constraints and configuration.

Key responsibilities include:
*   **Dynamic Event Mapping:** Translating incoming system events into structured workflow steps.
*   **Agent Workflow Management:** Orchestrating sequences of actions performed by various agents.
*   **API Dispatch Routing:** Precisely directing API requests to appropriate execution handlers based on defined rules.
*   **Execution Handling:** Implementing precise and controllable execution strategies for core logic.
*   **State Management:** Tracking and intercepting dynamic runtime state for reliable workflow persistence.

## Features

*   **Precise Execution Handlers:** Modular handlers for executing specific logic, ensuring reliability and control over flow segments.
*   **Dynamic Event Mapping:** System to dynamically translate and process various input events into actionable workflow instructions.
*   **Agent Workflow Orchestration:** Tools for defining, managing, and executing complex sequences of agent-based operations.
*   **Runtime State Observation:** Ability to fetch and intercept current system state during execution for context-aware decision making.
*   **Message Brokerage:** Robust framework for asynchronous communication and decoupling services.
*   **API Gateway Routing:** Intelligent dispatching layer for routing external API calls to the correct processing routes.
*   **Configuration Management:** Support for system configurations, including sensor mapping and operational settings.

## Setup and Installation

This repository requires a modern Rust environment to compile and run due to its heavy reliance on structured logic and core execution services.

### Prerequisites

*   Rust Toolchain
*   Cargo

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/benman1928/workflow-router.git
    cd workflow-router
    ```

2.  Build dependencies:
    ```bash
    cargo build
    ```

## Project Structure

The project is structured to separate core business logic, execution handlers, utility services, and configuration details.

*   `src/core/`: Contains fundamental state management, execution logic, system-wide functions, and data structure definitions.
*   `src/api/`: Defines the necessary structures and handlers for API interactions and routing.
*   `src/db/`: Modules dedicated to audit logging and repository management.
*   `src/utils/`: Contains helper functions, abstraction wrappers, and utility functions (e.g., sleep inhibitors, template helpers).
*   `src/network/`: Modules handling external connectivity and proxy operations.
*   `build_script.rs`, `src/gateway_invalidator.rs`: Automation and API flow components.

## Usage Example (Conceptual)

The system operates by defining execution chains and event triggers. For example, managing an agent workflow involves configuring event mappings (`src/core/event_mappings.rs`), defining the handler chain for specific operations (`src/core/step_execution_handler.rs`), and utilizing the message broker (`src/core/message_broker.rs`) to handle inter-process communication.

To route an API request:
1.  An ingress point routes the request through the dispatch route logic (`src/core/dispatch_route.rs`).
2.  The router determines the required execution path, checks related state, and invokes the appropriate execution handler.
3.  The process records the output via the audit log (`src/db/audit_log.rs`).