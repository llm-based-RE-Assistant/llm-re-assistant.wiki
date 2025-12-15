### High-Level Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                    USER INTERFACE (Web/CLI)                    │
│  - Chat interface for stakeholder conversation                 │
│  - Document viewer for SRS preview                             │
│  - Feedback mechanism for requirement refinement               │
└───────────────────────────┬────────────────────────────────────┘
                            │
┌───────────────────────────▼────────────────────────────────────┐
│                   ORCHESTRATION LAYER                          │
│  - Task routing (Model Selection Framework)                    │
│  - Context management (Graph-RAG for >50 req)                  │
│  - Cost tracking and optimization                              │
│  - Iterative refinement coordination                           │
└──────────┬─────────────────────────────────────────────────────┘
           │
┌──────────▼──────────────────────────────────────────────────────┐
│                   MULTI-AGENT SYSTEM (DP3)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │ Elicitation  │  │ Validation   │  │Documentation │           │
│  │ Agent        │  │ Agent        │  │ Agent        │           │
│  │ Model: GPT-4 │  │ Model:       │  │ Model:       │           │
│  │ (DP1)        │  │ Llama-3      │  │ GPT-3.5/4o   │           │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘           │
│         │                 │                 │                   │
│         └─────────────────┴─────────────────┘                   │
│                           │                                     │
│                  ┌────────▼────────┐                            │
│                  │  Shared         │                            │
│                  │  Workspace      │                            │
│                  │  (Artifacts)    │                            │
│                  └─────────────────┘                            │
└─────────────────────────┬───────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────┐
│                   MODEL INTEGRATION LAYER                       │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐             │
│  │ OpenAI API  │  │ Ollama      │  │ Local Models │             │
│  │ (GPT-4/3.5) │  │ (Llama-3)   │  │ (BERT, etc.) │             │
│  └─────────────┘  └─────────────┘  └──────────────┘             │
└─────────────────────────┬───────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────┐
│                    KNOWLEDGE LAYER                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │ Graph DB     │  │ Ontology     │  │ Template     │           │
│  │ (Neo4j)      │  │ Rules        │  │ Library      │           │
│  │ (DP2)        │  │ (DP4)        │  │ (IEEE-830)   │           │
│  └──────────────┘  └──────────────┘  └──────────────┘           │
└─────────────────────────────────────────────────────────────────┘
```
---
### Component Justifications

#### 1. Elicitation Agent
**Purpose:** Conduct intelligent conversations with stakeholders

**Model Choice:** GPT-4  
**Justification:** Paper [2] showed ChatGPT-generated requirements scored higher than human-generated on 5/7 quality attributes. GPT-4 specifically excels at multi-turn conversation with context awareness.

**Responsibilities:**
- Generate context-aware follow-up questions
- Apply 4W framework (DP4) to discover missing requirements
- Extract entities and actions from natural language
- Maintain conversation context (using DP2 for large projects)

**Input:** Stakeholder responses, project context  
**Output:** Draft requirements with confidence scores

**Prompt Pattern:** CoT (DP7)
```
Think step-by-step about what information is still missing:
1. What entities have been mentioned?
2. What actions can users perform?
3. What constraints or conditions exist?
4. What edge cases might occur?
Based on this analysis, what is the MOST important question to ask next?
```

---

#### 2Validation Agent

**Purpose:** Ensure requirement quality, detect issues, trigger refinement
Model Choice: Llama-3 (8B) via Ollama (local)
Justification: Paper [5] showed Llama-3 achieves 77-100% accuracy for validation tasks at zero API cost. Paper [3] demonstrated 100% precision with ITI technique. High-frequency validation tasks make local deployment cost-effective.

**Responsibilities:**
* Ambiguity detection (vague terms: "fast", "user-friendly")
* Completeness checking (missing details via 4W questions)
* Consistency checking (contradictions with existing requirements)
* Generate confidence scores (0-1 scale)
* Trigger refinement loops when confidence <0.7

**Input:** Draft requirements, existing requirement context

**Output:** Validation report with issues flagged, confidence scores

**Two-Tier Validation (DP5):**
* **Tier 1:** Llama-3 for fast checks (85% accuracy, free)
* **Tier 2:** SMT solver for critical checks (99% accuracy, formal guarantees)

**Escalation Logic:**

```
if is_safety_critical(requirement) or confidence < 0.7:
    use_smt_solver()  # Formal verification`
