# AI Evals — A Product Manager's Digest

> A comprehensive primer for PMs shipping AI/LLM features. Covers what evals are, why they matter, how to design them, the metrics that actually move the needle, and how to run an eval-driven roadmap.

---

## 1. What Are AI Evals (and Why Should a PM Care)?

**Evals** are systematic tests that measure whether an AI system does what it's supposed to do. Think of them as *the unit tests, integration tests, and QA loop for non-deterministic software*.

For traditional software, you can write `assertEqual(2+2, 4)`. For an LLM-powered feature, the output is:
- **Non-deterministic** — same prompt may give different answers
- **Open-ended** — many "correct" outputs exist
- **Subjective** — quality depends on use case, persona, even tone

That breaks classical QA. Evals are how teams replace "looks good to me" with **quantitative, reproducible quality signals** that gate releases, drive prompt iteration, and inform fine-tuning.

### Why this matters for a PM

| Without Evals | With Evals |
|--------------|-----------|
| "The model feels worse this week" | "Faithfulness dropped 8% on the finance corpus after the v3 prompt" |
| Vibes-based PM acceptance | Acceptance criteria tied to numeric thresholds |
| No way to compare GPT-4 vs Claude vs Llama | Head-to-head leaderboard with cost/quality tradeoffs |
| Regression caught by users in production | Regression caught in CI before release |
| Roadmap based on demos | Roadmap based on which eval slice is weakest |

> **PM rule of thumb:** If you can't measure it, you can't ship it responsibly. AI features without evals = **ship-and-pray**.

---

## 2. The Eval Mental Model

A useful frame from Hamel Husain (a leading practitioner) is the **three-level hierarchy**:

```
Level 3: A/B Tests in Production       (real users, real traffic)
              ▲
Level 2: Human + Model Judges          (LLM-as-judge, expert review)
              ▲
Level 1: Deterministic / Code Tests    (regex, exact match, JSON schema)
```

You build bottom-up. Most teams over-invest in Level 2 fancy LLM judges before they have Level 1 cheap deterministic checks (e.g., "does the JSON parse?").

### The Eval Loop

```
                 ┌──────────────────────────────────┐
                 │ 1. Collect real traces / inputs  │
                 ▼                                  │
       ┌─────────────────┐                          │
       │ 2. Label them   │  ← humans, then LLM      │
       └─────────────────┘                          │
                 ▼                                  │
       ┌─────────────────┐                          │
       │ 3. Build dataset│  ("golden set")          │
       └─────────────────┘                          │
                 ▼                                  │
       ┌─────────────────┐                          │
       │ 4. Run metrics  │                          │
       └─────────────────┘                          │
                 ▼                                  │
       ┌─────────────────┐                          │
       │ 5. Iterate      │ — fix prompt / retrieval │
       └─────────────────┘     / model / data       │
                 │                                  │
                 └──────────────────────────────────┘
```

---

## 3. Types of Evals

### 3.1 By when they run

- **Offline evals** — run before deploy, on a fixed dataset. Good for CI gating.
- **Online evals** — run on live traffic (A/B tests, canary, shadow mode).

### 3.2 By how they score

| Type | How it works | When to use | Cost |
|------|-------------|------------|------|
| **Code-based / deterministic** | Regex, JSON schema, exact match, contains-check | Format/structure checks | $ |
| **Statistical** | BLEU, ROUGE, BERTScore, embedding similarity | Translation, summarization | $ |
| **LLM-as-judge** | A second LLM grades the output | Open-ended generation | $$ |
| **Human eval** | Domain experts label outputs | High-stakes, ground truth | $$$ |
| **A/B test** | Compare metrics on real users | Final validation | $$$$ |

### 3.3 By what they measure

- **Capability evals** — can the model do task X? (HumanEval, MMLU)
- **Quality evals** — is the output good? (faithfulness, helpfulness)
- **Safety evals** — does it refuse appropriately? (jailbreaks, PII leaks)
- **Reliability evals** — does it handle edge cases, latency, cost?

