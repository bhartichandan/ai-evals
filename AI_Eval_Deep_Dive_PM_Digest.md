# AI Evaluation, Grounding & Retrieval Metrics
## A Deep Dive for Product Managers

> **Purpose:** This digest gives you the depth to discuss AI evaluation confidently — with engineers, with leadership, and in interviews. It covers what each metric measures, how it's computed, why it matters for product decisions, and where the pitfalls are.

---

## PART 1: The Evaluation Landscape — Why This Matters

### The PM's Core Insight

> *"In traditional software, something works or it doesn't. In AI, everything works partially. The PM's job is to define 'good enough' for each use case and build the measurement system to enforce it."*

### Three Layers of AI Evaluation

```
┌─────────────────────────────────────────────────────────────────┐
│                    LAYER 3: BUSINESS METRICS                    │
│          (Is the AI delivering business value?)                 │
│   User satisfaction · Task completion · Revenue impact          │
│   Time saved · Adoption rate · Support ticket deflection        │
├─────────────────────────────────────────────────────────────────┤
│                    LAYER 2: GENERATION METRICS                  │
│          (Is the LLM's answer trustworthy?)                     │
│   Faithfulness · Groundedness · Hallucination Rate              │
│   Answer Relevance · Completeness · Attribution Accuracy        │
├─────────────────────────────────────────────────────────────────┤
│                    LAYER 1: RETRIEVAL METRICS                   │
│          (Did we find the right documents?)                     │
│   Precision@K · Recall@K · MRR · NDCG                          │
│   Context Precision · Context Recall · Context Sufficiency      │
└─────────────────────────────────────────────────────────────────┘

  ⬆ Each layer depends on the one below.
  Bad retrieval → bad context → bad generation → bad user experience.
```

### Why Separate Retrieval and Generation Evaluation?

| If you only measure end-to-end... | You miss... |
|---|---|
| "The answer was wrong" | Was it wrong because we retrieved the wrong docs? Or because the LLM hallucinated despite having the right docs? |
| "The answer was great" | Was it great because the retriever was perfect? Or did the LLM get lucky with insufficient context? |
| "Latency is high" | Is it the retrieval step? The re-ranking? The LLM generation? |

**PM Rule:** Always evaluate retrieval and generation independently. You can't fix what you can't diagnose.

---

## PART 2: Retrieval Metrics — Did We Find the Right Documents?

### 2.1 Precision@K

> **Plain English:** Of the top K documents we retrieved, how many were actually relevant?

```
                    Retrieved Documents (K=5)
                    ┌───┬───┬───┬───┬───┐
                    │ ✅ │ ✅ │ ❌ │ ✅ │ ❌ │
                    └───┴───┴───┴───┴───┘
                      3 relevant out of 5

                    Precision@5 = 3/5 = 0.60
```

| Aspect | Detail |
|---|---|
| **Formula** | Relevant docs in top K / K |
| **Range** | 0.0 (no relevant docs) to 1.0 (all relevant) |
| **Good target** | > 0.7 for most applications |
| **What it tells the PM** | Are we wasting the LLM's context window with junk? |
| **Failure mode** | Low precision → LLM gets confused by irrelevant context → hallucinations |

#### PM Trade-off: Precision vs. Recall

```
High Precision, Low Recall:
  "Every doc we show is relevant, but we're missing some important ones"
  → Answers are right but incomplete

Low Precision, High Recall:
  "We found everything relevant, but buried in a pile of noise"
  → Answers might be there but LLM gets distracted

SWEET SPOT: Balance both, then use re-ranking to put the best docs first
```

---

### 2.2 Recall@K

> **Plain English:** Of all the relevant documents that exist in our database, how many did we successfully retrieve in the top K?

```
                    All Relevant Documents in Database = 4

                    Retrieved: ✅ ✅ ❌ ✅ ❌    (found 3 of them)
                    Missed:    ✅                (missed 1)

                    Recall@5 = 3/4 = 0.75
```

| Aspect | Detail |
|---|---|
| **Formula** | Relevant docs retrieved / Total relevant docs in database |
| **Range** | 0.0 (found nothing) to 1.0 (found everything) |
| **Good target** | > 0.8 for critical applications |
| **What it tells the PM** | Are we missing important information? |
| **Failure mode** | Low recall → LLM generates incomplete answers → user loses trust |

#### When Recall > Precision Matters

