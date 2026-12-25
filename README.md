# Home Wellness Guide

A **local AI wellness education demo** built with **Streamlit, LangChain, Ollama, and LangSmith**. The project provides general home comfort information and introduces common over-the-counter (OTC) medicine categories while demonstrating how to trace and inspect LLM execution in LangSmith.

> [!WARNING]
> **Educational prototype only. Not medical advice, diagnosis, triage, or a medication recommendation system.** The symptom screening is incomplete, and AI-generated text can be wrong. Do not use this application for real healthcare decisions or enter identifiable patient information. For emergencies, call 911 in the US or your local emergency number.

## Features

- Streamlit interface for selecting common mild health concerns and entering optional descriptions.
- General comfort measures for a small set of predefined categories.
- Curated educational descriptions of OTC medicine categories, not individualized medication selection or dosing.
- Basic, **non-comprehensive** warning checks and prompts to seek professional advice.
- Local text generation using Ollama and `llama3.2:1b`.
- LangSmith tracing for inspecting application steps, prompts, outputs, and latency.
- A design that avoids forwarding free-text symptom descriptions to the LLM or LangSmith in the provided code path.

## Technology

| Component | Technology |
|---|---|
| UI | Streamlit |
| Language | Python |
| LLM orchestration | LangChain |
| Local model | Ollama (`llama3.2:1b`) |
| Observability | LangSmith Cloud |
| Environment configuration | python-dotenv |

## Architecture

1. A user selects a general wellness topic in the Streamlit UI.
2. The app performs limited rule-based checks for selected urgent warning signs and eligibility for its educational demo.
3. The app displays predefined comfort measures and general OTC reference information.
4. LangChain calls a local Ollama model to rephrase an approved comfort tip.
5. LangSmith Cloud receives the instrumented execution trace when tracing is configured.

**Privacy note:** Traces can contain prompts and model outputs. This demo sends only predefined category/tip content to the model, but you should still review tracing behavior before using any real data. It does not provide clinical-grade privacy, safety, or security controls.

## Prerequisites

- Windows with **PyCharm** and **PowerShell**, or another environment with Python installed.
- Python 3.11 or newer (3.12 is a reasonable choice).
- [Ollama](https://ollama.com/download) installed and running.
- A [LangSmith](https://smith.langchain.com/) account and API key for tracing.

## Setup: PyCharm + Windows PowerShell

### 1. Get the project

Clone your GitHub repository, or open the project folder in PyCharm (**File > Open**).

```powershell
git clone https://github.com/YOUR_USERNAME/home-wellness-guide.git
cd home-wellness-guide
```

Replace `YOUR_USERNAME` with your GitHub username. If the project is already on your computer, skip cloning and open that folder.

### 2. Create a virtual environment

In PyCharm's PowerShell terminal:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, you can run the virtual environment's interpreter directly instead: ` .\.venv\Scripts\python.exe `.

Configure PyCharm's project interpreter to use `.venv\Scripts\python.exe` if it has not selected it automatically.

### 3. Install dependencies

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Install and test the local model

Install and launch Ollama, then run:

```powershell
ollama pull llama3.2:1b
ollama list
ollama run llama3.2:1b
```

Enter `/bye` to leave the interactive Ollama session. Keep the Ollama service running for the app.

### 5. Configure LangSmith

In [LangSmith](https://smith.langchain.com/), create an API key and register an external agent using **Connect an existing agent**. Suggested values:

- **Agent name:** Home Wellness Guide
- **Agent ID:** `home-wellness-guide`
- **Environment:** `local`

Copy the environment template:

```powershell
Copy-Item .env.example .env
```

Edit `.env`:

```dotenv
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=replace_with_your_actual_key
LANGSMITH_ENDPOINT=https://aws.api.smith.langchain.com
LANGSMITH_AGENT_ID=home-wellness-guide
LANGSMITH_AGENT_ENVIRONMENT=local
```

The endpoint shown above matches an AWS-hosted LangSmith workspace. **Use the endpoint shown in your own LangSmith tracing setup page** if it differs. If your API key belongs to multiple workspaces, LangSmith may also require `LANGSMITH_WORKSPACE_ID`.

**Never commit `.env` or paste an API key into source code or screenshots.**

### 6. Run the app

```powershell
python -m streamlit run app.py
```

Open [http://localhost:8501](http://localhost:8501) if the browser does not open automatically.

## Try the demo

For a synthetic test, select **Headache or minor aches**, enter a fictional mild symptom description, complete the screening fields, accept the educational notice, and click **Show educational guidance**.

The app should show predefined comfort information, general OTC educational text when appropriate, and a short local-model explanation. Do not use its output for actual treatment decisions.

## Inspect LangSmith traces

1. Open [LangSmith](https://smith.langchain.com/).
2. Select the **Home Wellness Guide** agent and its **Local** environment.
3. Open **Tracing**.
4. Submit a demo request that reaches the local model.
5. Look for `wellness_education_response` and inspect its nested model execution.

If traces are missing, verify the API key, agent ID, environment, **endpoint**, and that Ollama completed the request. Requests stopped by the UI's basic warning checks do not call the model.

## Repository structure

```text
home-wellness-guide/
├── app.py               # Streamlit application
├── requirements.txt     # Python dependencies
├── .env.example         # Safe configuration template
├── .gitignore           # Excludes local secrets and environment files
└── README.md            # Project documentation
```

Locally, `.env` and `.venv/` will also exist but should not be committed.

## Security checklist before pushing to GitHub

Ensure `.gitignore` includes:

```gitignore
.env
.env.*
!.env.example
.venv/
venv/
__pycache__/
.idea/
```

Check staged files and content:

```powershell
git check-ignore -v .env
git add .
git diff --cached --name-only
git diff --cached
```

Do **not** commit if `.env`, tokens, private records, or other secrets appear. If a key was ever committed, revoke or rotate it; deleting it in a later commit does not remove it from Git history.

## Known limitations

- Not a medical device or a substitute for a clinician or pharmacist.
- Warning detection is limited and **must not** be relied on for emergency triage.
- No validated drug-interaction checking, dosage guidance, real-time medication database, or clinical review.
- The local model may hallucinate even with restrictive instructions.
- Not appropriate for public patient-facing deployment without substantial clinical, privacy, and security work.

## References

- [LangSmith tracing documentation](https://docs.langchain.com/langsmith/trace-with-langchain)
- [LangSmith agent creation](https://docs.langchain.com/langsmith/create-an-agent)
- [Streamlit documentation](https://docs.streamlit.io/)
- [Ollama documentation](https://docs.ollama.com/)
- [FDA: OTC Drug Facts label](https://www.fda.gov/drugs/nonprescription-over-counter-drugs-consumer-information/over-counter-drug-facts-label)
- [MedlinePlus: OTC medicine safety](https://medlineplus.gov/overthecountermedicines.html)
- [MedlinePlus: Emergency warning signs](https://medlineplus.gov/ency/article/001927.htm)