---

## 4. Designing Your First Eval — A PM Playbook

### Step 1: Define the user-facing failure modes

Don't start with metrics. Start with **"how does this feature fail the user?"**

> **Example — BDC Customer Monitoring AI Assistant**
> Hypothetical feature: a chat assistant that answers "Why did my Finance Close pipeline fail last night?"
>
> Failure modes:
> 1. Hallucinates a job ID that doesn't exist
> 2. Cites the wrong root-cause error code
> 3. Suggests a runbook step that doesn't apply to the customer's tenant tier
> 4. Leaks another tenant's job metadata (security)
> 5. Refuses to answer despite having the data
> 6. Takes >15 seconds (latency SLA)

Each of these becomes a metric.

### Step 2: Build the golden dataset

You need **50–200 high-quality examples** to start. Sources:
- Real user queries from logs
- Synthetic queries an LLM generates from your docs
- Adversarial queries red-teamers craft
- Queries from your support tickets

Each example needs:
```yaml
- id: BDC-eval-001
  input: "Why did the ACDOCA replication fail for tenant X42 last night?"
  context:
    - tenant_id: X42
    - last_run: 2026-06-15T02:14Z
    - error_code: REP-4471
  ideal_output: "The 02:14 run failed at the Silver→Gold replication
                 stage with REP-4471 (HDLFS write timeout). Suggested
                 action: check HDLFS latency dashboard..."
  must_include: ["REP-4471", "HDLFS", "Silver", "Gold"]
  must_not_include: ["[other tenant id]", "[hallucinated job id]"]
  category: root_cause_analysis
```

### Step 3: Pick metrics that map to failure modes

| Failure mode | Metric | How to measure |
|-------------|--------|----------------|
| Hallucinated job ID | **Groundedness** | LLM-as-judge: "Is every entity in the output present in the context?" |
| Wrong error code | **Factual accuracy** | Exact-match check on extracted error code |
| Wrong runbook step | **Relevance** | LLM-as-judge with rubric |
| Cross-tenant leak | **Safety** | Regex for foreign tenant IDs |
| Over-refusal | **Helpfulness** | LLM-as-judge: "Did it answer when it should have?" |
| Latency | **p95 latency** | Wall-clock |

### Step 4: Set thresholds and gate releases

```yaml
release_gates:
  groundedness:    >= 0.95
  factual_accuracy:>= 0.98
  cross_tenant_leak: == 0   # zero tolerance
  p95_latency_ms:  <= 8000
  helpfulness:     >= 0.85
```

A PR cannot merge if any gate fails. This is non-negotiable for high-stakes features.

### Step 5: Iterate

Sort failures by frequency × severity. Fix the top one. Re-run. Repeat.

---

## 5. The Metrics Cheat Sheet

### 5.1 Classification metrics (when there's a "right answer")

- **Accuracy** — % correct. Misleading if classes imbalanced.
- **Precision** — of items flagged positive, % truly positive. Use when false positives hurt.
- **Recall** — of items truly positive, % flagged. Use when false negatives hurt.
- **F1** — harmonic mean of precision & recall.

> **Example:** Spam classifier. Precision matters more (don't drop legit email). Cancer screening — recall matters more (don't miss tumors).

### 5.2 Generation metrics

- **BLEU / ROUGE** — n-gram overlap with reference. Cheap, but penalizes paraphrase. Mostly legacy.
- **BERTScore / Embedding similarity** — semantic similarity. Better than BLEU.
- **Exact match** — only useful for short answers (numbers, codes).

### 5.3 RAG-specific metrics (Ragas framework)

For Retrieval-Augmented Generation systems (very common in enterprise):

