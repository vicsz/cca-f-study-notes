# Claude Certified Architect – Foundations (CCA-F)
### Exam Study Notes & Prep Guidance

These are study notes for the **Claude Certified Architect – Foundations (CCA-F)** certification from Anthropic.

This is **not a memorization test about Claude features**. It is a **scenario-based architecture judgment exam** built around realistic production use cases. Questions drop you into a broken or risky situation and ask what you should **design, limit, validate, escalate, or simplify**. The single most repeated lesson from passers: the real skill being tested is choosing the **smallest safe architecture that works**, not the fanciest one.

The difficulty comes less from recall and more from **reasoning through tradeoffs** — least privilege, single responsibility, validation before risky actions, fallback/escalation paths, and context management. Daily Claude Code users report the biggest risk is **false confidence**: hands-on usage is necessary but not sufficient, because the exam rewards *why* certain architectures are safer, not whether you can name a feature.

> **Naming note:** The official guide title is *"Claude Certified Architect – Foundations Certification Exam Guide."* Anthropic also uses *"Claude Certified Architect, Foundations."* The community overwhelmingly uses **CCA-F** as shorthand. All refer to the same certification.

> **Currency note:** Public references point to **Exam Guide Version 0.1**, and the exam is new and still evolving. Anthropic's platform docs move fast (model releases, prompt caching, structured outputs, mid-conversation system messages). The exam therefore tests **durable architectural ideas** more than bleeding-edge feature minutiae. Verify volatile details (exact model names, price, registration) close to your exam date.

---

## Exam Facts (verify before booking)

| Item | Value | Confidence |
|---|---|---|
| Format | **60 multiple-choice questions** | High (community + guide mirrors) |
| Time | **120 minutes** | High |
| Structure | **4 scenarios selected from a pool of 6**, ~**15 questions per scenario** | High (community-repeated) |
| Scoring | **Scaled 100–1000**, **pass mark 720**, pass/fail reporting | High (official guide snippet + mirrors) |
| Core technologies in scope | **Claude Code, Claude Agent SDK, Claude API, Model Context Protocol (MCP)** | Confirmed (official guide snippet) |
| Delivery | **Online-proctored via ProctorFree** | Community-repeated |
| Results | **Not instant** — days to ~1 week+ commonly reported | Community/secondary |
| Cost | **~$99 list** (volatile; some partner free/discount access reported) | Weak — verify in checkout |
| Access | Currently tied to **Anthropic Partner Network** / partner email identity | Strong but evolving |

**Registration flow (as publicly described):** sign up / log in to **Anthropic Academy** (Skilljar) with a partner-company email → complete prerequisite courses → submit access attestation / access request → receive Anthropic Education confirmation email → schedule and pay if required → install/set up **ProctorFree** → launch the proctored exam.

### The six published scenarios (pool of 6, you get 4)

| Scenario | What it centers on |
|---|---|
| Customer Support Resolution Agent | Agent loops, MCP-backed tools, escalation to humans |
| Code Generation with Claude Code | CLAUDE.md, plan mode, coding workflows |
| Multi-Agent Research System | Coordination patterns, context & error propagation |
| Developer Productivity with Claude | Agent SDK + built-in tools + MCP |
| Claude Code for Continuous Integration | CI/CD, code review, actionable feedback |
| Structured Data Extraction | JSON schema validation, edge cases, downstream integration |

### Domain weights

| Domain | Weight | Why it matters |
|---|---|---|
| **1. Agentic Architecture & Orchestration** | **27%** | Highest weight; single vs subagent vs multi-agent, orchestration tradeoffs |
| **2. Prompt Engineering & Structured Output** | **20%** | System prompts, schema enforcement, validation |
| **3. Claude Code Configuration & Workflows** | **20%** | CLAUDE.md, hooks, skills, subagents, plan mode |
| **4. Tool Design & MCP Integration** | **18%** | Tool schemas, boundaries, MCP primitives |
| **5. Context Management & Reliability** | **15%** | Context control, stop reasons, fallback, failure handling |

> The reliability/control concepts in Domain 5 (validation, context control, tool boundaries, failure handling) **infect every domain**. Treat them as cross-cutting, not as 15% of isolated trivia.

---

## How to Prepare (High-Level Strategy)

