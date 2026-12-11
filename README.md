# LangSmith + LLM OBSERVABILITY

Short, simple version of the full revision notes. Nothing left out, just easier to read.

---

## 1. Big picture

- LangSmith = a tool that lets you see inside your LLM app step by step: what each part received, produced, how long it took and what it cost.
- Lecture order: why needed → observability → what LangSmith is → core concepts → demos (chain, RAG, agent, LangGraph, chatbot threads) → extra features.
- Prerequisites: basics of LangChain and LangGraph. Main focus: observability. The other features are only introduced (they belong to LLMOps).

---

## 2. Why do we need it?

Three problems show up in real LLM apps. In every case you only see the input, final output and total time, never what happened in between.

| Problem | Cause | Why hard to debug |
|---|---|---|
| **Latency** (response suddenly slow) | Any stage could be slow, e.g. a code change that makes a data-fetch step scan far more data than needed. | No per-stage timing, so you cannot tell which stage is slow. |
| **Cost** (agent costs more for some inputs) | Agents are autonomous (goal → reason → act → check → loop). A small prompt tweak like "keep refining until perfect" makes the agent repeat the whole loop for some inputs. | No error, no error trace. The provider dashboard shows total spend, not which step or loop is costly. |
| **Hallucination** (RAG bot gives made-up answers) | Either the retriever or the generator (LLM + prompt) failed. | You see only the final answer, so you cannot tell which one failed. |

### Key lessons

- LLM apps are multi-stage workflows (often with branches and loops). Without tooling they behave like black boxes: you see only input, final output and total time.
- Failures are silent: nothing crashes, so there is no stack trace. Normal debugging fails.
- Tiny changes (prompt line, number of retrieved docs, model update, new retriever) can change behaviour, often only for some inputs.
- Three recurring problems: latency, cost, answer quality. All need component-level visibility.
- The fix is a tool that makes it a white box: input, output, time, tokens, cost, errors for every step.
- Agents are risky for cost because of their loop. "Retry until happy" can multiply cost with no visible bug.

### RAG: two failure points

| Failure | Typical causes | What you can't tell |
|---|---|---|
| **Retriever error** | Fetches wrong or irrelevant chunks. Bad config, e.g. number of retrieved docs n = 1 is too low. | Which documents were fetched? |
| **Generator error** | Weak or local LLM, or a provider model update lowered quality. Lenient prompt: LLM invents an answer when context is missing. | What exact prompt (question + context) did the LLM get? |

> **Remember:** A good RAG prompt says: answer only from the given context; if not found, say "I don't know".

---

## 3. Observability

- **Meaning:** understanding a system's internal state from its external outputs (logs, metrics, traces).
- Helps you diagnose issues, understand performance, improve reliability, and answer "why is this happening?" even for unexpected problems.
- **How it works:** run the app → whole execution is recorded end to end as a trace → stored → open it later and check component by component.

**Why LLM apps need it:** They are non-deterministic: the same (or similar) input can give different outputs. Normal software always gives the same output. Add silent failures and black-box workflows, and production debugging becomes very hard.

---

## 4. What is LangSmith?

- A unified observability and evaluation platform to debug, test and monitor AI apps.
- You run the app normally; LangSmith traces every component and records it in detail.
- Works with LangChain and LangGraph (same team, very tight integration).

### What it records

| Item | Details |
|---|---|
| Inputs & outputs | Of the whole app and of each component. |
| Intermediate steps | e.g. RAG: question, retrieved context, final prompt, LLM output, what the parser saw. |
| Latency | At app level and component level. |
| Tokens & cost | Input and output tokens separately, plus cost for the model used. |
| Errors | Any error in any component. |
| Tags | Automatic (model name, step position like `seq:step:1`) plus your custom tags. |
| Metadata | Your custom metadata plus automatic (LangChain version, dependencies, model details). |
| User feedback | Can be attached to a trace. |

---

## 5. Setup

1. Clone the GitHub repo (`git clone <repo-url>`), open it in VS Code.
2. Create and activate a virtual environment (`python -m venv myenv`).
3. `pip install -r requirements.txt`.
4. Create a LangSmith account and log in.
5. Settings → API Keys → Create API Key: add a description, pick Personal Access Token, set expiry (or never), copy the key.
6. Create a `.env` file with:

```env
OPENAI_API_KEY=<your OpenAI key>
LANGCHAIN_TRACING_V2=true
LANGCHAIN_ENDPOINT=https://api.smith.langchain.com
LANGCHAIN_API_KEY=<your LangSmith key>
LANGCHAIN_PROJECT=<project name>
```

- Tracing must be on (`LANGCHAIN_TRACING_V2=true`) or nothing is traced.
- The project name auto-creates a project in LangSmith. All traces go there.
- Never share or commit keys (the lecturer deleted his after recording).
- Not from the lecture: newer versions also accept `LANGSMITH_TRACING`, `LANGSMITH_API_KEY`, `LANGSMITH_PROJECT`. Check the docs if old names fail.

---

## 6. Core concepts

| Term | Meaning | Example |
|---|---|---|
| **Project** | The whole app. One app = one project. | A chatbot, a RAG app. |
| **Trace** | One execution of the app, input to final output. | One user question. |
| **Run** | One execution of one component inside a trace. | Prompt, LLM, parser = 3 runs. In LangGraph, each node = 1 run. |

**Hierarchy:** Project → many Traces → many Runs. UI path: Tracing Projects → project → trace → run.

---

## 7. What each demo taught

### 7.1 Simple chain (prompt → model → parser)

- No code change needed. Set the env variables and LangChain runs are traced automatically.
- No project name set → traces go to a project called `default`.
- A trace shows input, output, error, latency, tokens, cost, model.
- Open a trace to see each component as a run with its own input, output and time.
- Every new execution = new trace in same project.

### 7.2 Sequential chain (two LLM steps)

- Use a separate project per app.
- Set the project in code (it overrides `.env`):

```python
import os
os.environ["LANGCHAIN_PROJECT"] = "my_app"
```

- Add tags, metadata, run name via `config` in `invoke`:

```python
chain.invoke(
    {"topic": "..."},
    config={
        "tags": ["llm_app", "report_generation"],
        "metadata": {"model_1": "gpt-4o-mini", "model_1_temp": 0.7,
                     "parser": "StrOutputParser"},
        "run_name": "sequential_chain",
    },
)
```

- `run_name` replaces the default trace name (e.g. `RunnableSequence`).
- Tags and metadata show on the trace; each run also has its own automatic tags/metadata (`seq:step:N`, model used).
- Metadata is free-form: record model, temperature, parser, so you know which setup made a trace.
- You can use a different model and temperature per step and note them in metadata.

### 7.3 RAG app

- **Why useful:** you can see question → retrieved docs → final prompt → LLM answer, so you can tell retriever error vs generator error.
- **Trace shape:** a parallel step (one branch passes the question as-is, the other retrieves and merges docs into context) → output is question + context → prompt → LLM → parser.

#### Problem 1: only partly traced

- Only LangChain Runnables are auto-traced. Plain Python (load PDF, chunk, embed, build vector store) is not.
- Fix: add `@traceable` (from `langsmith`) to normal functions. Give a name, optionally tags and metadata.

```python
from langsmith import traceable

@traceable(name="load_pdf", tags=["pdf_loader"],
           metadata={"loader": "PyPDFLoader"})
def load_pdf(path):
    ...
```

- Now any Python function becomes a run with input, output, latency.
- Tags/metadata make traces searchable (e.g. find all traces that used one embedding model).
- It showed where time goes: PDF loading and vector-store creation slow, text splitting quick.
- **Hierarchy tip:** separate tracing gives two unrelated traces. Wrap the whole flow in one top-level `@traceable` function to get one trace with setup and query nested inside.

#### Problem 2: logical flaw found via latency

- App reloaded, re-chunked, re-embedded the PDF on every run, so each question took about 200 s. Not an error, but LangSmith's per-step timing exposed it.
- Fix: build the vector index once, save it, reuse it (demo used FAISS in the project folder).
- Result: first run ≈ 30 s; later runs ≈ 1.6–4.4 s. The first step becomes "load index" instead of "build index".
- Index is rebuilt only if: no saved index exists · PDF content changes · PDF metadata changes (size, last-modified) · chunk size or overlap changes · a different embedding model is used.

> **Production lesson:** Keep one index and answer repeated queries from it. Never redo load → chunk → embed on every request.

**Note:** Even after the fix, a query can be slightly slower if more documents are retrieved. That is normal.

### 7.4 Agent (ReAct-style with tools)