| Use Case | Priority | Why |
|---|---|---|
| Medical diagnosis support | **Recall** | Missing a relevant study could be dangerous |
| Customer support chatbot | **Precision** | Better to give a focused answer than overwhelm with noise |
| Legal contract review | **Both** | Must find all relevant clauses AND not surface irrelevant ones |
| Casual search | **Precision** | Users prefer a few good results over exhaustive lists |

---

### 2.3 Mean Reciprocal Rank (MRR)

> **Plain English:** On average, how far down the results list does the user have to go to find the first relevant document?

```
Query 1: Results → [❌, ✅, ❌, ❌, ❌]  First relevant at position 2  → RR = 1/2 = 0.50
Query 2: Results → [✅, ❌, ❌, ❌, ❌]  First relevant at position 1  → RR = 1/1 = 1.00
Query 3: Results → [❌, ❌, ❌, ✅, ❌]  First relevant at position 4  → RR = 1/4 = 0.25

MRR = Average(0.50, 1.00, 0.25) = 0.583
```

| Aspect | Detail |
|---|---|
| **Formula** | Average of (1 / rank of first relevant doc) across all queries |
| **Range** | 0.0 to 1.0 |
| **Good target** | > 0.6 |
| **What it tells the PM** | When the LLM only needs ONE good doc, are we putting it on top? |
| **Best for** | Q&A systems, factoid answers, single-answer retrieval |

---

### 2.4 NDCG (Normalized Discounted Cumulative Gain)

> **Plain English:** Not just "did we find relevant docs?" but "did we put the MOST relevant ones first?"

NDCG goes beyond binary relevant/irrelevant. Documents can have graded relevance (e.g., 0=irrelevant, 1=somewhat, 2=relevant, 3=highly relevant).

```
Ideal ranking:     [3, 3, 2, 1, 0]    ← Perfect order
Your ranking:      [2, 3, 0, 3, 1]    ← Suboptimal order

Your score gets penalized because:
  - A "3" is at position 2 (not at the top)
  - A "0" is at position 3 (wasting space)
  - A "3" is buried at position 4

NDCG = Your DCG / Ideal DCG → normalized between 0 and 1
```

| Aspect | Detail |
|---|---|
| **Formula** | DCG@K / Ideal DCG@K (details below) |
| **Range** | 0.0 to 1.0 |
| **Good target** | > 0.7 |
| **What it tells the PM** | Is our ranking algorithm putting the best content on top? |
| **When to use** | When documents have varying degrees of relevance, not just yes/no |

**How DCG is Calculated:**

```
DCG@K = Σ (relevance_i / log₂(i + 1))  for i = 1 to K

Position 1: divide by log₂(2) = 1.0    ← No discount (full weight)
Position 2: divide by log₂(3) = 1.58   ← Small discount
Position 3: divide by log₂(4) = 2.0    ← More discount
Position 4: divide by log₂(5) = 2.32   ← Even more discount
...

Key insight: Items lower in the list get heavier discounts.
             A highly relevant doc at position 10 barely matters.
```

---

### 2.5 Context Precision (RAG-Specific)

> **Plain English:** In a RAG system, of the context chunks we retrieved, how many were actually useful for answering this specific question?

This is different from general Precision@K because it evaluates the context *as it's actually used by the LLM*, not just the retrieved documents.

```
Retrieved Context Chunks:
  Chunk 1: "Water boils at 100°C at sea level"         ← Relevant to "What temp does water boil?"
  Chunk 2: "The speed of light is 3×10⁸ m/s"           ← Irrelevant
  Chunk 3: "At higher altitudes, water boils below 100°C" ← Relevant
  Chunk 4: "Einstein published relativity in 1905"       ← Irrelevant

Context Precision = 2 relevant / 4 total = 0.50
```

> [!WARNING]
> **Low Context Precision is the #1 reason RAG systems produce poor answers.** The LLM's context window gets filled with noise, diluting the signal. It may then hallucinate because it can't find a clear answer in the mess of irrelevant context.

| Good Context Precision | Bad Context Precision |
|---|---|
| All retrieved chunks address the question | Half the chunks are off-topic noise |
| LLM has clear, focused context to reason with | LLM is confused by conflicting or irrelevant info |
| Efficient token usage | Wasted tokens on junk |

---

### 2.6 Context Recall (RAG-Specific)

> **Plain English:** Did we retrieve ALL the information needed to fully answer the question?