The highest-return path reported by passers:

1. **Learn the exam blueprint and scenario frames cold** — start with the official exam guide; it defines scope, domains, and scenario framing.
2. **Drill architecture principles** that recur across domains: least privilege, single responsibility, validation before risky actions, human review, fallback paths, context management.
3. **Use the official practice exam diagnostically** — for *reasoning patterns and answer explanations*, not answer recall. It can make the real exam feel easier than it is.
4. **Build a few tiny labs** that force judgment calls: single-agent vs subagent, strict JSON/schema enforcement, tool schema design, MCP boundary design, context-reduction patterns, Claude Code workflow controls.
5. **Debrief, don't re-read.** For each practice question, explain *why the correct answer wins and why each distractor violates a principle.* This exact method is repeatedly recommended.

**The safest reasoning order for any scenario question:**

1. What is the **actual business goal**?
2. What is the **risk level**?
3. What is the **smallest architecture** that satisfies the goal?
4. Where should **responsibility** live: prompt, tool, validation layer, human, or separate agent?
5. What permissions are **minimally necessary**?
6. What is the **validation / fallback / escalation** path?

---

## The Distractor Pattern (read this twice)

Across firsthand reports, wrong answers are consistently the ones that are **too broad, too automatic, too powerful, too complex, or insufficiently validated**. Correct answers tend to *feel* reasonable, efficient, and balanced — not maximally conservative and not maximally automated.

**Words that often make an option wrong:** "always," "automatically," "full access," "without review," "single tool that does everything," "most powerful model," "multi-agent" (when a single agent works).

| If an option says... | Suspect it because... |
|---|---|
| "...with full/admin access just in case" | Violates **least privilege** |
| "...automatically performs the action" (high-risk action) | Skips **human review / validation** |
| "...one tool that fetches, decides, modifies, submits, and notifies" | Violates **single responsibility** |
| "...spin up multiple agents to..." (simple task) | **Over-engineering**; prefer single agent |
| "...the most powerful model for everything" | Ignores **cost/latency tradeoff** and effort tuning |
| "...trust the model's JSON output" | Skips **schema validation** |
| "...paste the entire corpus into the prompt" | Ignores **context as a scarce resource** / RAG |

> Mantra for the whole exam: **smallest safe design, narrowest permission, explicit validation, human review when risk is real.**

---

## Glossary — Core Concepts

- **Foundation Model / LLM** – Large pre-trained model (Claude) that takes text (and sometimes images) as input and generates text output; adapted to many tasks via prompting, tools, and context rather than retraining.
- **Token** – Unit of text the model processes. **Cost, latency, and limits all scale with tokens** (input + output + thinking + tool definitions all count).
- **Context Window** – The model's **working memory**: everything it can reference for one response (system prompt, all messages, tool results, documents, tool definitions) **plus** the output it generates. Not an infinite truth buffer.
- **Context Rot** – Accuracy and recall **degrade as token count grows**. More context is *not* automatically better; curating what's in context matters as much as how much fits.
- **Prompt** – Input instructions and content provided to Claude.
- **System Prompt** – Sets role, behavior, constraints, and output expectations; applies from turn one.
- **Extended / Adaptive Thinking** – Claude reasons internally before answering. Improves quality on multi-step hard tasks but adds latency/cost. **Adaptive thinking** lets Claude allocate its own thinking budget dynamically.
- **Effort parameter** – On recent Opus/Sonnet models, trades intelligence for latency/cost **within a single model**. **Tuning effort is often a better lever than switching models.**
- **Tool / Function Calling** – Claude decides *when* to call a tool based on the request and the tool's description, emits a structured call, you execute it and return the result.
- **MCP (Model Context Protocol)** – Open standard for connecting AI apps to external systems (data, tools, workflows). The "USB-C port for AI."
- **Agent** – An LLM in a loop with tools and context management, pursuing a goal across multiple steps.
- **Subagent** – A specialized worker running in its **own context window** with its own prompt, tools, and permissions; used for side tasks and **context isolation**.
- **RAG (Retrieval-Augmented Generation)** – Retrieve relevant external evidence at query time and ground the answer in it to improve accuracy and reduce hallucination.
- **Structured Outputs** – Constrain Claude's response to a schema (JSON outputs and/or strict tool use) via **constrained decoding** for guaranteed valid, parseable output.
- **Hallucination** – Output that looks coherent but isn't supported by evidence/context. Mitigate with grounding, citations, validation, and human review.
- **Stop reason** – Field on every API response (`end_turn`, `max_tokens`, `tool_use`, `pause_turn`, `refusal`, `stop_sequence`, `model_context_window_exceeded`) that tells you why generation stopped and what to do next.
- **Prompt Caching** – Reuse stable prompt prefixes to cut latency and cost. Cached prefixes **still occupy the context window** — caching changes what you *pay*, not whether tokens count.

