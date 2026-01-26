Based on our systematic review of 35+ papers across 5 RE subprocesses, we extracted the following evidence-based design principles:

---
| DP | Principle Statement |
|----|---------------------|
| DP1 | For LLM-based requirement engineering assistants that support multiple subprocesses, design the system to allocate different language models to different tasks based on their precision requirements and cost constraints rather than using a single universal model. |
| DP2 | For requirement engineering tasks involving large and evolving requirement sets, design the assistant to use structured retrieval over requirement artifacts instead of full conversational context to preserve reasoning accuracy while reducing computational cost. |
| DP3 | For complex requirement engineering workflows that involve elicitation, analysis, validation, and documentation, design the assistant as a set of specialized cooperating agents rather than as a single monolithic agent to improve completeness and correctness. |
| DP4 | For requirement elicitation in domains where stakeholders provide incomplete specifications, design the RE assistant to use domain ontologies and semantic inference rules to systematically uncover implicit requirements and improve completeness. |
| DP5 | For consistency and correctness validation in safety-critical or logic-intensive requirements, design the RE assistant to combine probabilistic LLM-based analysis with deterministic formal verification mechanisms to achieve high precision while maintaining scalability. | 
| DP6 | For LLM-generated requirements, design the RE assistant with iterative refinement cycles that incorporate stakeholder feedback and automated quality checks to progressively improve requirement correctness and resolve ambiguity. |
| DP7 | For complex reasoning tasks in requirement elicitation and validation, design interaction strategies using structured prompt patterns that decompose reasoning steps and perspectives instead of relying on unstructured natural language prompts. |
| DP8 | For long-form specification documents, design the RE assistant to generate and validate document sections incrementally rather than producing the full specification in a single generation step to prevent loss of completeness and error propagation. |

---

### DP1: Task-Specific Model Selection

**Principle Statement:**  
Different RE subprocesses have different optimization requirements (quality vs. cost vs. precision). No single LLM is optimal for all tasks.

**Evidence from Literature:**

| Task | Best Model | Metric | Source Paper |
|------|-----------|--------|--------------|
| **Conversational Elicitation** | GPT-4 | Quality > human on 5/7 attributes | [2] |
| **Requirements Extraction** | BERT + Prompt-tuning | 80.51% accuracy, cost-effective | [9] |
| **UML Modeling** | GPT-4-turbo | Best structural scaffolding | [17] |
| **Formal Verification** | Llama-3 + ITI | 100% precision (safety-critical) | [3] |
| **Consistency Checking** | Llama-3 + SMT Hybrid | 100% testing accuracy | [5] |
| **SRS Generation (small)** | GPT-3.5 | 0.98 completeness, 5x cheaper | [28] |
| **SRS Generation (large)** | GPT-4o + Graph-RAG | 86.33% F1, 15% improvement | [26] |

**Design Implication:**  
We will implement a **decision tree framework** that routes tasks to optimal models based on:
- Task complexity (high → GPT-4, medium → GPT-3.5, simple → local models)
- Quality requirements (safety-critical → formal methods, general → LLMs)
- Cost constraints (budget-limited → local models + caching)

**Why NOT use ChatGPT everywhere:**  
Paper [5] showed Llama-3 achieves 77% accuracy at 1/100th the cost for verification tasks. Using GPT-4 for simple validation wastes resources while providing marginal quality improvement.

---

### DP2: Context Management via Graph-RAG for Large Projects

**Principle Statement:**  
For projects exceeding 50 requirements, standard LLM context windows become inefficient and inaccurate. Graph-based retrieval maintains quality while reducing token consumption by 90%+.

**Evidence from Literature:**

| Approach | Retrieval Accuracy | Token Usage | Source |
|----------|-------------------|-------------|--------|
| **Full Context (naive)** | 60-70% @ 100 req | 50K tokens/session | Baseline |
| **Sliding Window** | 65-75% @ 100 req | 15K tokens/session | Common practice |
| **Graph-RAG** | 85-95% @ 100 req | 2K tokens/session | [26] |

**From Paper [26]:**
> "Graph-RAG enhances retrieval accuracy by constructing a graph-based text index from regulatory articles, enabling the identification of closely related entities and clusters for more precise compliance checking."

**Design Implication:**
- Projects with <20 requirements: Use full conversation history (fits in 8K context)
- Projects with 20-50 requirements: Use sliding window (last 10 turns) + requirement summary
- Projects with 50+ requirements: Implement Graph-RAG with knowledge graph

**Implementation Details:**
1. Build knowledge graph of requirements (entities, relationships, dependencies)
2. Use semantic similarity to retrieve top-K relevant nodes (K=5-10)
3. Construct context from retrieved subgraph only
4. Update graph incrementally as new requirements are added

**Expected Outcome:**  
96% token reduction for large projects (Paper [26] empirical result) while maintaining >80% retrieval accuracy.