```
Question: "What are the symptoms and treatment for malaria?"

Ground Truth Answer Requires:
  ✅ Fact 1: Fever, chills, headache             ← Found in retrieved chunks
  ✅ Fact 2: Caused by Plasmodium parasite        ← Found
  ❌ Fact 3: Treated with chloroquine/artemisinin ← NOT found in retrieved chunks
  ✅ Fact 4: Transmitted via mosquito bites        ← Found

Context Recall = 3 facts found / 4 total required = 0.75
```

| Aspect | Detail |
|---|---|
| **Formula** | Facts from ground truth attributable to retrieved context / Total facts in ground truth |
| **Range** | 0.0 to 1.0 |
| **Good target** | > 0.8 |
| **What it tells the PM** | Is our retriever leaving important information behind? |
| **Failure mode** | Low recall → LLM produces incomplete answers → user asks follow-ups |

> [!TIP]
> **Context Recall is reference-based** — you need a ground truth answer to compute it. This means you need a golden test set (curated Q&A pairs) to measure context recall offline. You can't compute this in production without one.

---

### 2.7 Metric Relationships — The Decision Matrix

| Metric | What It Measures | Needs Ground Truth? | Best For |
|---|---|---|---|
| **Precision@K** | Accuracy of top K results | Yes (relevance labels) | Evaluating retriever quality |
| **Recall@K** | Completeness of top K results | Yes (full relevance set) | Ensuring nothing is missed |
| **MRR** | Position of first relevant result | Yes | Q&A, single-answer tasks |
| **NDCG** | Quality of ranking order | Yes (graded relevance) | Search ranking optimization |
| **Context Precision** | Relevance of retrieved RAG context | LLM-as-judge (no labels needed) | RAG pipeline tuning |
| **Context Recall** | Completeness of RAG context | Yes (ground truth answer) | RAG quality assurance |

---

## PART 3: Grounding — The Most Critical Concept for DataFoundry

### 3.1 What Grounding Is

> **Grounding = the degree to which an LLM's output is supported by verifiable source material.**

It's the *opposite* of hallucination. A perfectly grounded answer contains only claims that can be traced back to the provided context or external evidence.

```
┌──────────────────────────────────────────────────────┐
│                  GROUNDING SPECTRUM                   │
│                                                      │
│  ← HALLUCINATED                     GROUNDED →       │
│  |──────────|──────────|──────────|──────────|        │
│  0.0       0.25       0.50       0.75       1.0      │
│                                                      │
│  Every claim    Mix of     Mostly     Every claim    │
│  is made up    real and    grounded   traceable to   │
│                fabricated             source docs    │
└──────────────────────────────────────────────────────┘
```

### 3.2 How Grounding Is Measured

```
Step 1: DECOMPOSE the answer into individual claims
        "Paris is the capital of France and has a population of 2.1 million"
        → Claim 1: "Paris is the capital of France"
        → Claim 2: "Paris has a population of 2.1 million"

Step 2: CHECK each claim against retrieved context
        Context: "France is a country in Western Europe. Its capital is Paris."
        → Claim 1: SUPPORTED ✅ (context says "Its capital is Paris")
        → Claim 2: NOT SUPPORTED ❌ (context doesn't mention population)

Step 3: CALCULATE groundedness score
        Grounded claims / Total claims = 1/2 = 0.50
```

### 3.3 Attributed vs. Unattributed Claims

| Claim Type | Definition | Example | Risk Level |
|---|---|---|---|
| **Attributed** | The claim is directly supported by cited source material | "According to [Doc 3], the error rate is 2.1%" | ✅ Low — verifiable |
| **Unattributed** | The claim has no source backing in the context | "The system handles approximately 50K requests per second" | ⚠️ Medium — might be true from training data |
| **Contradicted** | The claim directly contradicts the source material | Context says "approved in 2019" but answer says "approved in 2021" | 🚨 High — this IS a hallucination |

### 3.4 Why Grounding Is DataFoundry's Core Success Metric

```
DataFoundry → provides data → to AI models → that generate answers

If DataFoundry's data is inaccurate, stale, or incomplete:
  ↓
LLM retrieves bad context
  ↓
Generated answer is poorly grounded
  ↓
Users see hallucinated or wrong answers
  ↓
Trust erosion in Gemini, Search, Google's AI products
  ↓
DataFoundry's quality IS the grounding quality
```

**PM Framing for the Interview:**
> *"DataFoundry doesn't directly serve users, but its data quality DIRECTLY determines the grounding score of every AI product it feeds. When Gemini gives a wrong answer, the root cause often isn't the model — it's the data. Measuring groundedness downstream is how you measure DataFoundry's success upstream."*