---

## Claude Model Family & Model Selection

Model selection on the exam is about matching **capability vs speed vs cost vs effort** to the task — and knowing that **tuning effort or prompts often beats switching models.**

### The three balancing factors (plus a fourth)

- **Capabilities** – what the task actually needs (reasoning depth, long-horizon agentic work, vision).
- **Speed** – latency tolerance of the application.
- **Cost** – budget for dev and production.
- **Effort** – recent Opus/Sonnet models expose an **effort parameter** that trades intelligence for latency/cost *within one model*. Adjust this before model-hopping.

### Two starting strategies

- **Start cheap/fast (e.g. Haiku tier):** best for prototyping, tight latency, cost-sensitive, high-volume straightforward tasks. Upgrade only if a specific capability gap appears.
- **Start most capable (Opus tier):** best for complex reasoning, high-autonomy agentic/coding work, accuracy-over-cost tasks. Optimize down later by lowering effort or downgrading models.

### Rule-of-thumb selection

| Requirement | Rule of thumb |
|---|---|
| Hardest reasoning / long-horizon agentic / high-autonomy coding | Pick the **most capable (Opus-tier)** model; optimize for capability first |
| Low latency or low cost, simple-enough task | Prefer **smaller/faster (Haiku-tier)** model |
| Better quality *without* changing models | **Raise effort** (or improve the prompt) before model switching |
| Complex/ambiguous multi-tool reasoning | Stronger model tier **+ better tool descriptions** |
| Fast cheap classification / simple extraction | Smaller model tier |
| Sub-agent tasks | Often a smaller, fast model is sufficient |
| Need current exact model availability | **Check the Models API / docs** — names change faster than certification guides |

> **Exam ROI note:** Memorizing exact model release names is **low value** — selection *logic* (capability/speed/cost/effort tradeoffs) matters far more than release trivia. Don't lose study time to volatile model names.

**Deciding whether to upgrade:** build benchmark/eval tests for your use case, run your real prompts/data, compare accuracy, quality, and edge-case handling, then weigh performance against cost.

---

## Domain 2 — Prompt Engineering & Structured Output (20%)

### Prompt engineering basics

| Topic | What to remember |
|---|---|
| **System prompt** | Sets role, behavior, constraints, output expectations; applies from turn one |
| **User message** | Carries the task and context; scenario questions often hinge on a **missing constraint** here |
| **Effective prompting** | Clarity, examples, XML/structure, request thinking *only when needed*, prompt chaining for complex tasks |
| **Extended thinking** | Use for multi-step hard tasks; improves quality but adds latency/cost |
| **"Be careful" prompts** | **Weak control.** Prefer explicit criteria, examples, validation, or code-enforced rules |

### System prompts, developer instructions, user messages

| Pattern | What to remember |
|---|---|
| **Top-level system prompt** | Best for instructions that should apply from turn one |
| **Mid-conversation system message** | Same authority as top-level system, but can be injected later **while preserving earlier prompt-cache hits** |
| **Tool-use system prompt** | When tools are passed, the API **constructs** a system prompt from tool definitions + config + your system prompt |
| **Claude Code persistent instructions** | `CLAUDE.md` gives persistent project/team/org instructions read at session start |

> **Exam trap:** "Instructions change late in a long conversation" → use a **mid-conversation system message** (preserves cache) rather than rebuilding the whole system prompt.

### Structured outputs (high-yield)

Structured outputs constrain Claude to a schema via **constrained decoding**. Two complementary features, usable independently or together:

- **JSON outputs** (`output_config.format`) – guarantees Claude's *response* is valid JSON matching your schema.
- **Strict tool use** (`strict: true`) – guarantees *tool inputs* validate against the tool's JSON Schema.