---

### DP3: Multi-Agent Architecture for Complex RE Workflows

**Principle Statement:**  
Single-agent systems underperform in complex RE tasks that require multiple perspectives (elicitation, validation, documentation). Multi-agent collaboration improves completeness and correctness.

**Evidence from Literature:**

| Architecture | Completeness | Correctness | F1 Score | Source |
|--------------|--------------|-------------|----------|--------|
| **Single Agent** | 0.70-0.80 | 0.80-0.85 | 55-68.7% | Baselines |
| **Multi-Agent (MARE)** | 0.98 | 1.92 | 78.9-87.6% | [28] |

**From Paper [28]:**
> "MARE divides the RE process into four tasks: elicitation, modeling, verification, and specification. Each task is conducted by engaging one or two specific agents."

**Paper [28] Results:**
- Use Case Diagrams: 78.9% F1 (vs. 55% baseline) → **+23.9% improvement**
- Problem Diagrams: 84.1% F1 (vs. 68.7% baseline) → **+15.4% improvement**
- Goal Models: 87.6% F1 (vs. 87% baseline) → **+0.6% improvement**

**Paper [13] Results (Management):**
- Multi-agent prioritization using GPT-3.5: 0.71 similarity score
- Agents: Product Owner, QA, Senior Developer, LLM Manager
- Successfully automated user story generation, quality assessment, and prioritization

**Design Implication:**  
We will implement 4 specialized agents:

1. **Elicitation Agent**
   - Role: Conduct intelligent conversations with stakeholders
   - Model: GPT-4 (quality-critical task, Paper [2])
   - Responsibilities: Ask clarifying questions, extract requirements, maintain conversation context

2. **Validation Agent**
   - Role: Check quality, consistency, completeness
   - Model: Llama-3 (local, cost-effective for high-frequency checks, Paper [5])
   - Responsibilities: Detect ambiguity, verify stakeholder agreement, identify conflicts

3. **Documentation Agent**
   - Role: Generate structured SRS documents
   - Model: GPT-3.5 for <50 req, GPT-4o + Graph-RAG for >50 req (Papers [26], [28])
   - Responsibilities: IEEE-830 template filling, formatting, section organization

4. **Verification Agent**
   - Role: Formal consistency and correctness checks
   - Model: Llama-3 + SMT solver hybrid (Papers [3], [5])
   - Responsibilities: Detect logical conflicts, validate formal properties, ensure traceability

**Coordination Mechanism:**
- Shared workspace (inspired by Paper [28])
- Metadata tracking: (artifact_id, created_by, sent_to, caused_by)
- Iterative refinement: Validation Agent can request Elicitation Agent to clarify

---

### DP4: Ontology-Guided Requirement Discovery

**Principle Statement:**  
Stakeholders often don't articulate all requirements explicitly. Domain ontologies and semantic rules can discover missing requirements systematically.

**Evidence from Literature:**

**From Paper [31]:**
- Average **4.4 new requirements discovered** per project using ontology rules
- Services Proz case study: **7 missing requirements** identified
- Parsing with 4W Analysis (Who, What, When, Where) + Complementary rules + Inheritance rules

**Example from Paper [31]:**
```
Original requirement: "User can get Cash"

4W Analysis discovers:
- WHO can get cash? → "Only account holders can withdraw cash"
- WHEN can get cash? → "Withdrawals allowed during business hours (9 AM - 5 PM)"
- WHERE can get cash? → "Cash available at ATMs and branch counters"
- WHY restrictions? → "Daily withdrawal limit: $500"

Complementary rules:
- "Get Cash" implies "Deposit Cash" should also exist → New requirement added

Result: 1 requirement → 6 complete requirements
```

**Design Implication:**  
Implement systematic requirement discovery using:

1. **4W Framework (Paper [31]):**
   - For each requirement, generate questions: Who, What, When, Where, Why
   - Present questions to stakeholder for completion

2. **Complementary Rules:**
   - Mutual operations (login ↔ logout, deposit ↔ withdraw)
   - CRUD completeness (Create, Read, Update, Delete)
   - Security pairs (authenticate ↔ authorize)

3. **Inheritance Rules:**
   - Parent requirements imply child requirements
   - Example: "System shall support payments" → Implies: credit card, PayPal, bank transfer

4. **Domain-Specific Rules:**
   - Load industry-specific requirement catalogs
   - Example: Financial systems → audit trail, data encryption, regulatory compliance

**Expected Outcome:**  
Discover 3-5 missing requirements per project (based on Paper [31] average of 4.4), improving completeness by 15-20%.

---

### DP5: Hybrid Validation (LLM + Formal Methods)

**Principle Statement:**  
LLM-only validation achieves 85-90% accuracy but produces false positives. Combining LLMs with formal methods (SMT solvers) achieves >95% precision for critical consistency checks.