### 3.5 Google's FACTS Grounding Benchmark

Google Research (DeepMind) introduced the **FACTS Grounding** benchmark specifically to evaluate how well LLMs ground their responses in source material:

| Aspect | Detail |
|---|---|
| **What it tests** | Long-form responses that must be fully attributable to provided documents |
| **How it works** | Multiple LLM judges (Gemini 1.5 Pro, GPT-4o, Claude 3.5 Sonnet) evaluate outputs |
| **Key finding** | Even frontier models still struggle with full grounding in long-form generation |
| **PM relevance** | This is the benchmark that connects to DataFoundry's mission — better data → better grounding scores |

---

## PART 4: Faithfulness — Is the Answer True to Its Sources?

### 4.1 Faithfulness vs. Factual Correctness

These are **not the same thing**. This distinction is critical:

| Concept | What It Measures | Example |
|---|---|---|
| **Faithfulness** | Is the answer consistent with the *retrieved context*? | Context says "approved in 2019" and answer says "approved in 2019" → **Faithful** ✅ |
| **Factual Correctness** | Is the answer true in the *real world*? | Context says "approved in 2018" (wrong) and answer says "approved in 2018" → **Faithful** ✅ but **Factually Incorrect** ❌ |

> [!IMPORTANT]
> **Faithfulness is about the LLM. Factual Correctness is about the data.** A model that faithfully reproduces bad data is doing its job — the data is the problem. This is exactly why DataFoundry matters: if the data is wrong, even a perfectly faithful model gives wrong answers.

### 4.2 How RAGAS Computes Faithfulness

```
Step 1: Extract all claims from the LLM's answer
        Answer: "Gemini was announced in December 2023 and
                 supports multimodal input including images and audio."
        → Claim 1: "Gemini was announced in December 2023"
        → Claim 2: "Gemini supports multimodal input"
        → Claim 3: "Gemini supports images"
        → Claim 4: "Gemini supports audio"

Step 2: For each claim, check if it can be inferred from the context
        Context chunks provided to the LLM...
        → Claim 1: Supported ✅
        → Claim 2: Supported ✅
        → Claim 3: Supported ✅
        → Claim 4: NOT mentioned in context ❌ (hallucinated)

Step 3: Faithfulness = Supported claims / Total claims
        = 3/4 = 0.75
```

### 4.3 Faithfulness Scoring in Practice

| Score Range | Interpretation | PM Action |
|---|---|---|
| **0.95–1.0** | Excellent — almost no unsupported claims | Ship with confidence |
| **0.85–0.94** | Good — occasional minor unsupported addition | Acceptable for most use cases; monitor |
| **0.70–0.84** | Warning — noticeable hallucination | Investigate: is it a retrieval gap or generation issue? |
| **< 0.70** | Critical — significant fabrication | Do not ship. Root cause needed. |

---

## PART 5: Hallucination Detection — The PM's Guide

### 5.1 What Hallucination Actually Is

> **Hallucination = the model generates content that is not supported by the input, context, or verifiable facts, but presents it with confidence.**

### 5.2 Hallucination Taxonomy

```
                        HALLUCINATIONS
                             │
                ┌────────────┴────────────┐
                ▼                         ▼
           INTRINSIC                 EXTRINSIC
    (contradicts source)        (adds unsupported info)
                │                         │
         ┌──────┴──────┐           ┌──────┴──────┐
         ▼             ▼           ▼             ▼
    Factual        Logical     Fabrication   Extrapolation
    Error          Error       (invented)    (plausible but
                                              unverifiable)
```

| Type | Definition | Example | Detectability |
|---|---|---|---|
| **Intrinsic** | Contradicts information in the provided context | Context: "Founded in 2019" → Answer: "Founded in 2017" | Easier — can compare against source |
| **Extrinsic** | Adds information NOT in the context (may or may not be true) | Context says nothing about revenue → Answer: "Revenue grew 30%" | Harder — requires external verification |
| **Factual** | Gets a fact wrong (dates, names, numbers, events) | "Einstein discovered gravity" | Moderate — checkable against knowledge bases |
| **Logical** | Makes an illogical inference or reasoning error | "Since A causes B and B causes C, therefore C causes A" | Hard — requires reasoning evaluation |

### 5.3 Why Hallucinations Happen in RAG Systems

Even with retrieved context, RAG systems still hallucinate. Here's why:

```
RETRIEVAL FAILURES                    GENERATION FAILURES
├── Wrong docs retrieved              ├── LLM ignores context
├── Relevant docs missing             ├── LLM over-generalizes
├── Docs are outdated or wrong        ├── LLM fills gaps with training data
├── Ambiguous query returns noise     ├── LLM merges info from multiple chunks incorrectly
└── Context window overflow           └── LLM generates confident-sounding filler
    (important info gets truncated)
```

### 5.4 Hallucination Detection Methods

| Method | How It Works | Pros | Cons |
|---|---|---|---|
| **LLM-as-Judge** | A capable LLM (e.g., GPT-4) evaluates whether claims are supported by context | Scalable, automated, nuanced | Judges can hallucinate too; prompt-sensitive |
| **Claim Decomposition** | Break answer into atomic claims, verify each against source | Precise, granular | Expensive (many LLM calls per answer) |
| **Self-Check (SelfCheckGPT)** | Generate multiple answers; if they're inconsistent, likely hallucinating | No external knowledge needed | Requires multiple generation passes |
| **Semantic Similarity** | Compare embedding similarity between answer and source chunks | Fast, cheap | Misses subtle hallucinations |
| **Knowledge Base Verification** | Cross-reference claims against a curated KB or graph | High precision for factual claims | Requires maintaining a KB |
| **Human Evaluation** | Domain experts review outputs | Gold standard | Expensive, slow, doesn't scale |

### 5.5 Hallucination Metric for PMs

```
Hallucination Rate = Responses with ≥1 unsupported claim / Total responses

Example:
  1,000 responses evaluated
  47 contained at least one hallucination
  Hallucination Rate = 4.7%

Industry Benchmarks (2025):
  ├── Enterprise AI (e.g., customer support): Target < 5%
  ├── Medical/Legal AI: Target < 1%
  ├── Creative/casual AI: Tolerable up to 10-15%
  └── Google Search/Gemini grounding: Target < 3%
```

---

## PART 6: End-to-End RAG Evaluation — Putting It All Together

### 6.1 The RAGAS Framework (Industry Standard)

**RAGAS** (Retrieval-Augmented Generation Assessment Suite) is the most widely used open-source framework for evaluating RAG systems. It's **reference-free** — no need for ground truth labels for most metrics.

| RAGAS Metric | Layer | What It Measures | Needs Ground Truth? |
|---|---|---|---|
| **Faithfulness** | Generation | Are all claims supported by context? | No |
| **Answer Relevance** | Generation | Does the answer address the question? | No |
| **Context Precision** | Retrieval | Is the retrieved context relevant? | No |
| **Context Recall** | Retrieval | Is the context complete enough? | Yes |

#### How RAGAS Scores Are Computed

```
                    User Question
                         │
                ┌────────┴────────┐
                ▼                 ▼
           Retrieved          LLM Answer
           Context
                │                 │
                ▼                 ▼
        ┌───────────┐    ┌───────────────┐
        │ Context   │    │ Faithfulness  │
        │ Precision │    │    Score      │
        │ (Is the   │    │ (Is answer   │
        │  context  │    │  supported   │
        │  relevant │    │  by context?)│
        │  to the   │    └───────────────┘
        │  query?)  │           │
        └───────────┘    ┌──────┴──────┐
                         ▼             ▼
                  ┌───────────┐ ┌───────────┐
                  │  Answer   │ │  Context  │
                  │ Relevance │ │  Recall   │
                  │ (Does     │ │ (Is all   │
                  │ answer    │ │ needed    │
                  │ match     │ │ info      │
                  │ question?)│ │ retrieved)│
                  └───────────┘ └───────────┘
```

### 6.2 Other Evaluation Frameworks

| Framework | Best For | Key Feature |
|---|---|---|
| **RAGAS** | Standard RAG eval | Reference-free, open-source, 4 core metrics |
| **DeepEval** | CI/CD integration | Pytest-style unit tests for LLMs; regression testing |
| **TruLens** | Production monitoring | Real-time eval, feedback functions, tracing |
| **ARES** | Domain-specific eval | Custom scoring schemas for regulated industries |
| **RAGXplain** | Debugging failures | Natural-language explanations for why eval failed |
| **LLM-as-Judge** | Scalable scoring | Use frontier models to evaluate other model outputs |
| **Human Eval** | Ground truth calibration | Expert annotators; gold standard but expensive |