| Need | Use |
|---|---|
| Must return strict JSON / "downstream parser breaks" | **Structured Outputs (JSON outputs)** |
| Exact schema match on tool arguments | **Strict tool use** (`strict: true`) |
| Guaranteed tool call **and** valid args | `tool_choice: any` + `strict: true` |
| Prompt-only "JSON mode" | **Lower assurance** than true structured outputs; fine for low-stakes only |
| Business-critical extraction | Structured output **+ validation loop + retry or human review** |

**What guarantees still don't cover (know these):**
- **Refusals** (`stop_reason: "refusal"`) — output may not match schema; you're still billed; returns HTTP 200.
- **`max_tokens`** truncation — output may be incomplete; retry with higher `max_tokens`.
- **Property ordering** — required properties appear first, then optional (mark all required if order matters).
- **HIPAA caveat** — don't put PHI in schema property names, enums, consts, or patterns (schemas are cached separately).
- **Incompatible with** Citations and message prefilling. Works with batch, streaming, token counting.

> **Exam framing:** "Output inconsistent" → **examples + explicit criteria + validation**. "Must match schema" → **structured outputs**, not better prose instructions.

---

## Domain 4 — Tool Design & MCP Integration (18%)

### Tool use core model

- Claude decides **when** to call a tool based on the request + the **tool description**.
- The **tool description is the single most important lever** for tool performance — be detailed about what the tool does, when to use it (and when *not* to), what each parameter means, and caveats. Aim for 3–4+ sentences per tool.
- `input_schema` (JSON Schema) is required; `input_examples` help for complex/nested/format-sensitive inputs.

### Tool definition best practices (exam-relevant design judgment)

| Principle | Detail |
|---|---|
| **Detailed descriptions** | Most important factor; explain behavior, usage boundaries, and parameters |
| **Single responsibility** | Keep each tool's job narrow. A tool that "fetches + decides + modifies + submits + notifies" is an **anti-pattern** → split it |
| **Consolidate *related* operations** | Group `create/review/merge` into one tool with an `action` param rather than many near-duplicate tools — fewer, more capable tools reduce selection ambiguity |
| **Namespacing** | Prefix names by service (`github_list_prs`, `slack_send_message`) so selection stays unambiguous as the library grows |
| **High-signal responses** | Return only fields Claude needs + stable identifiers (slugs/UUIDs); bloated responses waste context |

> Reconcile the two "size" rules: **split by responsibility**, but **consolidate near-duplicate operations on the same resource**. The goal is clear boundaries and low selection ambiguity — not the most tools or the fewest tools.

### `tool_choice` control

- `auto` (default when tools present) – Claude decides whether to call a tool.
- `any` – must use *some* tool.
- `tool` – force a specific tool.
- `none` (default when no tools) – no tools.
- `any`/`tool` **prefill** the assistant turn, so no natural-language preamble. They're **incompatible with extended thinking** (only `auto`/`none` work there).

### Model Context Protocol (MCP)

- **MCP** is an open standard that lets agents call external systems (data, tools, workflows) through a **consistent interface** — agents speak "tools," not raw REST.
- **Three primitives** (know the distinction — a stated exam blind spot):
  - **Tools** – *model-controlled* actions/functions Claude can invoke.
  - **Resources** – *application-controlled* data/context exposed to the model (files, records).
  - **Prompts** – *user-controlled* reusable prompt templates/workflows.
- MCP standardizes **interfaces, not compute/orchestration**. Each MCP server is deployed independently on compute matching the tool's workload.

**Design rules:**
- Put an **MCP boundary in front of external or fragile APIs** (rate limits, strict schemas, side effects); validate arguments **before** the external call.
- Avoid letting agents call raw REST directly.
- One MCP server per tool or closely related toolset → clear boundaries and blast-radius control.

| If you see... | Think... |
|---|---|
| Agent should call a strict/mutable external API | Place an **MCP tool boundary** in front; validate args first |
| "Team wants one magical tool that does everything" | **Split tools by responsibility** |
| "Need ambiguous multi-tool reasoning" | Stronger model tier **+** better tool descriptions |
| Distinguishing MCP tools vs resources vs prompts | model-controlled / app-controlled / user-controlled |

---