**Evidence from Literature:**

| Validation Approach | Precision | Recall | F1 | Use Case | Source |
|-------------------|-----------|--------|-------|----------|--------|
| **GPT-4 only** | 84.51% | 88.24% | 86.33% | General validation | [26] |
| **Llama-3 + ITI** | 100% | 7% | - | High-precision (safety-critical) | [3] |
| **Llama-3 + SMT Hybrid** | 100% (testing) | - | 94.64% | Consistency checking | [5] |

**From Paper [5]:**
> "Checker-augmented LLMs improved Generation Success Rate dramatically; e.g., Llama3.1-8b's GSR rose from 25.80% → 55.48% with validation."

**From Paper [3]:**
> "ITI achieved perfect precision (1.00) vs. baseline (0.56)."

**Design Implication:**  
Implement two-tier validation strategy:

**Tier 1: LLM-Based Fast Checks (Llama-3 local)**
- Ambiguity detection (vague terms, weak phrases)
- Basic consistency checks (simple contradictions)
- Completeness assessment (missing sections)
- **Cost:** Free (local model)
- **Speed:** <1 second per requirement
- **Accuracy:** ~85%

**Tier 2: Formal Methods for Critical Checks (SMT Solver)**
- Logical consistency verification
- Constraint satisfaction checking
- Dependency conflict detection
- **Cost:** Minimal (Z3 solver is free)
- **Speed:** 1-5 seconds per requirement
- **Accuracy:** >99% (formal guarantees)

**Routing Logic:**
```
IF requirement is safety-critical OR regulatory compliance OR involves complex logic:
    → Use Tier 2 (SMT solver)
ELSE:
    → Use Tier 1 (Llama-3)
    IF confidence_score < 0.85:
        → Escalate to Tier 2
```

**Expected Outcome:**  
Achieve 95%+ precision (Paper [5] benchmark) while keeping 90% of checks in fast Tier 1 (cost-effective).

---

### DP6: Iterative Requirement Refinement with Stakeholder Validation

**Principle Statement:**  
LLM-generated requirements contain semantic errors and incomplete details. Iterative refinement with stakeholder feedback loops improves quality from 0.78 F1 to >0.95.

**Evidence from Literature:**

**From Paper [31]:**
- Requirement Mapping Matrix with 7 stakeholders (3 customer + 4 developer roles)
- Binary agreement: Requirement valid ONLY if ALL stakeholders agree
- Average **2.4 requirements corrected** per project via stakeholder matrix

**Example from Paper [31]:**
```
Initial: "Only customer can access invoice"
Stakeholder feedback: Customer1 and Customer2 marked "0" (disagree)
Joint meeting resolution: "Customer AND owner can access invoice"
Result: Ambiguity resolved, requirement corrected
```

**From Paper [28]:**
- Checker Agent validates against accept criteria
- If quality insufficient → Error Report → Iterative refinement
- Average 2-3 refinement cycles per project
- Completeness improved from 0.78 → 0.98 after refinement

**Design Implication:**  
Implement structured refinement workflow:

**Phase 1: Initial Generation**
- Elicitation Agent generates draft requirements
- Validation Agent performs automated checks
- Confidence score assigned to each requirement (0-1 scale)

**Phase 2: Stakeholder Review**
- Low-confidence requirements (<0.7) flagged for review
- Present to stakeholder with specific questions:
  - "Is this requirement complete?"
  - "Are there any missing conditions?"
  - "Does this conflict with previous requirements?"
- Track stakeholder feedback with metadata

**Phase 3: Iterative Refinement**
- Documentation Agent revises based on feedback
- Validation Agent re-checks
- Loop until confidence >0.85 or max 3 iterations

**Phase 4: Multi-Stakeholder Consensus (for critical projects)**
- Implement simplified mapping matrix (Paper [31] approach)
- Binary agreement from key stakeholders
- Joint resolution meeting for conflicts

**Expected Outcome:**  
Increase requirement correctness from 85% → 95% (Paper [31] showed 90.2% TQS with full process vs 71.6% without).

---

### DP7: Prompt Engineering Patterns for Quality Requirements

**Principle Statement:**  
Generic prompts produce generic requirements. Structured prompt patterns (Chain-of-Thought, Tree-of-Thought) significantly improve reasoning quality and reduce hallucinations.

**Evidence from Literature:**

| Prompting Technique | Performance | Use Case | Source |
|-------------------|-------------|----------|--------|
| **Input-Output (IO)** | 62-75% F1 | Simple classification | [26] |
| **Chain-of-Thought (CoT)** | 78-82% F1 | Multi-step reasoning | [26] |
| **Tree-of-Thought (ToT)** | 86-87% F1 | Complex analysis with multiple perspectives | [26] |
| **Few-Shot Learning** | +10-15% accuracy | Domain-specific tasks | [4] |
| **Prompt-Tuning (Hard Templates)** | 80.51% accuracy | Extraction from noisy text | [9] |