### 6.3 Choosing the Right Metrics for Your Product

| Product Type | Top Retrieval Metrics | Top Generation Metrics | Top Business Metrics |
|---|---|---|---|
| **Enterprise RAG chatbot** | Context Precision, Recall@10 | Faithfulness > 0.9, Hallucination < 5% | Ticket deflection rate, CSAT |
| **Search engine** | NDCG@10, MRR | Answer Relevance | CTR, Query reformulation rate |
| **Medical AI assistant** | Recall@K (critical), Context Recall | Faithfulness > 0.95, Hallucination < 1% | Clinical accuracy, time saved |
| **Internal knowledge base** | Precision@5, MRR | Faithfulness, Completeness | Queries resolved, adoption rate |
| **DataFoundry (platform)** | Context quality scores | Downstream model quality | % teams using platform, data freshness SLA |

---

## PART 7: The PM's Evaluation Playbook

### 7.1 Building a Golden Test Set

```
GOLDEN TEST SET TEMPLATE:

| # | Question | Expected Answer | Source Document | Difficulty | Category |
|---|----------|-----------------|-----------------|------------|----------|
| 1 | "What is the max context window for Gemini Pro?" | "2M tokens" | Gemini docs | Easy | Factual |
| 2 | "Compare Gemini and GPT-4 on multimodal tasks" | "[detailed comparison]" | Benchmark report | Hard | Comparison |
| 3 | "When was [non-existent feature] released?" | "I don't have information about this" | N/A | Hard | Adversarial |

GUIDELINES:
├── Minimum 100 Q&A pairs for statistical significance
├── Include 20% adversarial/edge cases (questions that SHOULD say "I don't know")
├── Tag by: topic, difficulty, expected behavior
├── Update quarterly as product evolves
└── Have domain experts validate answers
```

### 7.2 The Evaluation Loop

```
┌──────────────────────────────────────────────────────────────┐
│                    CONTINUOUS EVAL LOOP                       │
│                                                              │
│   1. BASELINE                                                │
│      Run golden test set → record all metrics                │
│      "This is our starting point"                            │
│                                                              │
│   2. ITERATE                                                 │
│      Change something (embedding model,                      │
│      chunk size, prompt, retriever, etc.)                    │
│                                                              │
│   3. RE-EVALUATE                                             │
│      Run same golden test set → compare metrics              │
│      "Did this change help or hurt?"                         │
│                                                              │
│   4. DECIDE                                                  │
│      If improved: ship the change                            │
│      If regressed: revert or investigate                     │
│      If mixed: analyze by category                           │
│                                                              │
│   5. MONITOR                                                 │
│      Track metrics in production                             │
│      Alert on regressions                                    │
│      Re-baseline quarterly                                   │
│                                                              │
│   ────→ REPEAT ────→                                         │
└──────────────────────────────────────────────────────────────┘
```

### 7.3 Quality Gates for Production

```
HARD GATES (Block deployment if failed):
  □ Faithfulness ≥ 0.85
  □ Hallucination Rate ≤ 5%
  □ Context Recall ≥ 0.80
  □ p95 Latency ≤ 3 seconds
  □ No PII/toxicity in outputs

SOFT GATES (Flag for review):
  □ Answer Relevance ≥ 0.80
  □ Context Precision ≥ 0.70
  □ NDCG@10 ≥ 0.65
  □ User CSAT ≥ 4.0/5.0
```

### 7.4 The PM's AI Quality Dashboard

```
┌──────────────────────────────────────────────────────────────┐
│                    AI QUALITY DASHBOARD                       │
│                    Week of Feb 24, 2025                       │
├──────────────────┬──────────────────┬────────────────────────┤
│   RETRIEVAL      │   GENERATION     │   EXPERIENCE           │
├──────────────────┼──────────────────┼────────────────────────┤
│ Precision@5      │ Faithfulness     │ Avg Latency            │
│   0.74 ⚠️        │   0.91 ✅        │   1.2s ✅              │
│   (▼ from 0.78)  │   (▲ from 0.88)  │   (— stable)           │
├──────────────────┼──────────────────┼────────────────────────┤
│ Context Recall   │ Hallucination    │ User Satisfaction      │
│   0.82 ✅        │ Rate: 3.2% ✅    │   4.1/5 ⚠️             │
│   (— stable)     │   (▼ from 4.1%)  │   (▼ from 4.3)         │
├──────────────────┼──────────────────┼────────────────────────┤
│ MRR              │ Answer Relevance │ Reformulation Rate     │
│   0.68 ✅        │   0.87 ✅        │   11% ⚠️               │
│   (▲ from 0.62)  │   (— stable)     │   (▲ from 9%)          │
├──────────────────┼──────────────────┼────────────────────────┤
│ NDCG@10          │ Attribution      │ Queries/Day            │
│   0.71 ✅        │ Accuracy: 0.83 ✅ │   12,847 ✅             │
│   (▲ from 0.67)  │   (▲ from 0.79)  │   (▲ +8% WoW)          │
└──────────────────┴──────────────────┴────────────────────────┘

⚠️ ACTION ITEMS:
1. Precision@5 dropped → investigate retriever changes last week
2. CSAT dropped → correlate with reformulation rate increase
3. Reformulation rate up → users aren't getting answers on first try
```