## Domain 3 — Claude Code Configuration & Workflows (20%)

This domain trips up daily Claude Code users who configure things *informally*. Know the **control surfaces** precisely.

| Surface | What it is / when to use |
|---|---|
| **`CLAUDE.md`** | Persistent project/team/org instructions read at session start. Scope and persistence mechanics are a common blind spot — know what it does and doesn't carry |
| **Plan mode** | Claude proposes a plan before acting; good for review-before-execute and risky/coding workflows |
| **Subagents** | Specialized workers in their **own context window**, with their own system prompt, **restricted tool access**, and independent permissions. Use for side tasks (research, logs, file sweeps) that would flood the main context; returns only a summary. **Not the default** — use for specialization/context isolation |
| **Skills** | Packaged, reusable procedures/checklists (instructions + optional scripts). Use when you keep reusing the same procedure — **packaged instructions beat repeating prompts** |
| **Hooks** | Run automation/guardrails at lifecycle events: block risky edits, re-inject context, auto-format, audit changes. These are the **control/guardrail surface** for Claude Code |

**Mental model — which surface for which need:**

| Need | Surface |
|---|---|
| Persistent project context & conventions | `CLAUDE.md` |
| Repeated checklist / standard operating procedure | **Skill** (not repeated prompts) |
| Guardrails: block edits, enforce format, audit | **Hooks** |
| Side task floods main context with logs/search | **Subagent** (context isolation) |
| Review before executing risky changes | **Plan mode** |
| Safer automation in CI/CD | Narrow scope + structured outputs + review gates + minimize false positives |

> **Exam trap:** know **skills vs hooks vs system-prompt flags** — they are distinct. Skills = reusable procedure; hooks = lifecycle guardrails/automation; system prompt/`CLAUDE.md` = instructions.

---

## Domain 1 — Agentic Architecture & Orchestration (27%, highest weight)

This is the biggest domain and the highest-ROI study target. The recurring judgment call is **single agent vs subagent vs multi-agent**, and the recurring trap is **over-engineering**.

### Agent building blocks

| Concept | Notes |
|---|---|
| **Claude Agent SDK** | Gives Claude Code's tools, agent loop, and context management as a **library** for building your own agents |
| **Streaming input mode** | Recommended for **interactive / long-lived** Agent SDK experiences |
| **Subagents** | For **specialized side tasks and context isolation** — not the default architecture |
| **Tools + loop + context** | An agent = model in a loop with tools and managed context, pursuing a goal |

### Single vs subagent vs multi-agent (decision tree)

- **Default: a single agent.** Add structure only when the task demands it.
- **Add a subagent** when a side task (research, log scanning, broad file reads) would **flood the main context** with output you won't reuse — isolate it, return only the summary.
- **Go multi-agent** only for genuine **specialization or parallel independent workstreams** with coordination needs. It adds **context- and error-propagation** complexity, so justify it.

> **Domain 1 trap pattern:** the answer that "spins up multiple agents" or "one mega-agent that does everything" is usually wrong unless complexity is explicitly justified. **Smallest architecture that satisfies the goal wins.**

### Multi-agent coordination patterns (recognize them)

- **Orchestrator** – breaks a task down and delegates to specialized agents.
- **Router** – routes work to the appropriate specialized agent.
- **Synthesizer** – merges outputs from multiple agents.
- **Prompt chaining** – sequence of LLM calls with intermediate prompts and optional conditional **gates**.
- **Evaluator/optimizer** – one model grades or improves another's output.

### Customer-support / agent-loop scenario cues

- Agent loop + MCP-backed tools + **escalation to humans** for risky or low-confidence cases.
- Keep tool permissions narrow; validate before actions that touch money or customers; provide a clear **human escalation** path.

---

## Domain 5 — Context Management & Reliability (15%, cross-cutting)

### Context windows & token management