- An agent is autonomous: reason → pick a tool → observe → loop until it can answer. LangSmith shows every step.
- **Trace flow:** empty scratchpad → prompt (question + tool descriptions + Thought/Action/Action Input/Observation format) → LLM picks action and input → tool runs → observation added to scratchpad → prompt rebuilt → LLM again → … → final answer.
- **Key idea:** the previous step's output is the next step's input, and the whole thought → action → observation loop is visible.
- Multi-tool queries give longer traces (e.g. search, then weather). Each tool's input and output (search results, API data) is recorded.
- Agents are non-deterministic: the same query once picked a wrong intermediate result, another time the right one. Inspect each run to see why.
- The top-level trace shows total tokens, cost and latency, which helps spot looping or costly agents.

> **Takeaway:** Always use LangSmith with agents. Wrong tool choice, wrong intermediate result or runaway cost can be traced to the exact step.

### 7.5 LangGraph + LangSmith

**Two things to remember:** One graph execution = one trace. Each node = one run.

- You can visualise the path the execution took, even in complex graphs.
- Captures branching, conditional paths, parallel execution and sub-graphs.
- Demo: three evaluation nodes ran in parallel and fed a final evaluation node. Trace showed time and cost per node (one node took about 3.5 s).
- Optional: add `@traceable` on the function inside a node to see both the node run and the function run. Removing it breaks nothing.
- Name the trace with `run_name` (and tags/metadata) in `config` of the graph's `invoke`, same as LangChain.

```python
result = workflow.invoke(
    initial_state,
    config={
        "run_name": "essay_evaluation",   # name shown in the trace list
        "tags": ["essay", "parallel"],    # for filtering
        "metadata": {"model": "gpt-4o-mini"},
    },
)
```

- Structured output (`with_structured_output`) adds extra runs (runnable sequence, schema-bound LLM call, a lambda extracting the result). A plain LLM call shows one simple run.

| How the node calls the LLM | What you see in the trace |
|---|---|
| Plain call: `model.invoke(prompt)` | One simple run: just the LLM call, with its input and output. |
| Structured output: `model.with_structured_output(Schema).invoke(prompt)` | Several runs inside the node: a runnable sequence wrapping everything, the LLM call with the schema attached, and a lambda that extracts the structured result (your schema object) from the LLM's response. |

- Same company, tight integration. For any non-trivial graph, always use it: it helps debugging and learning how the graph really runs.

### 7.6 LangGraph chatbot: Threads

- **Goal:** add observability to a chatbot (already had GUI, streaming, DB persistence). Prerequisite: the LangSmith crash-course lecture.
- Setup is the same (API key + `.env` variables). No main-code change needed; just re-run.
- Project is created on the first run under Tracing Projects, using the name from `.env`.
- One trace = one turn (one user message + reply). A trace shows the graph node, LLM run (e.g. `ChatOpenAI`) with input/output, start/end time, time to first token, status, input and output tokens, latency.
- **Problem:** all conversations land in one flat list, so you can't tell which trace belongs to which conversation.
- **Solution:** Threads (thread = one conversation = its traces). The Threads tab shows "No thread found" until you pass an ID in metadata.
- Allowed ID names: `thread_id`, `session_id` or `conversation_id` (any one). Keep LangGraph's `configurable` and add `metadata`:

```python
config = {
    "configurable": {"thread_id": thread_id},  # already used by LangGraph
    "metadata": {"thread_id": thread_id},      # new: lets LangSmith group traces
    "run_name": "chat_turn",                   # optional: readable trace name
}
chatbot.invoke({"messages": [...]}, config=config)
```

- Default trace name is just "LangGraph". Since each trace is one turn, `run_name="chat_turn"` reads better.
- **Result:** new conversation = new thread. The Threads tab shows a chat-style view (human/AI messages). Click a turn to open its trace (reply, latency, tokens). New turns may take a moment to show (refresh).
- Traces made before adding the metadata are not grouped. Deleting the old project and starting fresh is optional.

> **Takeaway:** Automatic tracing gives traces; a thread/session/conversation ID in metadata organises them into conversations. It gets more valuable as you add tools, RAG, MCP.

---

## 8. Features beyond observability

Only introduced briefly. All fall under LLMOps.