---

## PART 8: Interview-Ready Talking Points

### If Asked: "What metrics would you use to evaluate an AI system?"

> *"I think of evaluation in three layers. First, retrieval quality — are we finding the right documents? I'd measure Precision@K and Context Recall. Second, generation quality — is the answer trustworthy? I'd measure Faithfulness and Hallucination Rate. Third, user experience — is the user getting value? I'd track latency, satisfaction, and reformulation rate. The key insight is that you MUST evaluate retrieval and generation separately, because the fix for 'wrong answer' depends entirely on which layer failed."*

### If Asked: "How would you measure grounding quality?"

> *"Grounding is the degree to which every claim in the output is traceable to source material. I'd measure it by decomposing answers into atomic claims, then checking each claim against the retrieved context. The ratio of supported claims to total claims gives you the groundedness score. Anything below 0.85, I'd flag for investigation. For a platform like DataFoundry, this is THE metric — because every downstream AI product's grounding quality is ultimately a function of data quality."*

### If Asked: "What's the difference between faithfulness and hallucination?"

> *"They're two sides of the same coin. Faithfulness measures 'how much of the answer is supported by context?' — it's a positive metric. Hallucination rate measures 'how often does the model make unsupported claims?' — it's a negative metric. But here's the subtle point: a model can be perfectly faithful to BAD data. If the source document contains errors, the model faithfully reproduces them. That's why you need both faithfulness AND factual correctness — and factual correctness depends on the data pipeline, which is exactly DataFoundry's responsibility."*

### If Asked: "How would you build an eval framework from scratch?"

> *"Start with a golden test set of 100-200 Q&A pairs, including adversarial cases. Run RAGAS for automated metrics — faithfulness, context precision, context recall, answer relevance. Add LLM-as-judge for nuanced scoring. Calibrate with human evaluation on 50 random outputs weekly. Set hard quality gates — nothing ships if hallucination rate exceeds 5%. Build this into CI/CD so every model or data change triggers regression testing. And track everything over time — the trends matter more than the absolutes."*

---

## PART 9: References & Recommended Reading

### 📖 Articles & Documentation