| Topic | Notes |
|---|---|
| **Context window** | Working memory, not an infinite truth buffer. Everything counts: system prompt, all messages, tool results, documents, **tool definitions**, and the generated output (incl. thinking) |
| **Bigger context** | Helpful but **not automatically better** — **context rot** degrades recall as tokens grow |
| **Context awareness** | Some models track their **remaining token budget** automatically and manage long tasks against it |
| **Prompt caching** | Reuse stable prefixes to cut latency/cost; default ~5-min cache, optional longer. Cached tokens **still occupy** the window |
| **Token counting** | Use the token-counting API to plan large prompts and tool definitions before sending |
| **Compaction** | Server-side summarization of earlier conversation so it can continue past the limit |
| **Context editing** | Tool-result clearing and thinking-block clearing to reclaim space in agentic loops |
| **When context blows up** | Summarize, compact, chunk the work, or **move side work to a subagent** |
| **Tool-context reduction** | Defer tool definitions (tool search) so unused tool schemas don't sit in context |

### Reliability: stop reasons & fallback (high-yield)

Every response has a `stop_reason`. **Always check it** and branch:

| `stop_reason` | Meaning | What to do |
|---|---|---|
| `end_turn` | Finished naturally | Use the response |
| `max_tokens` | Hit your token limit | Raise `max_tokens` or continue |
| `stop_sequence` | Hit a custom stop sequence | Read which one fired |
| `tool_use` | Claude is calling a tool | Run tool, return `tool_result` |
| `pause_turn` | Server-tool loop hit its iteration limit (default 10) | Send the assistant content back to continue |
| `refusal` | Claude declined (safety) | Returns HTTP 200, you're billed; **retry on a fallback model** / rephrase |
| `model_context_window_exceeded` | Filled the context window | Treat as truncated; handle gracefully |

### Reliability design patterns

- **Validate outputs** (schema checks, structured outputs) instead of trusting model output once.
- **Provide fallback / human escalation** for high-risk or low-confidence cases.
- **Handle refusals and stop reasons** explicitly; **reset/rephrase context** if the model refused mid-stream.
- **Retry & backoff** for transient failures; graceful degradation over hard failure.
- **Separate** short-term context, external persistence/retrieval, tools, and control logic — don't blend them into one mega-component.

> **Exam mantra for Domain 5:** check stop reasons, validate outputs, provide fallback/human escalation, and treat **context as a scarce resource**.

---

## Retrieval & RAG

| Topic | Notes |
|---|---|
| **RAG purpose** | Ground answers in external evidence to improve accuracy and relevance and reduce hallucination |
| **Better RAG answers** | Return **search results with source attribution** and let Claude **cite** them |
| **Search-before-answer** | For company docs, expose **searchable resources + citations**, not a giant pasted corpus |
| **Anthropic embeddings** | Anthropic does **not** offer its own embedding model — use a third-party/provider embedding model |
| **Citations feature** | Have Claude cite provided documents (note: incompatible with structured-output JSON mode) |

> **Exam framing:** "Reduce hallucinations over internal docs" → **RAG + source attribution + evals**, not a bigger model or a longer prompt.

---

## Evaluation & Testing

| Topic | Notes |
|---|---|
| **Success criteria** | Must be **specific, measurable, achievable, relevant** |
| **Evals** | Test prompts and workflows under **realistic scenarios**, not only happy paths |
| **Best review habit** | For each wrong answer, explain why the correct one works and **why each distractor fails** |
| **Model/upgrade decisions** | Build a benchmark eval set first; it's the most important step before switching models |

> A good eval set is the prerequisite for every "should I upgrade / change models / change prompts" decision.

---

## Safety, Privacy, Enterprise, Latency & Reliability

| Topic | Last-day review note |
|---|---|
| **Constitutional AI** | Claude's behavior is shaped by Anthropic's constitution and safety training |
| **Refusals** | Handle `stop_reason: "refusal"` correctly; refusals and fallback are a **design concern**, not just an edge case |
| **API data handling** | **Zero Data Retention (ZDR)** available; **HIPAA-ready** API access available with a **BAA** |
| **Training use** | API content is **not used for model training without express permission**; consumer Claude settings differ from API/enterprise |
| **Rate / spend limits** | Both matter — architecture should consider **RPM/TPM** and budget ceilings |
| **Low-latency patterns** | Smaller models, shorter prompts, caching, streaming, simpler tool paths |
| **Reliability control** | Check stop reasons, validate outputs, provide fallback / human escalation |

> **Enterprise trap:** don't assume **consumer defaults equal enterprise controls**. For privacy assurances, verify **retention mode, ZDR, HIPAA/BAA, and workspace limits**.

### Identity / governance intuition

