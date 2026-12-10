# Service Desk Agent

A learning project: building, testing, securing and (next) deploying AI agents with Google's [Agent Development Kit (ADK)](https://adk.dev), starting from Python basics. All data is synthetic, for a fictional company.

## The agents

| Agent | What it does |
|---|---|
| `service_desk` | Answers staff questions about IT tickets, IT services and UK bank holidays. Read-only. Staff can only see tickets they raised; service desk staff can see all of them. |
| `policy_qa` | Answers HR and IT policy questions using retrieval-augmented generation: it searches synthetic policy documents with embeddings, answers only from what it finds, cites the section, and says when the policies don't cover a question. |
| `staff_coordinator`, `staff_workflow` | Two ways of combining the agents above: a coordinator agent that hands each question to a specialist, and an ADK graph workflow that routes in code. |

## Security and evaluation

- **Controls in code, not just instructions:** permission checks inside the tools (the user ID comes from the session, never from the model), input validation, a tool allowlist, an argument size limit, and logging without argument values.
- **[Attack tests](docs/attack_tests.md):** 17 attacks (prompt injection, other users' data, bad arguments, indirect injection), with how each result was obtained and what stops it.
- **[Evaluation](docs/evaluation.md):** 59 pytest unit tests (no model calls), plus `adk eval` sets for both agents (24 cases) scoring tool use and answer quality with a judge model, and before/after results for fixes.

## Running it

Requires Python 3.14 and a Gemini API key from Google AI Studio.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Create `agents/service_desk/.env` and `agents/policy_qa/.env`, each containing:

```
GOOGLE_GENAI_USE_VERTEXAI=FALSE
GOOGLE_API_KEY=your-key
```

Then:

```powershell
cd agents
adk web --port 8000        # dev UI in the browser
cd ..
pytest                     # unit tests
adk eval agents\service_desk evals\service_desk\service_desk.evalset.json --print_detailed_results
```

`adk web` is a local development server with no authentication: keep it on localhost.

## Layout

```
agents/          the agents (service_desk, policy_qa, staff_coordinator, staff_workflow)
data/            synthetic tickets, users, services and policy documents
tests/           pytest unit tests
evals/           adk eval sets and scoring config
docs/            attack tests and evaluation results
python_basics/   Phase 1 Python exercises
```

## Status

Phases 1–3 (Python, building agents, safety and testing) are done. Next: deploying to Google Cloud (Agent Runtime), observability and CI/CD.