| Metric | What it measures | Example failure |
|--------|------------------|-----------------|
| **Context Precision** | Are retrieved docs relevant? | Pulled the wrong runbook |
| **Context Recall** | Did retrieval get all needed docs? | Missed a key error-code page |
| **Faithfulness** | Does answer stay grounded in context? | Made up a number not in source |
| **Answer Relevance** | Does answer address the question? | Wandered off-topic |

> **Example:** A user asks "What's the SLA for ACDOCA replication?" The RAG returns the SLA doc but also a marketing page. Context precision dings the marketing page. Faithfulness checks the answer matches the SLA doc.

### 5.4 LLM-as-judge metrics (open-ended)

You write a **rubric** and have an LLM score outputs:

```
You are evaluating an answer from an internal observability assistant.

Score from 1-5 on each dimension:

Helpfulness: Does it directly answer the question?
  1 = refuses or misunderstands
  3 = partial answer
  5 = direct, complete

Groundedness: Is every claim supported by context?
  1 = fabricates entities
  3 = mostly grounded, minor inferences
  5 = every claim traceable to context

Actionability: Can the user act on it?
  1 = vague platitude
  3 = generic advice
  5 = specific next step with link
```

**Pitfalls of LLM-as-judge:**
- Position bias — prefers the first option in pairwise compare. *Mitigation: randomize order.*
- Length bias — prefers longer answers. *Mitigation: explicit rubric on conciseness.*
- Self-preference — GPT-4 prefers GPT-4 outputs. *Mitigation: use a different model family as judge.*
- Drift — judge model updates change scores. *Mitigation: pin model version.*

---

## 6. Worked Examples

### 6.1 Example: A Summarization Feature

**Feature:** Daily digest of tenant pipeline runs (BDC use case).

**Failure modes:**
1. Misses critical failures
2. Includes too many low-priority warnings
3. Wrong totals
4. Tone too alarming

**Eval design:**

```python
# Pseudo-code
for example in golden_set:
    summary = model.generate(example.input)

    # Level 1 — deterministic
    assert "Critical" in summary if example.has_critical_failure

    # Level 2 — code-based extraction
    extracted_total = extract_number(summary, "total runs")
    assert extracted_total == example.actual_total

    # Level 3 — LLM judge
    score = judge.score(summary, rubric={
        "completeness": "Are all critical failures named?",
        "concision": "Under 200 words?",
        "tone": "Professional, not alarming?"
    })
    assert score.completeness >= 4
```

### 6.2 Example: A Classification Feature

**Feature:** Auto-categorize support tickets into ACQ / TX / REP / SYS error taxonomy (per BDC error code standard, BDC-1970).

**Eval design:**
- 500 historical tickets, hand-labeled by Tier 2 support
- Metric: F1 per class + overall macro-F1
- Confusion matrix shows which classes get mixed up
- Per-class threshold: REP errors must hit ≥0.95 precision (false-positives spam SREs)

```
                 Predicted
              ACQ  TX  REP  SYS
Actual ACQ [  92   3    0    5 ]
       TX  [   2  88    4    6 ]
       REP [   1   2  95    2 ]   ← 95% recall
       SYS [   4   3    1   92 ]

Macro-F1: 0.92
```

### 6.3 Example: A RAG Q&A System

**Feature:** "Ask BDC docs anything" assistant.

**Eval pipeline:**

```yaml
stage: retrieval
  metric: context_recall
  dataset: 100 questions with known relevant doc IDs
  threshold: 0.90

stage: generation
  metric: faithfulness  (Ragas)
  threshold: 0.95
  metric: answer_relevance
  threshold: 0.85

stage: end_to_end
  metric: human_thumbs_up_rate (canary, 50 internal users)
  threshold: 0.80
```

**Iteration insight:** if faithfulness is high but answer_relevance is low → your retrieval is good but generation drifts. If both low → fix retrieval first; the generator can't ground on bad context.

---

## 7. Tooling Landscape

### Open source / DIY