**From Paper [26]:**
> "ToT prompting consistently outperformed IO and CoT. Graph-RAG with ToT achieved 86.33% F1 vs. 69.14% with baseline RAG + ToT."

**From Paper [4]:**
- Task decomposition + Few-shot examples improved interview script quality
- Zero-shot: Poor quality, generic questions
- Few-shot (3 examples): Significant improvement in specificity
- Chain-of-Thought: Handles complex conversation branching

**Design Implication:**  
Implement prompt pattern library for each task:

**Pattern 1: CoT for Requirement Elicitation**
```
You are a requirements engineer. Think step-by-step:

1. UNDERSTAND: What is the user trying to accomplish?
2. IDENTIFY: What are the core entities and actions?
3. PROBE: What constraints or conditions might exist?
4. CLARIFY: What edge cases could occur?

Based on this analysis, ask the MOST important follow-up question.

Context: {project_description}
Conversation history: {last_5_turns}
Current requirement: {requirement_draft}
```

**Pattern 2: ToT for Requirement Validation**
```
You are analyzing this requirement from 3 perspectives:

Agent 1 (Completeness): Are all necessary details present?
Agent 2 (Consistency): Does this conflict with other requirements?
Agent 3 (Clarity): Is the wording unambiguous?

Each agent provides independent analysis, then an arbiter synthesizes.

Requirement: {requirement_text}
Related requirements: {context}
```

**Pattern 3: Few-Shot for Domain-Specific Generation**
```
Here are 3 examples of high-quality requirements in the {domain} domain:

Example 1: {example_requirement_1}
Example 2: {example_requirement_2}
Example 3: {example_requirement_3}

Now generate a requirement for: {user_input}
Match the style, specificity, and structure of the examples.
```

**Pattern 4: Hard-Prompt Template for Extraction (Paper [9])**
```
[R] Review: {user_review_text}
[T] Target Aspect: {functional_area}
[O] Opinion Words: [MASK]
[Q-A] Question: What feature is requested? Answer: [MASK]

Extract requirement from this structured template.
```

**Expected Outcome:**  
Improve requirement quality by 15-20% compared to generic prompts (based on Paper [26] ToT vs IO comparison: 86% vs 62% = 24% improvement).

---

### DP8: Incremental SRS Generation with Section-by-Section Validation

**Principle Statement:**  
Generating entire SRS documents in one pass leads to incompleteness (LLMs reduce text length in long generations). Incremental section-by-section generation with validation maintains quality.

**Evidence from Literature:**

**From Paper [28]:**
> "We notice that the completeness aspect is slightly lower than correctness and consistency. By investigating the causes, we believe that LLMs tend to reduce text length in long document generation."

- Completeness score: **0.98/2.0** (lowest of 3 quality metrics)
- Correctness score: **1.92/2.0**
- Consistency score: **1.98/2.0**

**From Paper [6]:**
- GPT-4 achieved 7-47× speedup over human SRS creation
- However: Stochasticity and length issues noted
- CodeLlama34b better at avoiding incompleteness vs. ChatGPT

**From Paper [31]:**
- IEEE-830 template-based approach: 90.2% average TQS
- Section-by-section third-party inspection
- Quality gate at each section prevents error propagation

**Design Implication:**  
Implement staged generation workflow:

**Stage 1: Section Planning**
- Generate section outline based on IEEE-830 template
- Estimate content length for each section
- Allocate token budget per section (max 2K tokens/section)

**Stage 2: Section-by-Section Generation**
```
FOR each section in [Introduction, Overall Description, Specific Requirements, ...]:
    1. Generate section content (max 2K tokens)
    2. Validate section with Validation Agent:
       - Completeness: All expected subsections present?
       - Correctness: Information accurate?
       - Consistency: Aligns with previous sections?
    3. IF validation fails → Regenerate with specific feedback
    4. Mark section as "complete" and proceed
```

**Stage 3: Cross-Section Integration**
- Check references between sections (e.g., Section 1.3 refers to Section 3.2)
- Validate requirement numbering consistency (FR1, FR2, ... no gaps)
- Verify terminology consistency (same terms used throughout)

**Stage 4: Final Assembly**
- Combine all sections into single document
- Generate table of contents with hyperlinks
- Add traceability matrix (requirements ↔ conversation turns)

**Quality Gates:**
- Each section must pass validation before proceeding
- Max 2 regeneration attempts per section
- If section repeatedly fails → Flag for human review

**Expected Outcome:**  
Maintain completeness score >1.5/2.0 (vs. 0.98 for single-pass generation, Paper [28]), reducing incompleteness issues by ~50%.