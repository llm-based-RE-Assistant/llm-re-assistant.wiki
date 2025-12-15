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

### Orchestration Layer

**Purpose:** Intelligent task routing, context management, cost optimization
### Key Components:
**1. Task Router (DP1)**
```python
def route_task(task_type, quality_requirement, budget_constraint):
    """
    Route task to optimal model based on decision tree framework
    """
    if task_type == "elicitation":
        if quality_requirement == "high":
            return "gpt-4"  # Paper [2]
        else:
            return "gpt-3.5"  # Paper [13]
    
    elif task_type == "verification":
        if is_safety_critical():
            return "llama3_iti"  # Paper [3] - 100% precision
        else:
            return "llama3_smt"  # Paper [5] - 95% accuracy
    
    elif task_type == "srs_generation":
        if num_requirements > 50:
            return "gpt4o_graphrag"  # Paper [26]
        else:
            return "gpt-3.5"  # Paper [28]
    
    # ... (full decision tree)
```
**2. Context Manager (DP2)**

```python
class ContextManager:
    def __init__(self):
        self.conversation_history = []
        self.requirement_graph = None  # Neo4j connection
        self.threshold = 50  # Switch to Graph-RAG at 50 req
    
    def get_context(self, current_query):
        """
        Return relevant context based on project size
        """
        num_requirements = len(self.get_all_requirements())
        
        if num_requirements < 20:
            # Full context fits in window
            return self.conversation_history
        
        elif num_requirements < 50:
            # Sliding window + summary
            recent = self.conversation_history[-10:]
            summary = self.generate_summary()
            return recent + [summary]
        
        else:
            # Graph-RAG (DP2)
            relevant_nodes = self.query_graph(current_query, top_k=10)
            return self.construct_context(relevant_nodes)
    
    def query_graph(self, query, top_k=10):
        """
        Paper [26] approach: Semantic similarity search in graph
        """
        query_embedding = self.embed(query)
        # Find top-K similar requirement nodes
        similar_nodes = self.requirement_graph.similarity_search(
            query_embedding, 
            k=top_k
        )
        return similar_nodes
```
**3. Cost Tracker**
```python
class CostTracker:
    def __init__(self):
        self.model_costs = {
            "gpt-4": 0.03,  # per 1K tokens
            "gpt-4o": 0.015,
            "gpt-3.5": 0.002,
            "llama-3": 0.0,  # local
            "bert": 0.0  # local
        }
        self.token_usage = {}
    
    def estimate_cost(self, task, num_requirements):
        """
        Predict cost before execution
        """
        if task == "elicitation":
            # GPT-4, ~500 tokens per requirement
            return num_requirements * 0.5 * 0.03
        
        elif task == "srs_generation":
            if num_requirements > 50:
                # Graph-RAG reduces tokens by 96%
                baseline = num_requirements * 500 * 0.015
                optimized = baseline * 0.04  # 96% reduction
                return optimized
            else:
                return num_requirements * 300 * 0.002  # GPT-3.5
        
        # ... (full cost model)
    
    def get_project_cost(self):
        """
        Return total cost for current project
        """
        return sum(self.token_usage.values())
```
---


