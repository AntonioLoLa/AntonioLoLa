### Antonio Lozano Larrubia

Software engineer moving into applied AI, based in Barcelona.

I have spent two years at **EXTE**, an AdTech company, building its internal platform end to
end: APIs, integrations, geospatial data and the interfaces the team works in. I am now doing an
**MSc in Artificial Intelligence** (UNIR), and I have just finished an AI internship at
**Sopra Steria**, where I built an agentic support resolver. What I care about is the part of AI that has to be measured: evaluation
against a baseline, control over what an agent may do, and systems that hold up in production.

**[Portfolio](https://antoniolola-portfolio.vercel.app)** · **[LinkedIn](https://www.linkedin.com/in/antonio-lozano-larrubia)** · **[CV](https://antoniolola-portfolio.vercel.app/CV/CV_EN-ANTONIO_LOZANO_LARRUBIA.pdf)**

#### Selected work

| Project | What it is | Stack |
|---|---|---|
| [**VAR Agent**](https://github.com/AntonioLoLa/Var-Agent) | Reviews football incidents the way VAR does. Deterministic tools gather the evidence, RAG retrieves the relevant sections of the official IFAB Laws of the Game (chunked from the 2026/27 PDF, cited with page numbers), a single local LLM step decides, and a rule-based critic rejects anything not grounded in that evidence. On held-out cases it scores 77%, against 43% for the same rules without the LLM. | LangGraph · Ollama · FAISS · FastAPI · Vue · OpenTelemetry · Docker |
| [**F1 Championship Predictor**](https://github.com/AntonioLoLa/f1-champion-predictor) · [live](https://f1-champion-predictor.streamlit.app/) | Gives each driver's probability of winning the championship after every Grand Prix. Uses walk-forward validation, calibrated probabilities and results reported against a baseline. | Python · scikit-learn · MLflow · FastAPI · Streamlit |
| [**Expense Optimizer**](https://github.com/AntonioLoLa/expense-optimizer) | Turns a raw bank statement into categories, monthly trends and recommendations. An optional local LLM writes a summary, so the data never has to leave the machine. | FastAPI · pandas · Streamlit · Ollama · Docker |
| [**MAFAC bar-cutting tool**](https://github.com/AntonioLoLa/ProgramaCortes) | Works out how many stock bars a cutting list needs. Built for my father's aluminium carpentry workshop, which uses it every day. | Next.js · TypeScript · JWT · Vercel |
| [**Gotta Catch 'Em All**](https://github.com/AntonioLoLa/gotta-catch-em-all) | A tile-based 2D catching game where the server decides encounters and captures with promises. University project. | Vue 3 · Express · Docker |

#### Toolbox

**Backend:** Python, FastAPI, Node.js, PHP (Symfony), REST, OAuth2/JWT, PostgreSQL, Elasticsearch<br>
**ML & LLMs:** scikit-learn, LightGBM, pandas/polars, SHAP, MLflow, Ollama, LangGraph, RAG, LLM routing and evaluation<br>
**Delivery:** Docker, GitHub Actions, GitLab CI/CD, OpenTelemetry, Linux<br>
**Frontend:** Vue, TypeScript, Next.js, Streamlit, MapLibre

Open to software, AI/ML and MLOps engineering roles, in Barcelona or remote.