- Least privilege everywhere: grant the **narrowest permission** that satisfies the task; "read-only is enough" → **don't grant write access**.
- High-risk or money-/customer-impacting actions → **human review + narrow permissions + validation**.
- Keep automation **auditable**; prefer guardrails (hooks, validation) over trusting prompts alone.

---

## Master Rules-of-Thumb Table

| If you see this in the requirement or symptom | Think this first | Why |
|---|---|---|
| "Strict JSON," "must match schema," "downstream parser breaks" | **Structured Outputs / strict tool use** | Guaranteed schema conformance beats prompt-only formatting |
| "Reduce hallucinations over internal docs" | **RAG + source attribution + evals** | Grounding and measurement are the reliability answer |
| "High-risk action," "money movement," "customer-impacting" | **Human review + narrow permissions + validation** | Repeated exam pattern |
| "Read-only is enough" | **Do not grant write access** | Least privilege |
| "One magical tool that does everything" | **Split tools by responsibility** | Single responsibility wins |
| "Need better results, same model" | **Tune prompt / effort / evals** before model hopping | Effort is often the better lever |
| "Fastest cheap classification / simple extraction" | **Smaller model tier** | Cost/speed/capability tradeoff |
| "Ambiguous multi-tool reasoning" | **Stronger model + better tool descriptions** | Complex tool use benefits from both |
| "Output inconsistent" | **Examples + explicit criteria + validation** | Prompting + evals + validation |
| "Context window fills up" | **Summarize, compact, chunk, or subagent** | More context isn't always better |
| "Same huge system prompt every request" | **Prompt caching** | Cheaper + faster |
| "Instructions change late in a long conversation" | **Mid-conversation system message** | Preserves previous cache hits |
| "Need reliable citations from your own KB" | **Search-result content blocks** | Designed for RAG with citations |
| "Option sounds powerful and automated" | **Suspect it** | Over-automation is a known trap |
| "Option says always / automatically / full access / without review" | **Re-read it skeptically** | Those words often make options wrong |
| "Need guardrails in Claude Code workflow" | **Hooks, protected permissions, CLAUDE.md, skills** | These are the control surfaces |
| "Repeated checklist / standard operating procedure" | **Skill** instead of repeating prompts | Reusable procedural instructions |
| "Side task will flood main context with logs/search" | **Subagent** | Context isolation |
| "Need batch/offline throughput" | **Message Batches + prompt caching** | Async throughput, not low latency |
| "Need enterprise privacy assurances" | **Verify retention mode, ZDR, HIPAA/BAA, workspace limits** | Consumer defaults ≠ enterprise controls |
| "Model refused mid-stream" | **Reset/rephrase context before continuing** (or fallback model) | Documented behavior |
| "Architecture needs memory" | **Separate short-term context from external persistence/retrieval** | Maps to exam traps |
| "Need deterministic classification" | **Constrained output + examples + tests** | Reliable classification = prompt + validation + eval |
| "Need safer automation in CI/CD" | **Narrow scope + structured outputs + review gates + minimize false positives** | Matches an official scenario |
| "One answer is much more complex than the others" | **Often wrong unless complexity is explicitly justified** | Avoid over-engineering |
| "Unsure between single agent and multi-agent" | **Default single agent; subagents only for specialization/context separation** | Community + docs bias |

---

## Common Anti-Patterns & Troubleshooting

| Symptom / anti-pattern | Likely fix |
|---|---|
| One tool does fetch + decide + modify + submit + notify | **Split responsibilities** |
| Agent has broad permissions "just in case" | **Reduce to least privilege** |
| Small problem solved with a multi-agent answer | **Simplify; avoid over-engineering** |
| Trusting model output once | **Add validation, schema checks, or human review** |
| Context thrashing in Claude Code | **Read smaller chunks, compact, subagent, or clear context** |
| Pasting an entire corpus into the prompt | **Expose searchable resources + citations (RAG)** |
| Re-pasting the same standard procedure each time | **Make it a Skill** |
| Rebuilding the whole system prompt mid-conversation | **Use a mid-conversation system message** (keeps cache) |

### What Claude Code power users still miss (study these)

