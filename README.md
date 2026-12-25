# Home Wellness Guide (LangSmith learning demo)

A local Streamlit interface with Ollama and LangSmith tracing. **Educational prototype, not for medical decisions or deployment to patients.** Medication categories are fixed example text, not LLM-generated prescriptions or personal recommendations. Simple red-flag screening is incomplete.

## Setup
1. Install Ollama from https://ollama.com/download and run `ollama pull llama3.2:1b`. Ensure the Ollama service is running.
2. Create a Python virtual environment and activate it, then run `pip install -r requirements.txt`.
3. At https://smith.langchain.com create a free account, create an Agent via **Connect an existing agent**, and copy the Agent ID (choose the `local` environment).
4. Copy `.env.example` to `.env` and configure `LANGSMITH_API_KEY` and `LANGSMITH_AGENT_ID`. Never commit `.env`.
5. Run `streamlit run app.py`.
6. Choose a mild symptom category, acknowledge the notice, and submit. Open the Agent's Local environment in LangSmith to inspect the `wellness_education_response` trace and nested model call.

## Security and safety limitations
- No authentication, clinical validation, formal risk assessment, verified live drug database, dosage, drug-interaction checker, or robust emergency detection.
- The keyword safety check can miss emergencies and overflag ordinary text; do not treat it as a triage tool.
- The model creates wording only, but can still hallucinate. Consult qualified professionals and product Drug Facts labeling.
- The free-text symptom description stays in Streamlit session execution and is deliberately **not sent to the model** or LangSmith in this code path. Never enter real identifiable medical records into a learning project. When enabled, LangSmith Cloud receives the synthetic category/tip and LLM execution traces.
- Not suitable for medical advice, public deployment, or real patient data.

Sources: Streamlit chat/UI docs: https://docs.streamlit.io/ ; LangSmith tracing: https://docs.langchain.com/langsmith/trace-with-langchain ; FDA OTC labels: https://www.fda.gov/drugs/nonprescription-over-counter-drugs-consumer-information/over-counter-drug-facts-label ; MedlinePlus OTC safety: https://medlineplus.gov/overthecountermedicines.html ; Emergency info: https://medlineplus.gov/ency/article/001927.htm