| Feature | Simple points |
|---|---|
| **Monitoring** | Observability = one trace. Monitoring = many traces together (overall health).<br>Tracks latency, token usage, cost, error rate, success rate. Charts: traces per day, latency, error rate, LLM calls, tokens, cost per trace, tool usage.<br>Problems usually show as a pattern across many runs; one slow trace may be a one-off.<br>UI: Monitoring (below Tracing Projects) → select project. Catches issues before users complain. |
| **Alerting** | Set a threshold on a metric (e.g. latency above 5 s); when crossed, the team is notified.<br>Stops silent degradation in production. UI: Monitoring → Alerts. |
| **Evaluation** | Why: LLMs are probabilistic, so prompt, model or retriever changes alter outputs. You must check a new version is really better before deploying.<br>Measures quality systematically and repeatably, tracks it over time.<br>Use golden datasets (known expected outputs) or metrics like faithfulness, relevance, conciseness.<br>Methods: LLM as a judge, semantic similarity, custom Python evaluators. Offline and online.<br>Prebuilt evaluators: hallucination, conciseness, code checker; or write your own. UI: project → Evaluators tab. |
| **Prompt experimentation** | Prompting is its own field (prompt engineering). One try in a chat app proves nothing.<br>A/B test prompts on the same dataset, track metrics, keep history of what worked.<br>Playground (Prompt Engineering): set prompt, output schema, evaluation criteria, and try the same prompt on different models. |
| **Prompt versioning** | Store and version prompts, collaborate with teammates. Public prompts via LangChain Hub. |
| **Datasets & annotation** | Evaluation needs a standard dataset (public or your own). LangSmith helps build datasets for evaluation and fine-tuning.<br>Manual annotation: label whether the LLM response was right or wrong. Dataset versioning; reuse across projects in an account.<br>Workflow: on a trace click Add to dataset → becomes a row → annotate. Build common questions with expected answers to test future versions.<br>UI: Evaluation → Datasets & Experiments. |
| **User feedback** | Capture thumbs up/down, ratings or custom feedback in production.<br>Logged with the trace of that exact output. Monitoring shows feedback scores across traces (overall sentiment). Helps improve the system. |
| **Collaboration** | Share a trace link and a teammate sees the exact same trace (no more email screenshots).<br>Prompt experiments are versioned; invite collaborators; build and share custom dashboards. Great for large teams. |

> **Don't mix up:** Observability = debug one trace · Monitoring = health across many traces · Alerting = notify when a metric crosses a limit · Evaluation = measure and compare output quality.

---

## 9. Cheat sheet

### Key terms

| Term | Meaning |
|---|---|
| Observability | Understanding internal state from outputs (logs, metrics, traces). |
| Non-deterministic | Same input can give different outputs. Core reason LLM apps are hard to debug. |
| LangSmith | Platform to debug, test and monitor AI apps. |
| Project / Trace / Run | App / one execution of app / one execution of a component. |
| `@traceable` | Makes a normal Python function show up as a run. |
| Thread | Group of traces (turns) of one conversation; made by passing `thread_id` / `session_id` / `conversation_id` in metadata. |
| Tags / Metadata | Labels / key-value details on traces and runs; make them searchable. |
| `run_name` | Custom name for a trace or run (in config or `@traceable(name=...)`). |
| Retriever / Generator error | Wrong documents fetched vs LLM/prompt answering badly. |
| Monitoring / Alerting | Aggregated metrics across traces / notification on a limit crossed. |
| LLM-as-a-judge | One LLM scores another LLM system's outputs. |
| LLMOps | Field covering monitoring, evaluation, prompt experiments, datasets, feedback, collaboration. |

### Top points to remember

1. LLM apps fail silently, so you need step-level visibility for latency, cost and hallucination.
2. Non-determinism is the root reason observability is essential.
3. Setup = API key + `.env` variables. No code change for LangChain/LangGraph.
4. Project = app, Trace = one execution, Run = one component (LangGraph: node = run).
5. One project per app; set it in `.env` or via `os.environ["LANGCHAIN_PROJECT"]` (code wins).
6. Add tags, metadata and `run_name` via `config` in `invoke`.
7. Only Runnables are auto-traced; use `@traceable` for plain Python, and wrap the app in a top-level function for one trace.
8. In RAG, trace every step to separate retriever vs generator errors.
9. Save and reuse the vector index; step timing reveals such flaws.
10. In agents, see the thought → action → observation loop and total cost/latency.
11. For chatbots, put a thread/session/conversation ID in metadata (plus `configurable`) to get Threads; set `run_name` like `chat_turn`.
12. Beyond tracing: monitoring, alerting, evaluation, prompt experiments, datasets, feedback, collaboration (LLMOps).