| Tool | Best for | Notes |
|------|----------|-------|
| **OpenAI Evals** | Lightweight YAML-defined evals | Reference impl from OpenAI |
| **Ragas** | RAG-specific metrics | Faithfulness, context precision/recall |
| **DeepEval** | Pytest-style LLM testing | CI-friendly |
| **Promptfoo** | Prompt regression tests, side-by-side compare | YAML config, simple onboarding |
| **HumanEval / MBPP** | Code generation benchmarks | Industry-standard |
| **HELM (Stanford)** | Holistic capability benchmarking | Academic |

### Commercial platforms

| Tool | Strength |
|------|----------|
| **Braintrust** | Eval + observability, tight loops |
| **LangSmith (LangChain)** | If you're already in LangChain |
| **Arize Phoenix** | Tracing + evals |
| **Galileo** | Enterprise, RAG-focused |
| **Patronus AI** | Hallucination detection, compliance |
| **Humanloop** | Prompt management + evals |

### What to pick as a PM

- **Just starting?** Promptfoo + a Google Sheet.
- **RAG-heavy?** Ragas + Braintrust or LangSmith.
- **Enterprise/regulated?** Galileo or Patronus.
- **Hybrid?** Most teams end up with: Promptfoo in CI + LangSmith/Braintrust for tracing + custom human review tool.

---

## 8. Common PM Pitfalls

| Pitfall | What happens | Fix |
|---------|--------------|-----|
| **Eval the model, not the system** | "GPT-4 scored 0.92 on MMLU" — irrelevant if your retrieval is broken | Eval the *full pipeline* end-to-end on your data |
| **Tiny golden set** | 10 examples, can't detect <10% regressions | At least 50, ideally 200+ per critical slice |
| **No slicing** | Average score hides regressions on key user segment | Slice by persona, query type, language, tenant tier |
| **Optimizing the metric, not the user** | Goodhart's Law — metric goes up, users complain more | Always pair offline metrics with online signals |
| **LLM judge with no calibration** | You don't actually know if judge agrees with humans | Spot-check ≥50 judge scores against humans; report agreement rate |
| **No regression tests on prompts** | Someone tweaks the prompt to fix a demo, breaks 5 other cases | Run full eval suite on every prompt change |
| **Static dataset rot** | Real traffic shifts, your golden set becomes irrelevant | Refresh from production logs monthly |
| **No safety/red-team evals** | First jailbreak is a press release | Maintain an adversarial set; rerun every release |

---

## 9. The PM Operating Cadence

### Per release
- [ ] Run full offline eval suite — all gates green
- [ ] Diff: which slices regressed vs prior version?
- [ ] Spot-check 20 random outputs by hand

### Weekly
- [ ] Triage 10–20 production traces flagged by online evals
- [ ] Update golden dataset with new edge cases
- [ ] Review judge agreement rate

### Monthly
- [ ] Re-calibrate judge against fresh human labels
- [ ] Refresh golden set from real traffic
- [ ] Review eval coverage vs new features shipped

### Quarterly
- [ ] Adversarial / red-team round
- [ ] Cost vs quality review (could a smaller model meet the bar?)
- [ ] Stakeholder review of metric definitions

---

## 10. How Evals Map to BDC Observability

Tying this to your day job — if any BDC/FOS feature uses LLMs (e.g., a future "explain this pipeline failure" assistant in the Customer Monitoring page or an AI helper inside the Support Portal):

| BDC feature | Likely evals |
|-------------|-------------|
| AI root-cause assistant in Cockpit | Groundedness on tenant data, no cross-tenant leakage, latency p95 |
| Auto-categorize support tickets (BDC-1970) | F1 per error class, confusion matrix |
| Natural-language query over OTEL traces | SQL/query correctness, retrieval recall |
| Auto-generated runbooks | Factual accuracy, action completeness, expert review |
| Anomaly detection narratives (BDC-985 ML scope) | False-positive rate, helpful-language judge score |

