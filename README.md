# Azure Foundry Custom Tools Agent

An AI agent built with **Microsoft Azure AI Foundry** and the Python SDK (`AIProjectClient`) that connects a cloud-managed LLM with local Python business logic using `FunctionTool` and strict JSON schema validation (`strict: True`, `additionalProperties: False`).

## Architecture & Workflow

User (CLI) → AIProjectClient (InteractiveBrowserCredential) → Microsoft Foundry Agent
├── next_visible_event(location)
├── calculate_observation_cost(tier, hours, priority)
└── generate_observation_report(...) → .txt report

- **Authentication:** Uses `InteractiveBrowserCredential` via Azure Identity (no hardcoded API keys).
- **Local Tool Execution:** Unpacks model-generated arguments via `**json.loads(item.arguments)` to invoke Python functions in `functions.py`.
- **Artifact Generation:** Generates a structured observation session report saved to disk (see `sample_report.txt`).

## Key Technical Takeaway (Troubleshooting)
- Resolved a `TypeError` (`unexpected keyword argument 'event_id'`) caused by a mismatch between the lab template's `FunctionTool` JSON schema and the actual signature of `generate_observation_report` in `functions.py`. Aligning every parameter name and type (`event_name`, `location`, `telescope_tier`, `hours`, `priority`, `observer_name`) with `strict: True` ensured reliable execution.

## Setup & Usage

1. **Create a virtual environment and install dependencies:**
   ```bash
   python3 -m venv labenv
   source labenv/bin/activate
   pip install -r requirements.txt

   
1.Configure environment variables:
Create a .env file with your Microsoft Foundry project endpoint: 

PROJECT_ENDPOINT=https://<your-resource>[.services.ai.azure.com/api/projects/](https://.services.ai.azure.com/api/projects/)<your-project>
MODEL_DEPLOYMENT_NAME=gpt-4.1-mini

2.Run the agent:
python3 agent.py

### 5. Inicializa Git y haz `push`
```bash
git init -b main
git remote add origin https://github.com/Liliana99/azure-foundry-custom-tools-agent.git
git add .
git status
   
   