else:
    use_llama3()  # Fast LLM check
```
#### 3. Documentation Agent
**Purpose:** Generate IEEE-830 compliant SRS documents

**Model Choice:** Dynamic (based on project size - DP1, DP2)
- Projects <50 requirements: GPT-3.5
- Projects >50 requirements: GPT-4o + Graph-RAG

**Justification:**
- Paper [28]: GPT-3.5 achieves 0.98 completeness for standard projects at 5× lower cost
- Paper [26]: Graph-RAG + GPT-4o achieves 86.33% F1 for complex compliance checking
- Token cost optimization: Use cheaper model when sufficient

**Responsibilities:**
- Section-by-section SRS generation (DP8)
- IEEE-830 template filling
- Requirement numbering and organization
- Cross-reference generation
- Traceability matrix creation (requirement ↔ conversation turn)

**Input:** Validated requirements, project metadata, template selection  
**Output:** Structured SRS document (Markdown/PDF)

**Generation Strategy (DP8):**
```
FOR each section in IEEE-830 template:
    1. Generate section (max 2K tokens)
    2. Validate with Validation Agent
    3. IF fails: Regenerate with feedback (max 2 attempts)
    4. Mark complete and proceed
```

---

#### 4. Verification Agent
**Purpose:** Formal consistency and correctness checking

**Model Choice:** Llama-3 + SMT Solver (Z3) Hybrid  
**Justification:** Paper [5] showed hybrid approach achieves 94.64% F1 for consistency checking. Paper [3] demonstrated 100% precision for formal verification with ITI technique.

**Responsibilities:**
- Logical consistency verification (no contradictions)
- Constraint satisfaction checking (dependencies respected)
- Cross-requirement conflict detection
- Formal property validation for critical requirements

**Input:** Complete requirement set, dependency graph  
**Output:** Verification report, conflict list, resolution suggestions

**Hybrid Approach (DP5):**
1. **LLM Phase (Llama-3):**
   - Parse requirements into formal representations
   - Identify potential conflicts via semantic analysis
   - Generate constraint expressions
   
2. **Formal Phase (SMT Solver):**
   - Encode constraints in SMT-LIB format
   - Run Z3 solver for satisfiability checking
   - Return SAT (consistent) or UNSAT (conflict detected)
   
3. **Explanation Phase (Llama-3):**
   - Translate SMT results back to natural language
   - Suggest resolution strategies

**Example:**
```
Requirement FR1: "User can withdraw maximum $500 per day"
Requirement FR2: "Premium users can withdraw unlimited amounts"

Verification Agent:
→ Detects potential conflict (is premium user still bound by $500 limit?)
→ SMT solver: UNSAT (contradiction)
→ Explanation: "FR1 and FR2 conflict for premium users"
→ Suggestion: "Clarify: Does FR2 override FR1 for premium users?"
```
---

### Shared Workspace (Multi-Agent Coordination)
**Design:** Inspired by Paper [28] MARE framework

**Structure:**
```json
{
  "artifact_id": "REQ_001",
  "content": "The system shall authenticate users within 2 seconds",
  "type": "functional_requirement",
  "created_by": "Elicitation_Agent",
  "validated_by": "Validation_Agent",
  "validated_at": "2024-12-13T10:30:00Z",
  "confidence_score": 0.92,
  "issues": [],
  "metadata": {
    "source_turn": 5,
    "stakeholder": "Security Lead",
    "priority": "High"
  }
}
```

**Coordination Rules:**
1. Only Elicitation Agent can CREATE artifacts
2. Only Validation Agent can VALIDATE artifacts
3. Only Documentation Agent can PUBLISH artifacts
4. Verification Agent can FLAG artifacts for review
5. All agents can READ all artifacts

---