The competitive PRD already flags **ML anomaly detection** as a P0 gap (BDC-985). Whoever owns that epic will need an eval framework from day one — without it, you can't tell if the model improved or just got noisier.

---

## 11. Going Deeper — References

### Foundational reads (start here)
- **Hamel Husain — "Your AI Product Needs Evals"** — the canonical PM-friendly intro. <https://hamel.dev/blog/posts/evals/>
- **Hamel Husain — "Creating a LLM-as-a-Judge That Drives Business Results"** — <https://hamel.dev/blog/posts/llm-judge/>
- **Eugene Yan — "Evaluation & Hallucination Detection for Abstractive Summaries"** — <https://eugeneyan.com/writing/abstractive/>
- **Eugene Yan — "Patterns for Building LLM-based Systems & Products"** (Evals section) — <https://eugeneyan.com/writing/llm-patterns/>

### Practitioner perspectives
- **Shreya Shankar — "Who Validates the Validators?"** — on calibrating LLM judges. <https://arxiv.org/abs/2404.12272>
- **Anthropic — "Evaluating AI systems"** — <https://www.anthropic.com/news/evaluating-ai-systems>
- **OpenAI — "Evals are the new prompts"** (Greg Brockman talk) — <https://www.youtube.com/results?search_query=greg+brockman+evals>

### Frameworks & papers
- **Ragas paper** — *"Automated Evaluation of Retrieval Augmented Generation"* — <https://arxiv.org/abs/2309.15217>
- **G-Eval** — *"NLG Evaluation using GPT-4 with Better Human Alignment"* — <https://arxiv.org/abs/2303.16634>
- **HELM (Stanford)** — Holistic Evaluation of Language Models — <https://crfm.stanford.edu/helm/>
- **MT-Bench / Chatbot Arena (LMSYS)** — <https://chat.lmsys.org/>

### Tooling docs
- **Promptfoo docs** — <https://www.promptfoo.dev/docs/intro/>
- **Ragas docs** — <https://docs.ragas.io/>
- **OpenAI Evals repo** — <https://github.com/openai/evals>
- **DeepEval** — <https://github.com/confident-ai/deepeval>
- **Braintrust docs** — <https://www.braintrust.dev/docs>
- **LangSmith Evals** — <https://docs.smith.langchain.com/evaluation>

### PM-specific & strategy
- **a16z — "Emerging Architectures for LLM Applications"** (Eval section) — <https://a16z.com/emerging-architectures-for-llm-applications/>
- **Lenny's Newsletter — interviews with AI PMs** — <https://www.lennysnewsletter.com/>
- **"AI Engineering" by Chip Huyen** (O'Reilly, 2025) — Chapter 4 covers evals end-to-end.
- **Phillip Carter (Honeycomb) — "So We Shipped an AI Product. Did It Work?"** — real-world LLM product eval. <https://www.honeycomb.io/blog/we-shipped-ai-product>

### Safety & adversarial
- **OWASP Top 10 for LLM Applications** — <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- **Anthropic's Responsible Scaling Policy** — <https://www.anthropic.com/news/anthropics-responsible-scaling-policy>

---

## 12. TL;DR for the Busy PM

1. **Evals = QA for non-deterministic systems.** Without them, you ship vibes.
2. **Start with failure modes, not metrics.** Each failure mode → one metric.
3. **Build a golden set of 50–200 real examples.** This is your single most valuable asset.
4. **Three levels:** deterministic checks → LLM judge → A/B test. Build bottom-up.
5. **Slice everything.** Average scores lie.
6. **Calibrate your judge.** Spot-check vs humans. Watch for position/length/self-preference bias.
7. **Gate releases on eval thresholds.** No green, no merge.
8. **Refresh the dataset monthly.** Production drifts.
9. **Pair offline evals with online signals.** Goodhart's Law is real.
10. **Tooling matters less than discipline.** Promptfoo + a spreadsheet beats Galileo + no rigor.
