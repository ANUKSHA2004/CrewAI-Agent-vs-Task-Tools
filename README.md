# Agents with Tools vs. Tasks with Tools in CrewAI

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![CrewAI](https://img.shields.io/badge/Framework-CrewAI-red)
![Agentic AI](https://img.shields.io/badge/AI-Agentic%20AI-purple)
![LLM](https://img.shields.io/badge/LLM-Integration-green)

## Overview

This project explores two fundamental approaches to tool integration
within the CrewAI framework — Agent-Level Tool Assignment and
Task-Level Tool Assignment.

The objective is to understand how tool placement influences agent
capabilities, execution flexibility, workflow organization, and
the scope of available tools during task execution.

## Objectives

- Understand tool integration in CrewAI.
- Implement agent-level tool assignment.
- Explore task-specific tool configuration.
- Compare tool accessibility across workflows.
- Understand tool override mechanisms.
- Design modular and reusable AI agents.
- Improve control over agent execution.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| CrewAI | Agent orchestration |
| CrewAI Tools | External tool integration |
| Large Language Models | Reasoning and decision-making |
| Python Dotenv | Environment configuration |
| Jupyter Notebook | Interactive experimentation |

## System Architecture

![System Architecture](assets/architecture.png)

## Core Concepts

### 1. Agents with Tools

Tools are assigned directly to an agent and form its default
set of capabilities. These tools can be reused across multiple
tasks performed by the same agent.

#### Advantages

- Reusable capabilities
- Flexible task execution
- Reduced configuration duplication
- Centralized tool configuration
- Support for general-purpose agents

### 2. Tasks with Tools

Tools are assigned directly to individual tasks, allowing
developers to specify which tools should be available during
a particular execution.

An explicitly configured task tool list can override the
agent's default tools.

#### Advantages

- Task-specific capabilities
- Fine-grained execution control
- Improved workflow clarity
- Reduced exposure to unnecessary tools
- Specialized task execution

## Comparative Analysis

| Feature | Agent-Level Tools | Task-Level Tools |
|---|---|---|
| Assignment | Agent configuration | Task configuration |
| Scope | Across assigned tasks | Individual task |
| Reusability | High | Task-specific |
| Flexibility | General-purpose | Targeted |
| Tool selection | Agent defaults | Explicit task tools |
| Configuration | Centralized | Granular |
| Best suited for | Repeated capabilities | Specialized operations |

## Workflow

```mermaid
flowchart TD
    A[User Request] --> B[CrewAI Orchestrator]
    B --> C[Assigned Agent]
    C --> D{Task-specific tools defined?}
    D -->|Yes| E[Use Task Tools]
    D -->|No| F[Use Agent Tools]
    E --> G[Tool Selection]
    F --> G
    G --> H[Task Execution]
    H --> I[Collect Results]
    I --> J[Final Response]
```

## Project Structure

Suggested repository organization

```text
CrewAI-Agent-vs-Task-Tools/
├── assets/
│   ├── architecture.png
│   └── sample-output.png
├── notebooks/
├── requirements.txt
├── .gitignore
└── README.md
```

## Environment Setup

### Prerequisites

- Python 3.11
- Git
- Pip
- Jupyter Notebook
- Compatible LLM provider credentials

### Clone the Repository

```bash
git clone https://github.com/ANUKSHA2004/CrewAI-Agent-vs-Task-Tools.git
cd CrewAI-Agent-vs-Task-Tools
```

### Create a Virtual Environment

```bash
python3 -m venv venv
```

### Activate the Environment

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Environment Variables

Configure the API credentials required by the selected
model provider and external tools.

Example configuration for OpenAI and Serper integrations

```env
OPENAI_API_KEY=your_openai_api_key
SERPER_API_KEY=your_serper_api_key
```

Keep credentials in a local environment file and ensure
the application loads them before execution.

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the lab notebook and execute the cells sequentially.

## Sample Use Case

### Inventory Management Assistant

An intelligent inventory assistant performs two related tasks
using different tool configurations.

### Input

How many units of item A17 remain after shipping 37 units?

### Agent-Level Tool Assignment

- Inventory Lookup Tool
- Calculator Tool

The agent retrieves the opening inventory of 120 units.

### Task-Level Tool Assignment

- Calculator Tool

The calculation task uses the previously retrieved inventory
value to determine the remaining quantity.

### Expected Output

```text
Item ID             : A17
Opening Stock       : 120
Shipped Quantity    : 37
Remaining Stock     : 83

Final Response:
Item A17 has 83 units remaining after shipment.
```

![Sample Output](assets/sample-output.png)

This example illustrates tool assignment behavior using
fictional inventory data.

## Real-World Applications

- Intelligent customer support
- Automated research assistants
- Document processing
- Inventory management
- Business workflow automation
- Data analysis and reporting
- Enterprise knowledge management

## Learning Outcomes

- Understanding agent-based AI architecture
- Integrating external tools with AI agents
- Designing task-specific capabilities
- Managing tool accessibility
- Implementing reusable AI workflows
- Understanding agent and task configuration
- Developing modular agentic AI applications

## Future Enhancements

- Dynamic tool selection
- Human-in-the-loop approval
- Multi-agent collaboration
- Retrieval-Augmented Generation
- Execution monitoring dashboard
- Tool usage analytics
- Automated performance evaluation
- Gradio-based user interface

## Acknowledgements

This project is based on the hands-on lab
**Agents with Tools vs. Tasks with Tools in CrewAI**
provided through IBM Skills Network.

## References

- [CrewAI Documentation](https://docs.crewai.com/)
- [CrewAI GitHub](https://github.com/crewAIInc/crewAI)
- [CrewAI Tasks](https://docs.crewai.com/en/concepts/tasks)
- [Python Documentation](https://docs.python.org/3/)
- [IBM Skills Network](https://skills.network/)

## Author

**Anuksha Karthikesan**
M.tech Data Science 

Artificial Intelligence | Generative AI | Agentic AI | Multi-Agent Systems