**Retrieval Metrics (Precision, Recall, NDCG, MRR):**
- [Evaluation Metrics for Search and Recommendation Systems](https://weaviate.io/blog/retrieval-evaluation-metrics) — Weaviate (2024). Best single overview of all retrieval metrics with clear visuals.
- [Evaluation Measures in Information Retrieval](https://www.pinecone.io/learn/offline-evaluation/) — Pinecone. Thorough technical explanation with formulas and examples.
- [NDCG vs. MRR: Ranking Metrics for Information Retrieval in RAGs](https://blog.stackademic.com/ndcg-vs-mrr-ranking-metrics-for-information-retrieval-in-rags) — Stackademic (2024). Compares the two key ranking metrics side-by-side.
- [RAG Metrics for Technical Leaders: Beyond Recall](https://nirantk.com/writing/rag-metrics-for-technical-leaders/) — Nirant Kasliwal (2025). PM-friendly breakdown with a "When to Use What" decision guide.

**RAG Evaluation & RAGAS Framework:**
- [RAGAS Documentation](https://docs.ragas.io/) — Official docs. Explains faithfulness, context precision/recall, answer relevance with code examples.
- [RAG Evaluation Metrics: How Product Teams Can Measure RAG Success](https://www.futureagi.com/blog/rag-evaluation-metrics) — Future AGI (2025). Written specifically for product teams.
- [Evaluating RAG Pipelines with RAGAS](https://www.confident-ai.com/blog/evaluating-rag-pipelines-with-ragas) — Confident AI. Practical walkthrough of running RAGAS evaluations.

**Grounding & Faithfulness:**
- [FACTS Grounding Benchmark](https://deepmind.google/research/publications/facts-grounding/) — Google DeepMind. Google's own benchmark for evaluating LLM grounding in source material. *Highly relevant to DataFoundry context.*
- [Groundedness Observability for RAG](https://www.deepset.ai/blog/groundedness-observability) — Deepset. How to track grounding over time in production.
- [LLM Grounding: A Comprehensive Guide](https://www.deepchecks.com/llm-grounding/) — Deepchecks (2025). End-to-end explanation with attributed vs. unattributed claims.

**Hallucination Detection:**
- [LLM Hallucination Detection in RAG Systems](https://www.datadoghq.com/blog/llm-hallucination-detection/) — Datadog. Production-oriented guide to detecting hallucinations.
- [Survey of Hallucination in Natural Language Generation](https://arxiv.org/abs/2202.03629) — ACL Survey. The foundational academic paper on hallucination taxonomy (intrinsic vs. extrinsic).
- [Hallucination Mitigation Taxonomy (300+ studies)](https://www.mdpi.com/2078-2489/16/1/47) — MDPI (2025). Comprehensive method-oriented taxonomy.

**Evaluation Frameworks:**
- [DeepEval Documentation](https://docs.confident-ai.com/) — Pytest-style LLM testing framework.
- [TruLens Documentation](https://www.trulens.org/trulens/getting_started/) — Production monitoring with feedback functions.
- [LLM-as-a-Judge: Best Practices](https://www.evidentlyai.com/blog/llm-as-a-judge) — Evidently AI. When and how to use LLMs to evaluate other LLMs.

---

### 🎥 Videos (Best for Quick Learning)

**RAG Evaluation Overview:**
- [Evaluating RAG Applications in Minutes Using RAGAs!](https://www.youtube.com/results?search_query=evaluating+rag+applications+ragas) — Demonstrates RAGAS framework with live examples (~20 min)
- [RAG Evaluation: Precision, Recall, Faithfulness, RAGAS Explained](https://www.youtube.com/results?search_query=rag+evaluation+precision+recall+faithfulness+ragas+explained) — Full walkthrough of the entire RAG eval pipeline
- [Evaluating RAG Model Performance Metrics](https://www.youtube.com/results?search_query=evaluating+rag+model+performance+metrics) — Covers retrieval metrics (recall, precision, MRR) and generation metrics (faithfulness)

**RAGAS Deep Dives:**
- [RAGAS: A New Framework for Evaluating RAG](https://www.youtube.com/results?search_query=ragas+new+framework+evaluating+rag+2025) — Explains reference-free evaluation and how RAGAS uses LLMs to score
- [Revolutionize Your RAG Evaluations with RAGAS](https://www.youtube.com/results?search_query=revolutionize+rag+evaluations+ragas) — Eight essential metrics + building and evaluating a RAG system

**Faithfulness & Grounding:**
- [Faithfulness | RAGAS and GROQ LLM | LLM Testing](https://www.youtube.com/results?search_query=faithfulness+ragas+groq+llm+testing) — Step-by-step faithfulness evaluation using RAGAS
- [Boosting RAG Trust: Metrics & Alignment (TRUST-SCORE)](https://www.youtube.com/results?search_query=boosting+rag+trust+metrics+alignment) — Introduces TRUST-SCORE for evaluating grounding quality

**Best Practice Stacks:**
- [RAG: The 2025 Best-Practice Stack](https://www.youtube.com/results?search_query=rag+2025+best+practice+stack) — Where RAGAS fits in the overall RAG architecture (2025)

---

### 📄 Research Papers (For Deep Understanding)

| Paper | Why Read It |
|---|---|
| *RAGAS: Automated Evaluation of RAG* (2023) | The foundational paper. Defines faithfulness, context precision/recall |
| *FACTS Grounding* — Google DeepMind (2024) | Google's own grounding benchmark — directly relevant to DataFoundry |
| *Attributed Question Answering* — Google Research | How LLMs should cite and attribute sources |
| *Survey of Hallucination in NLG* — Ji et al. (2023) | Definitive taxonomy of intrinsic/extrinsic hallucination |
| *Judging LLM-as-a-Judge* — Zheng et al. (2024) | Foundational paper on using LLMs to evaluate other LLMs |

---

**This is the framework. The numbers are the language. Own both. 🚀**
