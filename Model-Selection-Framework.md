Based on the evidence above, we define a **scientific decision tree** for model selection:

```
┌─────────────────────────────────────────────────────────────┐
│                    TASK CLASSIFICATION                      │
│                                                             │
│  Input: Task type, Quality requirements, Cost constraints   │
└───────────────────────────┬─────────────────────────────────┘
                            │
                ┌───────────▼───────────┐
                │  Is this Elicitation? │
                └─────┬─────────────┬───┘
                      │ YES         │ NO
                      │             │
          ┌───────────▼──────┐      │
          │ Quality > Cost?  │      │
          └──┬───────────┬───┘      │
             │ YES       │ NO       │
             │           │          │
        ┌────▼───┐  ┌────▼────┐     │
        │ GPT-4  │  │ GPT-3.5 │     │
        │ Paper  │  │ Paper   │     │
        │ [2]    │  │ [13]    │     │
        └────────┘  └─────────┘     │
                                    │
                    ┌───────────────▼─────────────┐
                    │  Is this Verification?      │
                    └──────┬──────────────┬───────┘
                           │ YES          │ NO
                           │              │
              ┌────────────▼────────┐     │
              │ Safety-Critical?    │     │
              └──┬──────────────┬───┘     │
                 │ YES          │ NO      │
                 │              │         │
         ┌───────▼──────┐  ┌────▼──────┐  │
         │ Llama-3 + ITI│  │ Llama-3   │  │
         │ 100% Prec.   │  │ + SMT     │  │
         │ Paper [3]    │  │ Paper [5] │  │
         └──────────────┘  └───────────┘  │
                                          │
                          ┌───────────────▼────────────┐
                          │  Is this Modeling?         │
                          └──────┬─────────────────────┘
                                 │ YES
                                 │
                         ┌───────▼───────┐
                         │  GPT-4-turbo  │
                         │  Paper [17]   │
                         │  (Best UML)   │
                         └───────────────┘
```

### Model Selection Table (Complete)

| Task | Model | Justification | Cost/Request | Expected Accuracy | Paper |
|------|-------|---------------|--------------|-------------------|-------|
| **Conversational Elicitation** | GPT-4 | Quality > human on 5/7 attributes | $0.02-0.05 | 90-95% | [2] |
| **Budget Elicitation** | GPT-3.5 | 0.72 similarity, 5× cheaper | $0.004-0.01 | 85-90% | [13] |
| **Requirements Extraction** | BERT + Prompt-tuning | 80.51% accuracy, cost-effective | Free (local) | 80% | [9] |
| **SRS Gen (<50 req)** | GPT-3.5 | 0.98 completeness, sufficient | $0.05-0.10 | 90% | [28] |
| **SRS Gen (>50 req)** | GPT-4o + Graph-RAG | 86.33% F1, 15% improvement | $0.20-0.40 | 92% | [26] |
| **UML Modeling** | GPT-4-turbo | Best structural scaffolding | $0.03-0.06 | 85% (with review) | [17] |
| **Verification (general)** | Llama-3 + SMT | 100% testing accuracy | Free (local) | 95% | [5] |
| **Verification (safety)** | Llama-3 + ITI | 100% precision | Free (local) | 100% precision | [3] |
| **Consistency Checking** | Llama-3 + SMT | 94.64% F1 | Free (local) | 95% | [5] |
| **Quality Assessment** | Llama-3 local | 78% agreement with experts | Free (local) | 85% | [29] |
| **Traceability** | BERT embeddings | High recall for link recovery | Free (local) | 75-85% | [27] |

### Model Properties Comparison

| Model | Strengths | Weaknesses | Best Use Case |
|-------|-----------|------------|---------------|
| **GPT-4** | - Highest quality output<br>- Best reasoning<br>- Natural conversation | - Most expensive ($0.03/1K tokens)<br>- Slower response | Quality-critical elicitation |
| **GPT-4o** | - Multimodal<br>- Graph-RAG compatible<br>- Good reasoning | - Expensive ($0.015/1K tokens)<br>- Overkill for simple tasks | Large project SRS generation |
| **GPT-3.5** | - 5× cheaper than GPT-4<br>- Fast response<br>- Good for standard tasks | - Lower quality than GPT-4<br>- Less nuanced reasoning | Budget-conscious projects |
| **Llama-3 (8B)** | - FREE (local deployment)<br>- Fast<br>- Privacy (no API) | - Needs prompt engineering<br>- Lower quality than GPT-4 | High-frequency verification |
| **BERT** | - FREE (local)<br>- Excellent for classification<br>- Fine-tunable | - No generation capability<br>- Context limit (512 tokens) | Requirements extraction |

---