`CLAUDE.md` scope & persistence · skills vs hooks vs system-prompt flags · MCP **resources/prompts/tools** distinction · strict schema enforcement · prompt caching · stop reasons & refusal recovery · enterprise data-handling options · evaluation discipline.

---

## Study Plan

### Recommended resource order

**Official exam guide → official practice exam → Anthropic docs + short labs → one hard community mock → group/self debrief → final cram.**

Spend most of your hours **arguing through realistic answer choices** and building a few small labs — not passively reading. If you study one thing deeply, make it **why certain architectures are safer and simpler**, not how to recite product features.

### Tiny labs that force judgment (highest learning ROI)

| Lab | What it teaches |
|---|---|
| JSON extraction + schema validation loop | Structured outputs / retry / human review |
| Read-only vs write-capable tool design | Least privilege & tool boundaries |
| Single-agent vs subagent research | Over-engineering vs context isolation |
| `CLAUDE.md` + skill + hook workflow | Claude Code configuration realism |
| RAG answer with citations | Retrieval grounding + provenance |
| `stop_reason` / fallback handling | Reliability design |

### Using Claude itself to study

Use Claude as a tutor and **adversarial reviewer**, not a summarizer:

- "Generate 8 original CCA-F-style scenario questions on [domain] (no real exam questions) and explain why each distractor is wrong."
- "Given this architecture, identify the least-privilege failure, the over-engineering risk, and the missing validation step."
- "Turn this topic into a one-page whiteboard brief for architects."
- "Quiz me Socratically — don't reveal the answer until I defend my choice."

### Avoiding false confidence

- Always do at least one **120-minute timed run**.
- Annotate each answer: **confident / unsure / guessed**.
- **Never review only the correct answer** — review every distractor.
- Repeated misses on **permissions, validation, or simplicity** = serious weakness; fix before booking.
- Community comfort heuristic (unofficial): don't sit the real exam until practice scores sit comfortably high (~**850–900** is a commonly cited band).

### What NOT to waste time on

Memorizing volatile model-release names · generic "intro to AI" content · low-quality question banks/dumps · passive video watching without scenario debriefs · deep implementation details unlikely to change architectural choices.

---

## Useful Links

### Official & near-official
- **Official Exam Guide (PDF, includes practice questions)** — https://everpath-course-content.s3-accelerate.amazonaws.com/instructor%2F8lsy243ftffjjy1cx9lm3o2bw%2Fpublic%2F1773274827%2FClaude+Certified+Architect+%E2%80%93+Foundations+Certification+Exam+Guide.pdf
- Anthropic Partner Network Learning Path — https://anthropic.skilljar.com/page/claude-partner-network-learning-path
- Claude 101 — https://anthropic.skilljar.com/claude-code-101
- Building with the Claude API — https://anthropic.skilljar.com/claude-with-the-anthropic-api
- Claude Code in Action — (Anthropic Academy / Skilljar)
- Introduction to Model Context Protocol — https://anthropic.skilljar.com/introduction-to-model-context-protocol

### High-value community prep
- claudecertifiedarchitects.com — module overviews
- Paul Larionov GitHub study guide — https://github.com/paullarionov/claude-certified-architect/blob/main/guide_en.MD
- Olivier Alter 77-question practice repo — https://github.com/OlivierAlter/Claude-Certified-Architect-Foundations-Certification-Exam
- Tutorials Dojo CCA-F study guide & booking walkthrough — https://tutorialsdojo.com/cca-f-claude-certified-architect-foundations-study-guide/
- Claude Certification Guide — https://claudecertificationguide.com/

---

## One-Line Cram Mantras

- **Smallest safe design. Narrowest permission. Explicit validation. Human review when risk is real.**
- More context is **not** automatically better (context rot).
- Tune **prompt / effort** before switching models.
- **Structured outputs** for guarantees; prompting alone is not a guarantee.
- Tool **descriptions** are the most important tool lever; keep each tool **single-responsibility**.
- **Default to a single agent**; subagents for context isolation; multi-agent only when justified.
- Always check **`stop_reason`**; design the **fallback/escalation** path.
- If an option sounds **powerful, automatic, or all-access** — suspect it.

*Notes compiled from the official CCA-F exam guide, current Anthropic platform documentation, and firsthand candidate reports. Verify volatile details (price, registration eligibility, exact model availability, current practice-exam access) close to your exam date.*
