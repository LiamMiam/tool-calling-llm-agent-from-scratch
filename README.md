# A Tool-Calling LLM Agent Without a Framework

> Course project from **Multimodal Intelligent System Design (MISD)**, The University of Tokyo, School of Engineering (Fall 2026), done during my exchange from INSA Lyon.
>
> **What is in this repository:** my report and my results. The assignment's starter code, tests and data pipeline were provided by the course and are **not** published here; The missing components were coded with heavy help from AI coding assistants; my own work was mainly running the experiments, designing the ablations, analysing the results and writing the report.

## Summary
I turned Qwen3.5-2B into the **assistant of a (fictional) research lab** that answers questions and books rooms with 10 tools (member lookup, equipment, bookings, handbook search, calculator), **without any agent framework**, and improved it through measured iterations.

**Components completed in the course framework:** system-prompt construction in the exact Qwen chat template, a **regex tool-call parser** robust to malformed outputs, tool execution with type conversion and error handling (errors are returned to the model as observations), and the **agent loop** (ReAct style). All 37 tests pass.

## Results
| | Dev tasks (40) | Unseen test tasks (60) | Model calls / task |
|---|---|---|---|
| Chatbot (no tools) | 20.0% | – | 1.0 |
| Agent, first draft | 65.0% | 63.3% | 4.0 |
| **Final agent** | **82.5%** | **75.0%** | 4.1 |

Tools triple the success rate, at the price of **44× more prompt tokens** per task: every call re-reads the whole conversation.

## How I improved it
I classified every failure (does not stop, stops too early, wrong arguments, misreads results, does too much…) and changed one thing at a time, keeping a log of what each change fixed and broke:
1. New prompt rules → no net gain (+3 / −4).
2. Repeated calls flagged as a tool error → ignored by the model.
3. The same instruction sent as a **user message** → **+6 tasks, no regression, 20% cheaper**: inside a tool response it just continues the greedy repetition pattern, as a user message it breaks it.
4. A new tool, `find_free_rooms` → +2 tasks.

About two thirds of the dev gain carried over to the unseen test set. I also documented the regressions my own rules caused (e.g. the agent cancelling someone else's booking to free a room).

## Experiment: what the model reads about its tools
- Hiding tool descriptions costs only 2 tasks: **tool names carry most of the meaning**.
- Adding **30 distractor tools multiplies token cost by 2.2** and the model calls plausible-sounding wrong tools → with hundreds of tools, relevant tools must be **retrieved** first.

## Report
📄 [`Assignment4_Report.pdf`](Assignment4_Report.pdf) · results summary: [`results/summary.json`](results/summary.json)

**Skills:** LLM agents · tool / function calling · ReAct · prompt engineering · evaluation (dev/test split, error analysis) · cost analysis

---
Liam Le Touzé — final-year Computer Science engineering student, INSA Lyon · exchange student, The University of Tokyo
