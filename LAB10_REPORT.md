# Lab 10: Agentic AI with CrewAI — Lab Report

**Model used:** `groq/openai/gpt-oss-120b` (via CrewAI + LiteLLM)  
**Search tool:** `SerperDevTool` (validated in Step 3)

---

## Assignments (from Lab 10 Slides)

### 1. CrewAI: Agent vs. Single LLM Call (5 lines)
1. A **single LLM call** takes one prompt and returns one response with no persistent role, tools, or multi-step workflow.
2. A **CrewAI Agent** is an autonomous unit with a defined `role`, `goal`, `backstory`, and optional `tools` (e.g., `SerperDevTool`).
3. Instead of solving everything in one shot, agents **reason, call tools, observe results, and iterate** (`max_iter`).
4. In a **Crew**, multiple specialized agents (e.g., Researcher → Writer → Editor) collaborate sequentially or hierarchically.
5. Each task's output automatically becomes context for the next agent, producing higher-quality, structured results.

### 2. Two Agents: Crew Diagram (Researcher → Writer)
```
+-------------------+       Research Report        +-------------------+
|  Senior           |  (trends, audience, outline, |  Senior           |
|  Researcher       |   SEO keywords, sources)     |  Writer           |
|  [SerperDevTool]  | ---------------------------> |  [No tools]       |
+-------------------+                              +-------------------+
         |                                                   |
         v                                                   v
   Topic: {topic}                               4-Paragraph Markdown Article
```

### 3. API Keys Security
- All keys (`GEMINI_API_KEY` / `GOOGLE_API_KEY`, `SERPER_API_KEY`, `GROQ_API_KEY`) are stored in `.env` locally (or Colab Secrets on Google Colab) and loaded via `os.environ` / `python-dotenv`.
- `.gitignore` excludes `.env`, `**/.env`, `.venv/`, and `node_modules/` so no secrets are ever committed to GitHub.
- `.env.example` provides a safe placeholder template.

### 4. Agent 1 (Verbose Trace — Step 8, `TOPIC = "Gold price"`)
- **Tool calls observed:** `0` `Using Tool` / `SerperDevTool` lines were emitted in the `groq/openai/gpt-oss-120b` run for `Gold price`; the Researcher answered directly from parametric memory (which caused it to cite an outdated `"early 2024 ... $1,950 per ounce"` figure).
- **Redundancy:** `0` redundant searches were made, but skipping the web search tool highlights why tool-calling enforcement or a Fact-Check Editor is needed when fresh data is required.
- **Output saved:** `output/gold_price.md`

### 5. Agent 2: Temperature `0.0` vs `1.0` (`EX_TOPIC = "manus ai vs v0.app"`)
- **Temperature `0.0`** ([`output/manus_ai_vs_v0_app_temp0.md`](output/manus_ai_vs_v0_app_temp0.md)): More deterministic, structured, and conservative in phrasing (`"The AI-First Duel: Manus AI vs v0.app"`), using `"source 1"` / `"source 2"` references.
- **Temperature `1.0`** ([`output/manus_ai_vs_v0_app_temp1.md`](output/manus_ai_vs_v0_app_temp1.md)): More creative and varied in tone (`"The Agentic AI Surge"`, `"action engine"`, `"Choose the Agent That Matches Your Velocity"`), but also introduced stylized citation markers (`【1†L1-L4】`) and stronger claims—showing that higher temperature increases creativity alongside hallucination risk.

---

## In-Lab Exercises (from `Lab10.ipynb`)

- **Exercise 1 (Verbose trace):** Verified `Task Started` → `Agent Started (Senior Researcher)` → `Agent Final Answer` → `Task Completion` → `Senior Writer` → `Task Completion` in Cell 17 (`0` `Using Tool` calls observed).
- **Exercise 2 (Temp 0.0 vs 1.0):** Both runs succeeded and saved to `output/manus_ai_vs_v0_app_temp0.md` and `output/manus_ai_vs_v0_app_temp1.md`.
- **Exercise 3 (No-tool hallucination test):** Ran Researcher with `with_tools=False`; without search, the model invented specific numbers/dates (e.g., `"2024"`, `"14-day free trial"`, `"20% discount"`).
- **Exercise 4 / Extra (Fact-Check Editor Agent):** Added a 3rd `Fact-Check Editor` agent (`context=[t1, t2]`). It flagged unsupported claims from the Writer's draft (such as unverified funding rounds, valuations, and blocked acquisition claims) and produced a corrected, grounded markdown article in `output/manus_ai_vs_v0_app_edited.md`.
